<div align="center" id="header">

<h1>ext-ftdi</h1>

<h3>libftdi bound 1:1 into PHP 8.4+: FTDI USB chips, MPSSE, background transfers and EEPROM</h3>


[![CI](https://img.shields.io/github/actions/workflow/status/php-io-extensions/ftdi/ci.yml?style=flat-square&label=CI)](https://github.com/php-io-extensions/ftdi/actions/workflows/ci.yml)
[![libftdi API](https://img.shields.io/badge/libftdi_API-94.3%25_%2866%2F70%29-blue?style=flat-square)](SUPPORT.md)
[![Packagist](https://img.shields.io/packagist/v/php-io-extensions/ftdi?style=flat-square)](https://packagist.org/packages/php-io-extensions/ftdi)
[![PHP](https://img.shields.io/packagist/dependency-v/php-io-extensions/ftdi/php?style=flat-square&label=PHP)](https://packagist.org/packages/php-io-extensions/ftdi)
[![License](https://img.shields.io/github/license/php-io-extensions/ftdi?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-linux_%7C_macos-blue?style=flat-square&logo=linux&logoColor=white)](#requirements)
[![OKF](https://img.shields.io/badge/OKF-0.2-6f42c1?style=flat-square&label=knowledge%20bundle)](.okf/index.md)
[![PIE](https://img.shields.io/badge/PIE-installable-4f5b93?style=flat-square&logo=php&logoColor=white)](https://github.com/php/pie)

</div>

An FTDI board such as the FT232H gives a laptop a UART, or an engine called MPSSE that clocks I2C and SPI and moves GPIO pins. One USB cable, and the sensors and displays on your desk answer to the machine you write code on.

<b>libftdi</b> is the open C library for these chips. It opens them through libusb, switches their modes, moves bytes while you wait or in the background, and reads and writes the EEPROM that holds a board's USB identity.

<b>The only problem?</b> PHP can't reach it. This extension binds libftdi one to one under its own function names, so its documentation applies unchanged. PHP objects own the C pointers, so nothing is freed twice. There are no MPSSE helpers and no event loop here: what libftdi documents is what you call.

## Basic usage

Open an FT232H, switch it into MPSSE mode and read its eight ADBUS pins:

```php
use Ftdi\FtdiProductId;
use Ftdi\FtdiVendorId;

$ftdi = ftdi_new();
if (ftdi_usb_open($ftdi, FtdiVendorId::FTDI->value, FtdiProductId::FT232H->value) < 0) {
    exit(ftdi_get_error_string($ftdi).PHP_EOL);
}
ftdi_set_bitmode($ftdi, 0x00, BITMODE_RESET);
ftdi_set_bitmode($ftdi, 0x00, BITMODE_MPSSE);
ftdi_tcio_flush($ftdi);

ftdi_write_data($ftdi, chr(GET_BITS_LOW).chr(SEND_IMMEDIATE), 2);
do {
    $pins = ftdi_read_data($ftdi, 1);   // "" until the answer arrives, false on failure
} while ($pins === '');

if ($pins !== false) {
    printf("ADBUS 0b%08b\n", ord($pins));
}
```

Run a transfer in the background. libusb finishes it while its events are handled:

```php
$tx = ftdi_write_data_submit($ftdi, chr(GET_BITS_LOW).chr(SEND_IMMEDIATE), 2);
$rx = ftdi_read_data_submit($ftdi, 1);

while (! ftdi_transfer_completed($rx)) {
    ftdi_handle_events_timeout($ftdi, 10_000);   // microseconds
}

ftdi_transfer_data_done($tx);
$pins = ftdi_transfer_read_done($rx);

ftdi_usb_close($ftdi);
ftdi_free($ftdi);
```

In an event loop, watch the descriptors from `ftdi_get_pollfds()` and call `ftdi_handle_events_timeout($ftdi, 0)` when one fires.

### Native memory

The four data calls also take the address of memory another library owns, so a framebuffer or a capture never becomes a PHP string:

```php
ftdi_write_data($ftdi, $address, $size);          // sends $size bytes from $address
ftdi_read_data($ftdi, $size, $address);           // they land at $address; answers the count

$tx = ftdi_write_data_submit($ftdi, $address, $size);
$rx = ftdi_read_data_submit($ftdi, $size, $address);
```

An address is trusted, as it is in C. A submitted transfer uses that memory until you collect or cancel it, so keep it valid until then.

## Requirements

| | |
|---|---|
| OS | Linux or macOS |
| PHP | 8.4 or newer, NTS or ZTS |
| Libraries | libftdi1 1.5 or newer and libusb-1.0 1.0.16 or newer, with headers, found through `pkg-config` |

On Linux your user needs access to the USB device. A udev rule gives it to the `plugdev` group:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="0403", MODE="0660", GROUP="plugdev"
```

Opening a chip takes it from the kernel's serial port (`/dev/ttyUSB*`).

## Installation

Install the libraries and build tools first:

```bash
# Debian, Ubuntu, Raspberry Pi OS
sudo apt install build-essential pkg-config libftdi1-dev libusb-1.0-0-dev php8.4-dev

# macOS
brew install php@8.4 libftdi libusb pkgconf
```

With [PIE](https://github.com/php/pie):

```bash
pie install php-io-extensions/ftdi
```

From a checkout:

```bash
./install-debian-trixie.sh             # the php on PATH
./install-macos.sh                     # Homebrew's php@8.4 and php@8.4-zts
```

Either script also takes the paths of specific PHP binaries. Check the result with `php --ri ftdi`.

## API

[`ftdi.stub.php`](ftdi.stub.php) declares everything, [SUPPORT.md](SUPPORT.md) lists what is and isn't bound, and [libftdi's documentation](https://www.intra2net.com/en/developer/libftdi/documentation/) describes each call. What PHP adds:

- **Errors.** Codes are libftdi's, and `ftdi_get_error_string()` explains a negative one. A call that answers an object gives null on failure; one that answers bytes gives false.
- **Out parameters** become the return value: `ftdi_read_pins($ftdi)` answers the pins, or the negative code.
- **Arguments** are checked against the C type. One that doesn't fit is a `ValueError`, never truncated.
- **Objects** come only from calls. `FTDIContext` and `FTDITransferControl` show their C struct live through read-only properties, such as `$ftdi->chipType`.
- **Freeing.** `ftdi_free()`, or letting the object go. Closing or freeing a context cancels its pending transfers first, and using a freed one is an `Error`.
- **Constants** are `ftdi.h`'s own names, such as `BITMODE_MPSSE` and `SEND_IMMEDIATE`, with the values of the library you built against.
- **32-bit PHP**, such as `armhf`, has 32-bit ints. An address of native memory at or above 2 GiB, or a chip ID with its top bit set, is then a negative int holding the same 32 bits, and goes back in as that int.

## Testing

```bash
composer install
php -d memory_limit=128M vendor/bin/pest --ci
```

The suite needs no device and never writes an EEPROM.

## Security

This extension gives PHP raw access to USB devices, their EEPROM included, and to memory by address. See [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
