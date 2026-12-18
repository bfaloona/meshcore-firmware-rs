# MeshCore-RS Companion for the Heltec Mesh Node T096

Connects to the MeshCore app over BLE or USB. The BLE PIN is shown on the TFT. The built-in GNSS is turned on from the GPS page. The radio settings at first start are inherited from the nRF52840 Companion in MeshCore-RS. The SX1262 power defaults to 9 dBm before the KCT8103L amplifier.

### Build

From the repository root:

```powershell
cd firmware/models/t096
cargo build --locked --release --bin companion
python ../../../tools/uf2/elf2uf2.py target/thumbv7em-none-eabihf/release/companion meshcore-rs-heltec-t096-companion.uf2 --bin heltec-t096-companion.bin
```

On Windows, if the build of the nested installer fails with a long-path error, set `CARGO_TARGET_DIR` to a short directory. The ELF will be in `$CARGO_TARGET_DIR/thumbv7em-none-eabihf/release/companion`.

### Installation

1. Connect the LoRa antenna and the USB cable. Press RST twice quickly.
2. If the bootloader's drive has a `CURRENT.UF2`, save it for a rollback. If the previous identity and settings matter, export them in the old firmware. The Companion creates its own identity on first installation.
3. Copy `meshcore-rs-heltec-t096-companion.uf2` to the bootloader's drive. Wait for the automatic reboot.
4. Open MeshCore, choose the `MeshCore-…` device and enter the PIN from the T096's screen. Set your network's LoRa parameters.

The first installation of a version with OTA is done through UF2. It has the same Companion data area as the first Rust build. To recover over USB after an interrupted OTA, use a UF2 with OTA support, so that the device can read the temporary copy of the data.

### Updates over LoRa

You need a directly heard MeshCore-RS repeater that supports the `heltec-t096` board, with `set fw.serve on` and access to a server that has a signed `.mcfd` delta for the `companion` role. The delta must be built from the exact `.bin` of the current build. For a local build, keep the `.bin` produced together with the UF2. CI includes the T096 in the common build of signed releases and deltas.

In the Companion's CLI, set the fingerprint of the key the release is signed with, then turn the mode on.

```text
set fw.root <public-key-fingerprint>
set fw.auto install
fw
```

On a clean installation automatic updates are off. `set fw.auto download` downloads the delta and waits for `fw install`. `set fw.source auto` picks a repeater automatically. `fw check` asks for an update right away. For dev releases, `set fw.channel dev` is available.

Settings, identity, channels, BLE pairings and contacts are kept separately for a while, as long as the Companion area is taken up by the delta. After three failed trial boots the installer brings back the previous firmware. If there is not enough room to keep the data or the reverse delta, the installation is canceled. If the bootloader has remembered the CRC of the previous image through serial DFU, install the build through UF2.

The build is meant for the stock bootloader with S140 6.1.1. The stock firmware's 3.3 V software threshold at low charge has not been carried over yet. The build and OTA have been checked off the board.

Pinout from the [Heltec V0.2 schematic](https://resource.heltec.cn/download/Mesh_Node_T096/Schematic/Mesh_Node_T096_V0.2.pdf) and the [MeshCore variant](https://github.com/meshcore-dev/MeshCore/tree/75b04ef06def54b348400cb1b138afb6749ffd4f/variants/heltec_t096).
