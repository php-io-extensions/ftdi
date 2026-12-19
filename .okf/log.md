# Log

## 2026-12-18

* **Version**: 0.12.0 in `composer.json` and `PHP_FTDI_VERSION` (`php_ftdi.h`); `branch-alias` `dev-main` is `0.12.x-dev`. CI builds and tests PHP 8.6 beside 8.4 and 8.5; the suite moves to Pest 5, since Pest 4 does not install on PHP 8.6. No API or behaviour change.
* **Publishing**: a version tag publishes the extension to the apt repository and to the Homebrew tap (`.github/workflows/apt.yml`, `.github/workflows/brew.yml`).
* **PHP 8.6**: `offsetof` in place of `XtOffsetOf`, which PHP 8.6 removed. [module](/architecture/module.md)
* **32-bit PHP**: `ftdi_read_data_set_chunksize`, `ftdi_write_data_set_chunksize` and the `index` of `ftdi_usb_open_desc_index` refused every value on `armhf`, because their upper bound was `(zend_long) UINT_MAX`, which is -1 where `zend_long` is 32 bits. The bound is `ZEND_LONG_MAX` there now; an address or chip ID with bit 31 set is a negative int. [functions](/api/functions.md)
* **Tests**: Pest v5. The size check past `INT_MAX` asserts the `ValueError` on 64-bit and the `TypeError` for a float on 32-bit. 12 passed on Homebrew PHP 8.4, 8.5 and 8.6, NTS and ZTS, and in the apt builds for Debian 13, Ubuntu 24.04 and 26.04 on `amd64`, `arm64` and `armhf`.

## 2026-12-15

* **Version**: 0.11.1 in `composer.json` and `PHP_FTDI_VERSION`, so a package can require the calls that take addresses. No code change. `microscrap/scrapyard-ftdi` 0.11.5 is the first to require it.

## 2026-12-14

* **Addresses**: `ftdi_write_data` and `ftdi_write_data_submit` take an int `$data` as the address of native memory; `ftdi_read_data` and `ftdi_read_data_submit` gain `int $buf = 0`. A transfer frees only a buffer it made. String calls are unchanged. [async](/api/async.md), [functions](/api/functions.md)
* Proved on an FT232H in MPSSE loopback, every pin an input, PHP 8.4 NTS and ZTS on macOS: 40,000 bytes address to address, synchronous and submitted, with the bytes past the read untouched; cancel and release leave the caller's memory alone. Suite: 12 passed (93 assertions) there and on the Pi 5, libftdi 1.5.
* **Coverage**: `scripts/support.php` and `SUPPORT.md`. `ftdi_readstream` is recorded as not bound; no page had listed it.
* **README**: rewritten shorter, in the current house style. The API detail it repeated stays in this bundle.

## 2026-10-28

* **Version**: 0.11.0 in `composer.json` and `PHP_FTDI_VERSION` (`php_ftdi.h`), straight from 0.10.0; `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change. 12 passed on Homebrew PHP 8.4 NTS and ZTS and the Pi on 8.4 ZTS.
* **Open — x86_64 box**: not built on the x86_64 Ubuntu-family 8.4 NTS box; it lacks `pkg-config libftdi1-dev`.

## 2026-10-12

* **README**: rewritten on the php-io-extensions template (header badges, two-part basic usage, requirements table, PIE / install script / phpize install paths, API, OKF section, suite run). Suite count (12 passed, 85 assertions) run against a scratch build on Homebrew PHP 8.4 NTS, libftdi1 1.5.

## 2026-10-09

* `extra.venusian.system` in composer.json: the apt packages `venusian build` installs to compile the extension, the run-time packages a `.deb` carrying it depends on or recommends beyond what `dpkg-shlibdeps` sees, and the Homebrew packages for a dev install.

## 2026-10-04

* **Creation**: Bundle created for ext-ftdi 0.10.0, the plain-C rewrite: [module](/architecture/module.md), [libftdi 1.5 guards](/architecture/libftdi-1-5-guards.md), [objects](/api/objects.md), [functions](/api/functions.md), [async](/api/async.md), [EEPROM](/api/eeprom.md), [constants](/api/constants.md), [build](/runbooks/build.md), [upgrade from 0.9](/reference/upgrade-from-0-9.md).
* **Update**: libftdi1 floor raised to 1.5 in `config.m4` and both installers; 1.4 lacks bound functions and constants. [module](/architecture/module.md)
