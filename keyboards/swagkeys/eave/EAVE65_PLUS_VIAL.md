# Swagkeys Eave65 Plus Vial firmware

This is an unofficial firmware for the Swagkeys Eave65 Plus, based on the upstream [Vial-QMK Eave port](https://github.com/vial-kb/vial-qmk/pull/995) at commit `dd43959ae5c08d8a28d38a1acf7b04e86b14a344`. This build was installed on an Eave65 Plus and its USB identity, Vial definition and configuration were verified.

- Vial displays **Swagkeys Eave65 Plus**. USB reports **Swagkeys** as manufacturer and **Eave65 Plus** as product.
- Vial's Lighting tab controls the board's RGB underglow. When lighting is off, the firmware clears all 25 LEDs at startup to prevent a green LED from staying lit after USB reconnection.
- NKRO defaults to **off** after reset. Turn it on or off under **QMK Settings → Magic → Enable N-key rollover**. Keep it off for macOS's built-in Caps Lock input source switching. The Caps Lock key still sends `KC_CAPS`.

## Build

Set up [QMK's build tools](https://docs.qmk.fm/newbs_getting_started), including the Arm GNU toolchain and `dfu-util` (which provides `dfu-suffix`). The released binary was built with QMK CLI 1.2.0, Python 3.12, xPack Arm GNU GCC 13.2.1 and dfu-util 0.11.

```sh
git clone --branch eave65-plus-v1.0.1 https://github.com/sekkamoyou/vial-qmk.git
cd vial-qmk
git submodule update --init lib/chibios lib/chibios-contrib lib/lufa lib/printf
python3 -m pip install -r requirements.txt
make swagkeys/eave:vial
```

Run the pip command in the Python environment where QMK CLI is installed. The output is `swagkeys_eave_vial.bin`. For the complete release source archive, extract it and run `make swagkeys/eave:vial SKIP_GIT=yes` from the extracted directory after installing the same build tools and Python requirements. The archive already includes the target's pinned submodule sources. GitHub's automatically generated source archives omit submodule contents. QMK generates build metadata, so a local rebuild can have a different hash from the release binary.

## Install

Export your Vial layout and save your current settings before flashing. A firmware update can reset them. With the Eave65 Plus in its STM32duino bootloader and any other DFU devices disconnected, use the release binary:

```sh
dfu-util -d 1eaf:0003 -a 2 -D eave65_plus_vial_boot_led.bin -R
```

Release SHA-256:

```text
da1f4b248bca4f8f9dc20da956ceafc9c0bd1d079eeb4e4bbb8b6f1c46b8addb
```

After flashing, reconnect the keyboard if it stays in bootloader mode, then restore your settings.

## License

See the repository's [GPL v2 license](../../../LICENSE) and the license notices in the included components. File-level notices for the JSON changes are in the adjacent `.changes` files so the original build inputs stay valid JSON.
