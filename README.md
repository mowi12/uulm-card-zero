<p align="center">
  <img src="docs/logo.png" alt="UUlm Card Zero logo" width="160">
</p>

# UUlm Card Zero

[![CI](https://github.com/mowi12/uulm-card-zero/actions/workflows/ci.yml/badge.svg)](https://github.com/mowi12/uulm-card-zero/actions/workflows/ci.yml)
[![Compatibility](https://github.com/mowi12/uulm-card-zero/actions/workflows/compat.yml/badge.svg)](https://github.com/mowi12/uulm-card-zero/actions/workflows/compat.yml)
[![License](https://img.shields.io/github/license/mowi12/uulm-card-zero)](LICENSE)

A [Flipper Zero](https://flipperzero.one) app that reads the Ulm University student card and shows
the current balance, the last transaction and card details. The card is only read, never written.

## Usage

Open **Apps → NFC → UUlm Card Zero**, select **Read Card** and hold the card to the back of the
Flipper. **More** shows card details, **Retry** reads again.

## Installation

With the Flipper connected via USB and qFlipper closed:

```sh
pipx install ufbt
ufbt update   # SDK for the official release firmware
ufbt launch   # build, install and start
```

Tested on official firmware 1.5.1.

## How it works

The card is a MIFARE DESFire EV1 with its purse in application `5F8415`:

| File | Type  | Content                                                   |
|------|-------|-----------------------------------------------------------|
| 0    | data  | Currency and decimals, e.g. `EUR` + `03`                  |
| 1    | value | Balance in thousandths; *limited credit* = last amount    |

Many other German student cards use the same layout.

## Architecture

```
scenes/   UI, one SceneManager scene per screen         (Flipper GUI)
nfc/      CardScanner: ISO 14443-4A poller → transport  (Flipper NFC)
card/     Card reader, purse profiles, formatting       (plain C)
desfire/  DESFire client over a transport interface     (plain C)
tests/    Host unit tests with a scripted card
```

Only `scenes/` and `nfc/` depend on the Flipper SDK; everything below is plain C and unit tested.
Another card system with a value file purse is one new entry in `purse_profiles`.

## Development

```sh
make -C tests   # host unit tests
ufbt format     # clang-format
ufbt launch     # build and run on the device
```

## Credits

The purse location and the meaning of the limited credit value were documented by
[MensaGuthaben-iOS](https://github.com/schorschii/MensaGuthaben-iOS).

## License

[GNU General Public License v3.0](LICENSE)
