# MeshCore in Rust

This project continues [cm4ker/meshcore-rs](https://github.com/cm4ker/meshcore-rs), which is now archived.
The original author wrote this README in Russian; this is an English translation.
Thanks to cm4ker and the contributors for the original work.

This repository is under an overhaul. Statements below about releases and future work come from the
original project and are under review.

This repository has no releases yet. The latest builds are on the original project's
[releases page](https://github.com/cm4ker/meshcore-rs/releases): `v0.9.0-dev.29-r291` (prerelease) and `v0.8.6-r76` (stable).

[MeshCore](https://github.com/meshcore-dev/MeshCore) firmware rewritten in Rust: a repeater (with room server)
and a companion (companion radio).
Tested compatible on air with the C++ MeshCore firmware (v1.18): the same packet format, the same
cryptography, the same routing logic.
Tested on a live network: a MeshCore v1.18 companion logs in, gets status, telemetry, ACL,
and runs CLI and TRACE through this firmware.

## Supported devices

| Device | Crate | Chip and radio | Screen | Repeater | Companion | App connection | Over-the-air update |
|---|---|---|---|---|---|---|---|
| Heltec WiFi LoRa 32 V4 (V4.2, V4.3) | `firmware/models/heltec/v4` | ESP32-S3, SX1262 + FEM (GC1109 / KCT8103L), 16 MB flash | OLED 128×64 | yes: room server, Wi-Fi and MQTT, ESP-NOW bridge, power saving | yes | BLE and Wi-Fi (TCP 5000) at the same time, USB | LoRa, Wi-Fi, BLE; two slots, automatic rollback |
| Heltec WiFi LoRa 32 V3 | `firmware/models/heltec/v3` | ESP32-S3, SX1262 without FEM, 8 MB flash | OLED 128×64 | yes, as V4 | builds, not tested on the board | as V4 | as V4, slots of 3.4 MB |
| Heltec Wireless Paper (V1.1.1, SSD1682) | `firmware/models/heltec/paper` | ESP32-S3, SX1262 without FEM, 8 MB flash | e-paper 250×122 | yes, as V3, without GPS | yes | companion: BLE and Wi-Fi, USB (CP2102) | as V3; the companion over the app connection is tested on the board |
| Seeed XIAO ESP32-C6 + Waveshare Core2021-HF | `firmware/models/xiao-c6` | ESP32-C6, Semtech LR2021, 4 MB flash | none | yes: room server, Wi-Fi and MQTT; does not measure the battery | yes | BLE or Wi-Fi (not together; TCP is unreliable), USB | over the app connection; two slots of 1.75 MB, a whole image without compression |
| LilyGo LoRa32 T3-S3 | `firmware/models/t3s3` | ESP32-S3 (S3FH4R2), SX1262 without FEM, 4 MB flash, 2 MB PSRAM | OLED 128×64 (SSD1306 on I2C 18/17; if absent, it works without a screen) | yes: room server, power saving (light sleep between packets), battery; no GPS | yes, tested with the MeshCore app over BLE (pairing, contacts from the air, charge 4.14 V) | repeater: USB (console); companion: BLE and USB | as the XIAO: two slots of 1.75 MB; images in releases `t3s3-repeater`, `t3s3-companion` |
| LilyGO T-Echo | `firmware/models/t-echo` | nRF52840, SX1262, QSPI flash | e-paper 200×200 | yes: room server, GPS L76K, sensors on I2C; no Wi-Fi; BLE only for updates (`fw ble`); not tested on the board | yes, with GPS L76K | repeater: USB (console); companion: BLE and USB | repeater: LoRa (delta) or BLE; companion: over the app connection; the previous firmware stays on the QSPI, rollback to it; the first firmware is a UF2 |
| nRF52840 Pro Micro ("Faketec", upstream `promicro`) | `firmware/models/promicro` | nRF52840, SX1262 (HT-RA62, E22), internal flash only | OLED 128×64 (SSD1306 on I2C 0x3C; if absent, it works without a screen); buzzer on pin 9 (P1.06) | yes: room server, sensors on I2C in telemetry (INA219 and INA226: a solar panel), no Wi-Fi; BLE only for updates (`fw ble`) | yes, up to 350 contacts, sensors in telemetry | repeater: USB (console); companion: BLE and USB | a delta in place with rollback (a full image is a UF2): the repeater over LoRa (a signed release) or BLE; the companion from a repeater over LoRa or over the app connection; the first firmware is a UF2 |
| Heltec Mesh Node T114 | `firmware/models/t114` | nRF52840, SX1262, internal flash | TFT 240×135 | yes, as Pro Micro, with a screen and GPS | yes, as Pro Micro, with a screen and GPS | as Pro Micro | a delta in place with rollback (a full image is a UF2); the first firmware is a UF2 (drive `HT-n5262`) |
| Heltec Mesh Node T096 | `firmware/models/t096` | nRF52840, SX1262 + KCT8103L amplifier, internal flash | TFT 160×80 (ST7735) | no: companion only | yes: BLE and USB, PIN on the screen, GNSS UC6580 | BLE and USB | a delta in place with rollback (a full image is a UF2); the first firmware is a UF2 (drive `HT-n5262G`) |
| Heltec MeshPocket V1 | `firmware/models/mesh-pocket` | nRF52840, SX1262, internal flash | e-paper 250×122 (SSD1680) | no: companion only | yes: BLE and USB | BLE and USB | a delta in place with rollback, as the T096 |

In a GitHub release every build has its own file `<board>-<role>-<version>-r<number>.mcfw`
(`heltec-v4-repeater`, `heltec-v3-companion`, `xiao-c6-repeater`, `t-echo-companion`…); the T-Echo,
Pro Micro, T114 and T096 also have a `.uf2` for the USB bootloader (for web flashers there is also
`promicro-companion.zip`).

## Features

- repeater: flood/direct, TRACE, ACK, multipart, deduplication, hop limits, loop detector, airtime budget;
- neighbors, discover, admin/guest login, status/telemetry/neighbors/ACL/owner requests, CLI over the air;
  password guessing is slowed down: after 10 wrong passwords in 10 minutes (from anyone), passwords are not
  compared until those 10 minutes end; the admins' timestamps are kept in flash with the ACL, so a recorded
  command (for example, `reboot`) cannot be replayed after a reboot;
- **regions / transport codes** (a MeshCore roadmap item): `region put|def|load|save|allowf|denyf|default|home|list`;
- **dynamic coding rate** (a MeshCore roadmap item): `set dyncr on`: for direct packets to a neighbor the CR is chosen
  by the link's SNR (4/5 on strong ones, 4/8 on weak ones); receivers need no configuration;
- **update over LoRa**: the image is sent as admin requests from any companion (`tools/ota-lora`);
  usually only a **delta** against the running firmware (bsdiff + zlib): ~20 KB and 3 minutes instead of an hour.
  Only a signed release is installed over LoRa, so a pinned root key is needed (`set fw.root`);
  without it an update is possible only over BLE, Wi-Fi or USB;
- **update over Wi-Fi**: `fw wifi` (or `start ota`, as in upstream; also possible remotely over LoRa) brings up the access point
  `MeshCore-OTA-<name>` (WPA2, a random password in the command's reply) with the upload page `http://192.168.4.1/`;
- **update over BLE**: `fw ble` (or `start ota ble`; also possible remotely) turns BLE on for 15 minutes with a one-time
  PIN in the reply; relaying and Wi-Fi/MQTT keep working meanwhile (`tools/ota-app`);
- two firmware slots and automatic rollback: new firmware starts "on trial", and if it fails three times to live until
  the check (hangs are caught by the watchdog), the node returns to the previous one; `fw rollback` returns by hand;
- **automatic updates** (`fw.auto`): from the release server over Wi-Fi or from a neighbor over LoRa, on
  the repeater and the companion with the same commands; `fw` shows where things stand;
- **Wi-Fi + MQTT observer**, compatible with MeshCoreTel: packets and status
  (`mqtt.packets`, `mqtt.tx`, `mqtt.raw`) to `meshcore/<IATA>/<key>/…` on meshcoretel.ru and ommesh,
  both over plain TCP (ommesh: login by a JWT signed with the node's key); LetsMesh EU/US need TLS,
  which this firmware does not have; time over SNTP;
- **network time** (an extension of this firmware): a node without internet, GPS or a phone takes the time from
  nw.ommesh.ru, signed with its key, from the gateways' beacons and on request with a nonce (section "Network
  time"); by default it only listens;
- **room server** and **several virtual nodes on one device** (a MeshCore roadmap item): `set room on` +
  reboot: next to the repeater, on the same radio, a room comes up with its own key, passwords and
  ACL (posts, delivery to members with acknowledgment, keep-alive, as upstream `simple_room_server`);
  its CLI is available over the air to the room's admin and in the console as `room <command>` (`room.post <text>`);
  the radio, the clock and the regions are shared with the repeater;
- **power saving** (`powersaving on`, as upstream on ESP32): between packets the chip goes into light
  sleep until the nearest timer (no more than 20 s), the radio keeps receiving and wakes it with a packet. It does not sleep
  for the first 2 minutes after boot, a press of the PRG button or a console command, with Wi-Fi on, an open BLE window,
  an update in progress, packets in the queue or a USB host connected; `powersaving stats` shows how long it slept;
- **bridge** (upstream `bridge.*`, ESP-NOW; off by default): repeaters on ESP32 forward packets to each
  other over ESP-NOW, compatible with upstream bridges (the same frame format, the default secret
  `LVSITANOS`). A packet goes into the bridge once and does not come back; one that arrives is handled as
  heard over LoRa after `bridge.delay` ms. `set bridge.enabled on` (with a reboot),
  `bridge.source tx|rx` (transmitted or received packets), `bridge.channel` (Wi-Fi channel 1–14; with
  Wi-Fi connected, the router's channel), `bridge.secret`, `get bridge.type`. While the bridge is on, there is no
  power saving and no Wi-Fi update through the access point (`fw ble` works);
- **sensors on I2C** in telemetry (CayenneLPP, each on its own channel): the Pro Micro has built in
  INA219, INA226 (current and voltage of a solar panel), BME280 and BMP280, and linear register-based ones
  are delivered as text without a rebuild (`sensor add`, see "Sensors");
- watchdog, the clock survives reboots and power loss, pages on the OLED (see below),
  a buzzer on the Pro Micro (off by default, `set buzzer on`), CAD before transmitting, AGC reset, battery in telemetry;
- **companion** (`companion`, a separate firmware): a port of upstream `companion_radio`, the whole app protocol
  v14 (contacts, direct messages with acknowledgment, channels, login to repeaters and rooms, status,
  telemetry, CLI, tracing, path discovery, contact export/import, signing, message queue).
  Connection: BLE (Nordic UART; the PIN is set from the app or with `set pin`, without it a random one on
  the screen or 123456 on boards without a screen; bonds are saved; after three failed pairings in a row
  the next one waits a minute, then twice as long, up to an hour, while paired phones connect without waiting),
  USB serial and TCP port 5000 when Wi-Fi is configured (`set wifi.ssid`, `set wifi.pwd`). On the Heltec V4
  (ESP32-S3) BLE and Wi-Fi work at the same time; on the XIAO C6 Wi-Fi replaces BLE (in esp-radio for the C6
  radio coexistence is not finished yet), and TCP is unreliable there: the first reply on a new
  connection is often lost (the C6's Wi-Fi in esp-radio 1.0.0-beta.1). Replies go to the channel
  the request came from, notifications to all of them.
  **Manual round-trip path** (`set rtpath on`, off by default; the upstream roadmap item
  "round-trip manual path"): when the app sets the path to a contact by hand, the companion, before the first
  direct packet, sends the contact this path in reverse order as an ordinary PATH packet, and replies and
  acknowledgments come straight back direct, not flood. Without this, upstream learns the return path
  only after the first acknowledgment that came by flood. Nodes on upstream understand such a PATH; login to a
  repeater is an exception (it does not take a path from an unknown client), the path goes with the first request after login.
  Its own key, contacts and settings are in a separate `companion` partition; the repeater's data is not touched.
  It is updated over the same connection (BLE, USB or TCP), see below.
  On the T-Echo the GPS (L76K) is turned on from the device or from the app (the `gps` setting, off by
  default, as in upstream); while it is on, the node's position is taken from it (advert, telemetry), and
  the clock is checked against the satellites every 30 minutes;
- **on-device interface** (`firmware/ui`, shared by all boards, in Russian): the role's pages and one
  button, as in upstream (a press is next, a double press is back, a hold is the page's action).
  A layout belongs to a screen class, not to a board: the square e-paper 200×200 (T-Echo), the wide
  e-paper 250×122 (Wireless Paper) and the OLED 128×64 (Heltec). The top line of every page has the title, the battery voltage (in volts: the charge
  percentage cannot be worked out without the battery type) and Bluetooth. Companion: new messages, messages, who is nearby, radio, Bluetooth (turned off from
  the device), GPS, update (where it stands, and a hold checks or installs), advert, power off;
  on the Heltec without the Bluetooth and power-off pages. A hold on the main page powers off both
  the companion and the repeater (as the repeater's button in upstream); the same button turns it on again. Repeater: identity
  (name, ID as in paths, preset) and health, neighbors with SNR, traffic, radio, power and sleep, network (Wi-Fi,
  MQTT), firmware (where the update stands; a hold opens the BLE update window, PIN on the screen),
  advert to the whole network.
  The OLED goes dark after a minute, and a press on a dark screen only wakes it; the e-paper does not go dark and
  is redrawn rarely. The screen mode is configurable (`set screen auto|manual|off`, the `screen` variable
  in the app): `auto` (the default) wakes the screen on new messages, `manual` only on the button
  (and when a PIN is shown), `off` keeps the screen off (except to show the BLE PIN during pairing); the controllable
  LEDs are turned off with `set led off` (the variable `led:0`). `cargo run -p ui-preview` draws all pages in all classes into
  `target/ui-preview/` and checks that no text runs off the screen or onto its neighbor.

## Structure

```
crates/meshcore/        no_std protocol core, no hardware, tested on a PC
  packet.rs crypto.rs   packet format; AES-128-ECB + HMAC-SHA256 (2 bytes of MAC)
  identity.rs           Ed25519 (orlp/ed25519 key format), ECDH through X25519
  mesh.rs               port of Dispatcher + Mesh
  repeater.rs           port of simple_repeater + CommonCLI
  repeater/room.rs      port of simple_room_server (a mode of the same node)
  companion.rs          port of companion_radio + BaseChatMesh: contacts, channels, app frames
  region.rs             regions and transport codes
  ota.rs                update session (chunks in any order, zlib, delta, check of SHA-256 and of the ESP image)
  uplink.rs             MeshCoreTel JSON/topics, JWT, MQTT 3.1.1 codec, WebSocket frames
  radio.rs prefs.rs     LoRa parameters and time on air; node settings
firmware/common/        ESP32 (esp-hal 1.2, ESP32-S3 and ESP32-C6): radio interrupt, flash partitions,
                        slots and rollback, watchdog, Wi-Fi and SNTP, BLE (firmware/ble; with the `ble-trouble` feature,
                        the former trouble-host 0.7), USB-JTAG
firmware/ble/           BLE host for ESP32: one phone, Nordic UART, LE Secure Connections pairing
                        by passkey, bonds; takes and gives HCI packets, no input/output
firmware/fw-core/       shared by any chip (embassy, embedded-hal, embedded-storage)
  radio.rs              LoRa transceiver interface
  sx1262.rs lr2021.rs   SX1262 and LR2021 drivers
  storage.rs            storage in flash (+ a ring journal of contacts)
  companion.rs          the companion's main loop: the platform (`Platform`) and the board (`Board`) are outside
  frames.rs links.rs    app frames between the transports and the loop; TCP server
firmware/ui/            on-device interface: page model by role, button -> intents, layouts
                        by screen class (embedded-graphics, U8g2 fonts), when to redraw
firmware/vendor/        patched copies of trouble-host and embassy-nrf (what and why: vendor/README.md)
firmware/models/        boards, each with its own crate: firmware, flash layout, toolchain
  heltec/               Heltec V3 and V4: one workspace, shared Cargo.lock and target
    shared/             common to V3 and V4: the repeater and the companion around the board, OLED, battery, GPS,
                        console; asks what differs between the boards through the `Variant` trait
    v4/                 V4: FEM GC1109/KCT8103L (V4.2/V4.3), console on the chip's USB, 16 MB flash;
                        images heltec-v4-repeater, heltec-v4-companion
    v3/                 V3: no FEM, console on UART0 (CP2102), 8 MB flash;
                        images heltec-v3-repeater, heltec-v3-companion
    paper/              Wireless Paper: a V3 with e-paper 250×122 instead of the OLED and its own pins;
                        images heltec-paper-repeater, heltec-paper-companion
  xiao-c6/              XIAO ESP32-C6 + LR2021 (Waveshare Core2021-HF): companion and repeater
                        (`repeater`, on the shared `repeater_app`; not in releases)
  t3s3/                 LilyGo LoRa32 T3-S3 (ESP32-S3, SX1262 without FEM, 4 MB flash): companion and
                        repeater; console on the chip's USB, OLED 128×64 over I2C, battery on GPIO1,
                        layout as the XIAO's; images t3s3-repeater, t3s3-companion
  t-echo/               LilyGO T-Echo (nRF52840, embassy-nrf): companion and repeater; BLE on the Nordic SDC
                        (meshcore-ble), storage on the QSPI flash, e-paper screen;
    installer/          update installer (swaps the image on the QSPI and the firmware in internal flash)
  promicro/             nRF52840 Pro Micro + SX1262 (embassy-nrf): repeater and companion; console on USB,
                        settings in internal flash (0xDA000..0xEA000); sensors on I2C
                        (SDA P1.04, SCL P0.11) in telemetry (INA219/BME280/BMP280 and text descriptors, see "Sensors");
                        companion: BLE on the bootloader's SoftDevice S140, data in 0x8F000..0xD1000;
                        the shared nRF52840 part (repeater_app, companion_app, BLE, console, flash,
                        updates in place: ota.rs)
    installer/          update installer (writes the new firmware over the old one by a plan; the
                        swap is for rollback to firmware before 0.9.0-dev.4)
  t114/                 Heltec Mesh Node T114: the promicro library with its own board: pins
                        (src/board.rs), ST7789 screen (tft.rs, screen.rs), GPS (gps.rs)
  t096/                 Heltec Mesh Node T096 (companion only): the promicro library with its own
                        board: pins and the KCT8103L amplifier (board.rs), ST7735 160×80 (tft.rs),
                        GNSS UC6580 (gps.rs); flash layout: ../promicro/ota_layout.rs
  mesh-pocket/          Heltec MeshPocket V1 (companion only): the promicro library with its own
                        board: pins (board.rs), SSD1680 e-paper 250×122 (epaper.rs); flash layout
                        as the T096
tools/uf2/              ELF -> UF2 and flashing a board with a UF2 bootloader (T-Echo, Pro Micro, T114,
                        T096)
tools/provision/        image of the settings partition (moving the key and configuration from other firmware)
tools/ota-lora/         repeater update over LoRa through a companion (Python, the meshcore library)
tools/ota-app/          update over the app connection: BLE, USB or TCP; build.py builds from it
                        the release's ota-app program (Windows, macOS, Linux)
tools/ota-delta/        delta patch for an update over LoRa (bsdiff)
tools/companion-sim/    a network on a PC: companions over TCP + a repeater; interop.py drives it with the official
                        meshcore Python library (meshcore-cli connects too)
tools/ui-preview/       all interface pages in all screen classes as PNG + a check of the layouts
```

## Building and flashing over USB

```powershell
espup install --targets esp32s3      # once (on Windows ARM64, the x64 version under emulation)
. $HOME\export-esp.ps1               # in every new console
cd firmware\models\heltec
cargo build --release                # all four images, V3 and V4
espflash flash --partition-table v4\partitions.csv --erase-parts otadata target\xtensa-esp32s3-none-elf\release\heltec-v4-repeater
# or the companion:
espflash flash --partition-table v4\partitions.csv --erase-parts otadata target\xtensa-esp32s3-none-elf\release\heltec-v4-companion
```

A fresh `target` for xtensa on Windows: sccache from `~/.cargo/config.toml` cannot digest the command
line that esp-hal hands to rustc (about 45 KB against the Windows limit of 32767) and fails on
`esp-sync`. Run such a build with `--config 'build.rustc-wrapper=""'`; from the cache everything builds with
sccache too.

`cargo build --release -p heltec-v4` (or `-p heltec-v3`) builds one board, and
`cargo run --release --bin heltec-v4-repeater`, started from `v4\` (or `v3\`), flashes at once with
that board's layout.

Heltec V3: no FEM, 8 MB flash (its own layout `v3\partitions.csv`, the same partitions, slots of 3.4 MB), console on UART0 through the CP2102 (Windows needs
the Silicon Labs CP210x driver), a new node's default power is 22 dBm. Upstream firmware on the V3
is laid out differently, so on the first flashing the flash is erased whole (take a dump first with
`espflash read-flash 0 0x800000`):

```powershell
espflash erase-flash                 # the first time only
espflash flash --flash-size 8mb --partition-table v3\partitions.csv --erase-parts otadata target\xtensa-esp32s3-none-elf\release\heltec-v3-repeater
```

The image for an over-the-air update is also made with `--flash-size 8mb --partition-table v3\partitions.csv`.

XIAO ESP32-C6 + LR2021 (the ordinary stable toolchain, `rustup target add riscv32imac-unknown-none-elf`):

```powershell
cd firmware\models\xiao-c6
cargo build --release
espflash flash --erase-parts otadata,meshcore,companion target\riscv32imac-unknown-none-elf\release\companion
```

The repeater is the same `cargo build --release`; the file to flash is `release\repeater`. It is not in the releases, so
it does not update by itself: a new version comes from your own build (over USB, Wi-Fi or BLE, as the companion's).

Module wiring (XIAO pin -> GPIO): CLK D8 -> 19, MISO D9 -> 20, MOSI D10 -> 18, CS D3 -> 21,
DIO11 (IRQ) D1 -> 1, RESET D2 -> 2, BUSY D0 -> 0.

LilyGo LoRa32 T3-S3 (the same toolchain as the Heltec; ESP32-S3FH4R2 has 4 MB flash and 2 MB PSRAM):

```powershell
cd firmware\models\t3s3
cargo build --release
espflash erase-flash                 # the layout differs from upstream's: the first time, erase it whole
espflash flash --partition-table partitions.csv target\xtensa-esp32s3-none-elf\release\repeater
```

Both images: `repeater` and `companion`. The 4 MB layout repeats the XIAO's (two slots of 1.75 MB,
`partitions.csv` in the crate). Pins follow upstream `variants/lilygo_t3s3`: SX1262 on SPI2 with SCK 5, MOSI 6,
MISO 3, NSS 7, RESET 8, BUSY 34, DIO1 33 (DIO2 is the RF switch, DIO3 the 1.8 V TCXO); TX LED 37
(active high), button 0, battery through a 100k/100k divider on GPIO1 (×2, as upstream). The screen is
an OLED 128×64 on SSD1306 (I2C: SDA 18, SCL 17, RST 21): the firmware finds it on the bus itself and without it
works without a screen; pages as the Heltec's. No GPS and no ESP-NOW bridge.

Power saving is as on the Heltec V4: `powersaving on` (off by default), between packets the chip
goes into light sleep, the radio's IRQ and the button wake it; while a USB host is attached, sleep does not start: the console
has to answer. `powersaving stats` shows how long the node has slept.

This board's images are built in the releases (job `t3s3`), so the node updates over the air like
the others: `fw install` from a release, a delta from a neighbor, or through the app. A local build
does not know the root key: before the first update, `set fw.root <fingerprint from the release notes>`.

Tested on a live node 2026-11-17: `ver` answers `v1.18.0-rs`, `get radio` gives `868.731,62.5,7,7`
after `set radio`, `advert` goes out (the SX1262 really transmits on these pins).

LilyGO T-Echo (`rustup target add thumbv7em-none-eabihf`; the bindings to the Nordic SDC need LLVM for
the PC's architecture, `LIBCLANG_PATH` is its `bin` directory):

```powershell
cd firmware\models\t-echo
$env:LIBCLANG_PATH = "C:\Program Files\LLVM\bin"
cargo build --release
python ..\..\..\tools\uf2\elf2uf2.py target\thumbv7em-none-eabihf\release\companion companion.uf2 --bin companion.bin
python ..\..\..\tools\uf2\flash_uf2.py companion.uf2
python ..\..\..\tools\ota-lora\meshcore_ota.py --register --images images companion.bin   # base for deltas
```

The repeater is `repeater` instead of `companion` (`repeater.uf2`): console on USB, as on the Pro Micro;
the repeater's pages on the e-paper (button: a press is next, a double press is back, a hold is the action,
on the main page it powers off); GPS (`gps on`); sensors on I2C (SDA P0.26, SCL P0.27, where upstream has
a BME280); the BLE update window (`fw ble`) runs on the same Nordic SDC as the companion's BLE. Layout of the
QSPI flash: node data (key, settings, the repeater's ACL; the update record for both roles)
0x000000..0x010000, companion data 0x010000..0x110000, update area 0x110000..0x1FC000,
the repeater's sensors (`sensor add`) 0x1FC000..0x1FE000, the firmware's first page during installation
0x1FE000, the request to the installer 0x1FF000. The roles do not get in each other's way: reflashed to a repeater and back,
the board finds the companion's key and contacts, and the companion on its first start takes the repeater's
radio settings.

The firmware is installed as a UF2 file through the Adafruit bootloader the board is sold with (the MBR, the SoftDevice
and the bootloader are not touched). The first time, double-press reset (the drive `TECHOBOOT` appears); after that
`flash_uf2.py` restarts the board into the bootloader itself (opening the port at 1200 baud). Before the first
flashing it is worth saving `CURRENT.UF2` from the drive: it is the whole current firmware, and it can be
put back the same way. The key, contacts and channels are moved through the app (export and import). The data
is on the external QSPI flash, so the upstream firmware's file system on it is lost in the process.
The BLE address is the same as with upstream firmware, but the phone has to forget the device and pair again
(the PIN is random, on the screen, unless a fixed one is set in the app).
The firmware's watchdog (60 s) keeps running in the bootloader too if it is entered from the firmware
(`flash_uf2.py`, 1200 baud): there is a minute to copy the file, otherwise the board returns to the firmware.

nRF52840 Pro Micro (repeater, pins as upstream `variants/promicro`):

```powershell
cd firmware\models\promicro
cargo build --release
python ..\..\..\tools\uf2\elf2uf2.py target\thumbv7em-none-eabihf\release\repeater repeater.uf2
python ..\..\..\tools\uf2\flash_uf2.py repeater.uf2 --drive PROMICRO --vid 0x239A --pid 0x00B3
```

The repeater can use a DS3231 or DS3231M on the I²C bus (address `0x68`, SDA P1.04, SCL P0.11).
If the RTC gives a valid time at startup, the repeater takes it as the initial time. With no RTC,
a stopped oscillator, an unfinished RTC write or an invalid date, the usual recovery applies: from flash,
the time saved in RAM and the build time. The RTC keeps UTC and is updated after an accepted
signed sync or a GPS sync.
Setting the time by hand and `clock sync` from a phone change only the firmware's clock.

The first time, double-press RST (the drive `PROMICRO`): upstream firmware on the 1200 baud touch goes into
serial DFU, not UF2. After that `flash_uf2.py` restarts the board into the bootloader itself. A node that
moves from upstream keeps its key and settings this way: `get prv.key` (over USB only) into a file,
`tools/provision` builds the data area from it and the settings, `elf2uf2.py ... --data
node.bin@0xDA000` puts it into the same UF2. The bootloader takes blocks only below 0xEA000: a UF2 with a block
above does not complete, and until a reset the bootloader will not take the next file either. The firmware does not touch
the upstream file system (0xED000..0xF4000, with the admin password and the ACL in it); it is not in `CURRENT.UF2`.

For the Mesh Repeater board with a Quectel L76K on J4, build the repeater with the command
`cargo build --release --bin repeater --features mesh-repeater-gps`. The UART runs at 9600 baud
(RX P0.22, TX P0.20), a high level on P0.24 turns on the receiver's main power.
An update that keeps this capability needs an image built with the same option.

```text
gps interval        # show the pause between sessions in hours
gps interval 6      # set 1–48 whole hours, 1 hour by default
gps on              # allow periodic sessions, the first starts at once
gps off             # stop the sessions and turn off the GPS main power
```

GPS is off by default. The receiver is turned off after a stable satellite fix
or after 180 seconds of searching. The UTC obtained syncs the repeater's clock automatically.
With DS3231 support present, the same time is passed to the RTC.
The `gps setloc` command uses the coordinates of the last confirmed fix between
sessions and after a search timeout. The `gps off` command clears the last GPS fix in memory.
The interval is counted from the moment the main power is turned off. Saved intervals
in minutes are rounded up to a whole hour.

The Pro Micro writes updates over the old firmware (`src/ota.rs`, `crates/inplace`): there is no room for
a second copy in the internal flash. A delta, as it arrives, is laid out into a page-by-page plan in
0x8F000..0xD6000 (above that, up to 0xD8000, are the `sensor add` sensors). Before installing, the firmware checks
the plan and builds from it a plan back, to itself; the installer (0xEA000) shifts the old firmware
32 KB up and writes the new one over it page by page, the first page last, and after a loss of
power continues from the same step. Rollback goes the same way by the plan back: by itself after three
failed trial runs, or on `fw rollback`. The application is given 0x26000..0x8F000 (420 KB, an image
of up to 388 KB). A whole image does not fit there, so only deltas from one of the
latest releases go over the air (a full image is a `.uf2` file); the base is the image the node runs
(`meshcore_ota.py --register --images firmware\models\promicro\images` for one flashed over USB).

Before 0.9.0-dev.4 the Pro Micro swapped the received image with the application: an application of up to 340 KB
(0x26000..0x7B000), the received image from 0x7B000. A node moves to the new scheme with an ordinary update:
the old firmware installs the new one by a swap, and the previous one stays whole from 0x7B000; rollback to it is a swap
again, which the new firmware's installer can do too (`installer/src/lib.rs`). So Pro
Micro images must not exceed 340 KB while the network has nodes on the old scheme (CI checks this).

Over LoRa only a release signed by the pinned root (`set fw.root` over USB) is accepted, as on
the other boards:

```powershell
python tools\ota-lora\meshcore_ota.py --ble D8:E6:C5:14:21:A8 --node <key> --password-file pw.txt --images firmware\models\promicro\images release.mcfw
```

BLE is faster: `fw ble` (in the console or remotely over LoRa) opens an update window for 15 minutes,
as on the Heltec: the name `MeshCore-OTA-<name>`, a one-time PIN in the reply, relaying is not interrupted.
BLE is provided by the SoftDevice S140 6.1.1 that the bootloader keeps in flash below the application: it runs
only while the window is open (then it has the BLE radio, the clock, the flash and the RAM below 0x20004000); a bootloader with
another SoftDevice gives no window (`fw ble` answers that there is none). Pairing is LE Secure Connections
by PIN; pairings live until a reboot, after which the old pairing has to be removed in Windows, and `--pin` removes
it and pairs again by itself:

```powershell
python tools\ota-app\ota_app.py --ble <address> --pin <PIN> release.mcfw
```

The companion for the Pro Micro (`companion`) is the same loop as on the T-Echo: the app over BLE (the name
`MeshCore-<name>`, PIN 123456 until another is set in the app) or over USB. BLE is provided by the same
SoftDevice S140, but it runs all the time: writes to flash, the RNG and the VBUS events for
USB go through it. Pairings with phones are kept in flash (up to 4), a phone with a random address is recognized by its IRK.
Contacts (up to 350), channels and the companion's key are in 0x8F000..0xD1000, where the repeater receives
updates: no separate slot for an update is left in the flash. So the companion lends this
area to the update for a time: when an update starts to arrive (from a repeater over LoRa, as
`fw.auto` on the other boards, or over the app connection, `ota_app.py`), the key, settings,
channels, pairings, the contact list and the 20 latest adverts move to a spare place
(0xD1000..0xD6000 and 0xED000..0xF4000, where the upstream files were, 48 KB), and after installation and
the trial run (2 minutes) they return to their place. If the update is abandoned or did not take, they
return too. While the data is in the spare place, changes are written there as well, while there is room; a contact
list that did not fit there stays as it was at the move. Contacts' adverts
(for "share" and export) the companion keeps in a ring, as upstream does: the latest ones (at least 63),
not all of them. Builds before #90 laid the area out differently, and before 0.9.0-dev.4 it started at 0x7B000:
on the new firmware's first start (also by UF2 or .zip) the data moves by itself. On the first start on a clean area everything that was in it (the repeater's rollback copy,
upstream files) is erased (~8 s). The companion does not touch the repeater's data (0xDA000..0xEA000) or the sensors (0xD6000..0xD8000):
on return to the repeater its key and settings are in place, and the companion on its first
start takes the radio settings from them. The companion has its own key. One loaded through the .zip (serial DFU)
updates over the air the same way: the 0.9.2-OTAFIX bootloader does not record the firmware's CRC. A bootloader that
records it will no longer start an update: then `fw` answers that there is no slot, and the update is by a .uf2 file.

```powershell
cd firmware\models\promicro
cargo build --release
python ..\..\..\tools\uf2\elf2uf2.py target\thumbv7em-none-eabihf\release\companion companion.uf2
python ..\..\..\tools\uf2\flash_uf2.py companion.uf2 --drive PROMICRO --vid 0x239A --pid 0x00B3
```

The Heltec Mesh Node T114 is the same nRF52840 with an SX1262 and the same Adafruit bootloader (0.9.0, S140 6.1.1),
so its firmware is the promicro library (`repeater_app`, `companion_app`) with its own board in
`firmware/models/t114` (pins in `src/board.rs` follow upstream `variants/heltec_t114` and Meshtastic):
radio on SPIM1 (SCK P0.19, MOSI P0.22, MISO P0.23), NSS P0.24, RESET P0.25, BUSY P0.17, DIO1
P0.20, 1.8 V TCXO and DIO2 as on the Pro Micro, no RXEN; LED P1.03 (active low), button
P1.10, battery P0.04 through a 4.9 divider that P0.06 turns on; I2C on P0.26/P0.27. The ST7789 screen,
240×135, is on SPIM2 (SCK P1.08, MOSI P1.09, CS P0.11, DC P0.12, RESET P0.02, power P0.03 and
backlight P0.15, both active low), pages of class `Tft240x135`; not on SPIM3: when the CPU works
with the same RAM block, that one corrupts what it transmits (errata 198). GPS L76K on UARTE0 (P1.05 from the GPS,
P1.07 to it, reset P1.06, wake P1.02). VEXT (P0.21) powers the screen (without it the backlight does not
light), the GPS and the I2C connector: it is on while the screen or the GPS needs it. The companion's BLE PIN is on the screen,
a new one for every pairing.

The T114 V2 has no external flash, and its updates and flash layout are the same as the Pro Micro's
(`promicro/src/ota.rs`): a delta is laid out into a plan, the installer (`promicro/installer` with the feature
`t114`: the T114's LED, no swap, since the T114 was never updated by the old scheme) writes the new
firmware over the old one; rollback goes by the plan back. A full image does not fit over the air: only
a delta from one of the latest releases, a full one as a `.uf2` file.

```powershell
cd firmware\models\t114
cargo build --release
python ..\..\..\tools\uf2\elf2uf2.py target\thumbv7em-none-eabihf\release\repeater t114-repeater.uf2
python ..\..\..\tools\uf2\flash_uf2.py t114-repeater.uf2 --drive HT-n5262 --pid 0x8029
```

The first time, double-press RST (the drive `HT-n5262`): upstream firmware on the 1200 baud touch goes into
serial DFU. After that `flash_uf2.py` restarts the board into the bootloader itself (once the bootloader went into
"BLE OTA" instead of UF2: then double-press RST). The T114 has no .zip package for serial DFU.

Web flashers (custom firmware) take `promicro-companion.zip` from a release: the same image, as a package
for the bootloader's serial DFU, as upstream (`elf2uf2.py --dfu-zip`). The 0.9.2-OTAFIX bootloader writes it
in the firmware's place: the contacts and the repeater's key are intact, the CRC in the bootloader settings stays zero (so it is on a
Wan10, both with `--singlebank` and without). DFU over BLE from nRF Connect was not tested: in two banks it would put
the image from 0x89800, over the contacts. Update the companion over the air, with a .uf2 file or with the same .zip.
There is no package for the repeater: it is flashed with a .uf2 file.

A sleeping node (`powersaving on`) cannot be flashed over USB: first wake it with the PRG button or turn
sleep off remotely (`powersaving off` over LoRa). `--erase-parts otadata` is needed so the bootloader starts from slot 0. The key and settings are in
a separate `meshcore` partition and are not erased by flashing.

The Heltec Mesh Node T096 is an nRF52840 with an SX1262 and a KCT8103L amplifier, Adafruit bootloader (0.9.0,
S140 6.1.1); the releases have only the companion (`heltec-t096-companion`, `.mcfw` and `.uf2`), the crate
`firmware/models/t096`, that is the promicro library with its own board. Radio on SPIM1 (SCK P1.08,
MOSI P0.14, MISO P0.11), NSS P0.05, RESET P0.16, BUSY P0.19, DIO1 P0.21, 1.8 V TCXO; amplifier:
power P0.30, CTX P1.09 and the radio's DIO2 choose transmit or bypass, CSD P0.12. LED P0.28 (active
high), button P1.10, battery P0.03 through a 4.9 divider enabled by P1.15, I2C on the connector:
P0.04 (SDA) and P0.27 (SCL). The SX1262's default power is 9 dBm before the amplifier, the receive LNA
is switched with `set radio.fem.rxgain on|off`. Pins follow the Heltec V0.2 schematic and upstream
`variants/heltec_t096`.

The ST7735 screen, 160×80, on SPIM2 (SCK P0.20, MOSI P0.17, CS P0.22, DC P0.15, RESET P0.13, backlight
P1.12 active low) shows the companion's pages of class `Mono128x64` in the center of the panel; the pairing
PIN is on it too. The TFT and the GNSS are powered from a shared VEXT (P0.26): it is on while the screen or
the GPS is needed. GNSS UC6580 on UARTE0 (P0.23 from it, P0.25 to it, reset P1.14, enable P0.06); the GPS
page is in the companion's interface.

Updates are in place, as on the T114, but with its own layout (`promicro/ota_layout.rs`): application
0x26000..0x84000, 32 KiB for the shift, the installer at 0x8C000, companion data 0x9C000..0xD4000, below
the factory file system (0xD4000), which stays as it was. A plan is accepted only if both
the previous and the new image fit with the shift: the limit is 385024 bytes (376 KiB), the board's image is 359408
bytes (351 KiB). The first firmware is a `.uf2`: double-press RST, the file onto the drive `HT-n5262G`. Moving from a local build to a release over the air needs
a separately signed delta from the exact `.bin` of that build.

```powershell
cd firmware\models\t096
cargo build --release --bin companion
python ..\..\..\tools\uf2\elf2uf2.py target\thumbv7em-none-eabihf\release\companion t096-companion.uf2
```

## Over-the-air updates

### ota-app: update a node over USB or BLE

A program that needs no Python installed. A release includes it on the
[releases page](https://github.com/bfaloona/meshcore-firmware-rs/releases), next to the firmware. This repository has no
releases yet; the original project's prerelease
[`v0.9.0-dev.29-r291`](https://github.com/cm4ker/meshcore-rs/releases/tag/v0.9.0-dev.29-r291) includes it:

| System | File |
|---|---|
| Windows | `ota-app-windows-x64.exe` |
| macOS (Apple Silicon) | `ota-app-macos-arm64` |
| Linux (PC) | `ota-app-linux-x64` |
| Linux (Raspberry Pi and other ARM) | `ota-app-linux-arm64` |

From the same release, download the firmware for your board and role:
`<board>-<role>-<version>-r<number>.mcfw`, for example `xiao-c6-companion-0.9.0-r130.mcfw`. A node with
a pinned root key (CI builds pin it themselves) installs only a `.mcfw` from a release, and
only for its own board and role. It rejects any other file, and the running firmware stays as it is.

On macOS and Linux the program has to be allowed to run:

```
chmod +x ota-app-macos-arm64
xattr -d com.apple.quarantine ota-app-macos-arm64     # macOS: the program is not signed
sudo usermod -aG dialout $USER                       # Linux: access to the USB port, then log in again
```

The commands below are for Windows; on other systems use your own file instead of `ota-app-windows-x64.exe`
(`./ota-app-macos-arm64`), and `/dev/ttyACM0` (Linux) or `/dev/cu.usbmodem…` (macOS) instead of `COM4`.

1. Find the node: `ota-app-windows-x64.exe --list` shows the USB ports and the MeshCore devices that
   are visible over BLE right now.
2. See what is installed: `ota-app-windows-x64.exe --port COM4 --info` shows the board, role and build number.
3. Update over USB:

   ```
   ota-app-windows-x64.exe --port COM4 xiao-c6-companion-0.9.0-r130.mcfw
   ```

4. Or over BLE. **Companion**: the PIN is the one set in the app, otherwise the one shown on the screen, and on boards
   without a screen it is 123456. **Repeater**: open the update window with the `fw ble` command in the console or
   remotely over LoRa (in meshcore-cli: `cmd <node> "fw ble"`). The reply is the name `MeshCore-OTA-<name>` and
   a one-time PIN; the window stays open for 15 minutes.

   ```
   ota-app-windows-x64.exe --ble D8:E6:C5:14:21:A8 --pin 123456 heltec-v4-repeater-0.9.0-r130.mcfw
   ```

   `--pin` does the pairing on Windows. macOS does not need it: the system asks for the PIN itself on connecting.
   On Linux, pair the device first (`bluetoothctl`, then `pair <address>` and the PIN), then run
   without `--pin`.

The program sends the whole image: over USB that is quick, over BLE it takes a few minutes. The node then checks
the image, restarts and runs "on trial": `fw` shows how long until the firmware is kept
(2 minutes), and if the node does not live to the check, it goes back to the previous one by itself. `fw rollback` goes back
by hand. On the T-Echo the previous firmware stays on the QSPI flash, and rollback works the same way (since 0.9.0-dev.4;
an update from firmware before that is still installed without rollback).

Below is the same for developers: the scripts in `tools/`, deltas from your own image store, LoRa and Wi-Fi.

### From the repository

The image for an update: `espflash save-image --chip esp32s3 --flash-size 16mb <elf> firmware.bin`.

**Over LoRa**, through a companion that has the repeater in its contacts and knows the admin password:

```
pip install meshcore
cargo build --release -p ota-delta
python tools/ota-lora/meshcore_ota.py --port COM4 --node PKIO --password-file pw.txt firmware.bin
```

The repeater reports the SHA-256 of the image it runs. If that image is in the store
`firmware/models/heltec/images/`, only a delta goes over the air: at SF7/BW62.5 a typical update is
~20 KB, about 3 minutes, plus ~25 seconds to build and check the image on the repeater itself. Every
image sent is saved in the store; one flashed over USB has to be added by hand:
`meshcore_ota.py --register firmware.bin`. With no base, the whole image goes (compressed, ~700 KB,
more than an hour). Missing chunks are sent again.

**Over BLE**: in the console or remotely (`cmd <node> "fw ble"`) run `fw ble` (or `start ota ble`). The reply is
the name `MeshCore-OTA-<name>` and a one-time PIN; BLE stays on for 15 minutes (longer while an upload is running),
then turns itself off. Repeating and Wi-Fi/MQTT are not interrupted. Pair a PC or phone with the PIN and:

```
python tools/ota-app/ota_app.py --ble <address> firmware.bin
```

A ~50 KB delta goes in ~15 seconds; building and checking the image on the repeater takes ~30 seconds more. The bonds
are kept in the `companion` partition and are shared with the companion firmware on the same board.

**Over Wi-Fi**: in the console (or remotely through `cmd <node> "fw wifi"`) run `fw wifi` (or `start ota`). The reply is
the address of a page and a one-time code. With no Wi-Fi configured, the node brings up the access point
`MeshCore-OTA-<name>` (page `http://192.168.4.1/`) with the password from the same reply: it is random and
stays the same until a restart, and it is not the admin password. With Wi-Fi connected, the node serves the page at its own address
on the local network. On the page, enter the code and choose a file, or
`curl --data-binary @firmware.bin "http://192.168.4.1/update?code=<code>"`. After three wrong codes
uploading is blocked until the next `fw wifi` (it gives a new code). If nothing has been uploaded in
15 minutes, the node restarts and the page goes away.

A **companion** is updated over the same connection the app uses (the same requests as over LoRa;
the air is not used):

```
python tools/ota-app/ota_app.py --port COM4 firmware.bin
python tools/ota-app/ota_app.py --ble D8:E6:C5:14:21:A8 firmware.bin   # after pairing (PIN)
python tools/ota-app/ota_app.py --tcp 192.168.1.50:5000 firmware.bin
python tools/ota-app/ota_app.py --port COM4 --info                     # what is running now
```

The chunks of an image carry a CRC-32; corrupted ones are dropped and sent again: on the T-Echo, USB under load
loses packets now and then.

`--raw` sends the whole image uncompressed: the device only checks it at the end. This is for the repeater
firmware of October 24, 2026 (with the bridge, before the fix): its stack overflowed on the commit of a
compressed update, and it rolled back to itself.

On the T-Echo the internal flash has room for one firmware only: the image (`companion.bin` or
`repeater.bin` from `elf2uf2.py --bin`) is received into the external QSPI flash and checked there, and on
restart the installer (`firmware/models/t-echo/installer`, kept at 0xED000) swaps it with
the firmware in the internal flash page by page, like the Pro Micro's installer: the previous firmware
stays on the QSPI, and rollback returns to it (after three failed trial runs or `fw rollback`) by
the same swap. Every step is recorded in the request page; if power is lost, at the next
power-up the installer continues from the first step not recorded. The image ends with a trailer that holds its length and SHA-256;
the trailer is flashed together with the application, and by it the firmware knows its own image, the base for a delta,
after USB as well as after an update.

Deltas work as over LoRa; the store `firmware/models/<board>/images/` is chosen by the device's model. A delta
over BLE takes seconds; a whole image, minutes (for the time of the upload the firmware asks the phone/PC for a short
connection interval). On the XIAO C6 (1.75 MB slot) the image and its compressed copy do not fit in the slot together,
so a whole image goes uncompressed. The image for the C6:
`espflash save-image --chip esp32c6 --flash-size 4mb <elf> firmware.bin`.

After an update: `fw` shows the trial run and how long until the firmware is kept; `fw rollback` goes
back to the previous one (on a repeater over LoRa too, as admin). A node does not install a rolled-back release by itself again.

### Signed releases

Like a pinned TLS certificate. A release is built and signed by GitHub Actions
(`.github/workflows/release.yml`; on every push it only runs the tests and builds all the boards, a release is
a run started by hand with a version: `gh workflow run release.yml -f version=0.5.0`): every build is packed into a `.mcfw`:
a manifest (board, role, release number, size and SHA-256 of the image), Ed25519 signatures and the image itself
(`crates/meshcore/src/release.rs`). The workflow reads the root key from the `MCFW_ROOT_KEY` secret; its
fingerprint (the SHA-256 of the public key) is in every release (`root.txt`).

A release carries every board and role, so all devices run the same release. A board whose code
did not change gets only a new build number: its delta is about a kilobyte. CI builds each
image once more with no release number or version and a fixed date (`MCFW_COUNTER=0`, `MCFW_VERSION=`,
`SOURCE_DATE_EPOCH=0`); the hash of that build changes only with the code. The hashes of all boards and roles are in
the release (`content.txt`), and the release notes name the boards with the same code as in the release
it follows: for a stable release the last stable one, for a dev release the last of either. If nothing
changed, there is no release.

Releases come out as dev (`-f channel=dev`, the default); they are installed by nodes that
follow dev (`set fw.channel dev`). Stable is a promoted dev release: every day `.github/workflows/promote.yml` takes the newest dev release, if it is
7 days old, newer than the last stable one and not on hold, and releases its images as stable: the same bytes,
the same build number, the name without `-dev.N` (0.9.0-dev.3 → 0.9.0), signed with a stable manifest, with deltas from
the previous releases. Nothing is rebuilt, and nodes on dev download nothing. A new dev release
starts the 7 days over.
To hold a release, put a line `hold` in its notes on GitHub. By hand: `gh workflow run promote.yml -f
tag=v0.9.0-dev.3-r136` (any dev release newer than the last stable one; `-f force=true` skips the 7-day wait).
The notes of a stable release are put together from the `CHANGELOG.md` sections of all the dev releases since the last
stable one.

A device with a pinned fingerprint installs only a release signed by that key, for its own
board and role and not older than its own build, whoever brings it. Without a pinned fingerprint it takes
any image, but only "at close range": over BLE after pairing, over Wi-Fi through `fw wifi`, and over USB. Over LoRa
(where the admin password is enough) and over the companion's TCP port (no authentication, as in upstream) such
a device does not start an update. CI builds pin a root from the start (`MCFW_ROOT` at build time; the fingerprint in
`.github/workflows/release.yml` is the original project's, and this project does not control that key):
it applies on a new device and after a settings reset, and settings already saved are not changed.
Local builds do not pin a root.

```
set fw.root <fingerprint>         # several separated by commas, off to unpin
get fw.root                       # the pinned keys, the board/role/number of this build
```

On a repeater the first fingerprint can also be set remotely (an admin can open the BLE update window anyway), but
changing or removing a pinned one is possible only in the console over USB. On a companion the same commands work in the app's
CLI (`meshcore-cli ... cli "set fw.root <fingerprint>"`), and it is also the custom variable
`fw_root` (in the app: settings, "custom vars"; `off` to unpin). The remote CLI from a contact does not change the
companion's keys: without a root the companion takes no firmware over the network, and with a root it takes it from a repeater.

Those who want to decide for themselves which releases go on their devices, and not take every one, also pin
their own owner key. The device then installs a release only if both the root and the owner signed it.
The key is created with `ota-sign keygen owner.key`, and a release is signed with `ota-sign sign <file>.mcfw --key owner.key`.

```
set fw.owner <fingerprint>        # needs a pinned root; several separated by commas, off to unpin
get fw.owner
fw_owner:<fingerprint>            # companion, custom variable (or the same commands in the CLI)
```

The rule is the same as for the root: the first owner key can be set remotely; changing or removing it is possible only over
USB. Automatic updates (`fw.auto`) ask the server only about releases that
the first pinned owner key has signed; until it signs a new release, the device stays on
its build.

Update with the same tools, only with a `.mcfw` file: the envelope goes first (request `0xF6`), and
the device answers at once whether it will accept the release; deltas work as before. The Wi-Fi update page
accepts a `.mcfw` too.

```
python tools/ota-lora/meshcore_ota.py --port COM4 --node PKIO --password-file pw.txt heltec-v4-repeater-0.5.0-r42.mcfw
python tools/ota-app/ota_app.py --port COM4 xiao-c6-companion-0.5.0-r42.mcfw
```

`tools/ota-sign`: `keygen` (a new key: root or owner), `fingerprint`, `bundle`, `sign`,
`verify --root <fingerprint> [--owner <fingerprint>]`, `extract`, `delta`. A build takes its release number from `MCFW_COUNTER` (local builds have 0, so
any release suits them).

### Automatic updates

An extension of this firmware, off by default (`crates/meshcore/src/fwshare.rs`). A repeater takes
deltas from the release server (nw.ommesh.ru) over Wi-Fi, installs them and hands them on to its neighbors; a companion on Wi-Fi
also takes its delta from the server and does not use the air. A repeater with no internet and a companion with no Wi-Fi
fetch the delta from a neighboring repeater over LoRa, in chunks, in the background. A node pulls an update only with a
pinned root key and installs only what that key has signed. The default release server, nw.ommesh.ru, is not run by
this project; `set fw.server` changes it.

A CI release carries, besides the `.mcfw` files, deltas from the three previous releases of the board and role (`.mcfd`: the envelope of the new release,
the length and SHA-256 of the image the delta is from, and a compressed bsdiff patch; `ota-sign delta` / `verify --base`).

The commands are the same on a repeater (console over USB or admin over LoRa) and on a companion (the app's CLI,
`meshcore-cli ... cli <command>`, the remote CLI from an allowed contact). In the app, a companion has them
as custom variables: the same name with `_` in place of the dot, and the actions are `fw_do`.

```
fw                                # what is installed, channel, mode; what is happening and what comes next
fw check                          # check now and download (fw_do:check)
fw update                         # check, download and install at once (fw_do:update)
fw install                        # install what was downloaded (fw_do:install)
fw rollback                       # go back to the previous firmware (fw_do:rollback)
set fw.auto off|download|install  # by itself: nothing / download / download and install (fw_auto)
set fw.channel stable|dev         # (fw_channel)
set fw.source auto|<name>|<key>   # whom to take from over LoRa; auto: the server, without it the best neighbor (fw_source)
```

`fw` answers with two lines (three on a repeater with `fw.serve on`) and fits in one LoRa reply:

```
0.8.3-dev.1 #45 dev, auto install
downloading 0.8.4 #47 from PKIO: 40 of 64 KB
serves heltec-v4/repeater 0.8.4 #47 (64 KB)
```

The first line is the release and build number, the channel and the mode; the second is what is happening: `next check 04:13`,
`asking nw.ommesh.ru`, `up to date, asked PKIO at 16:13`, `0.8.4 #47 ready (64 KB): fw install`,
`installing 0.8.4 #47: restarting, silent for 1-2 min`, `on trial, kept in 1 min (fw rollback: back to
0.8.3-dev.1 #45)`, `failed: <why>; next try 17:30`; the third is what it holds for its neighbors. The same states
are shown in Russian by the "Firmware" page on a repeater and the "Update" page on a companion (T-Echo, Heltec);
`fw_status` holds the second line. A build takes its release name (`0.8.3-dev.1`) from `MCFW_VERSION`.

Only with a pinned root. The first check comes 10 minutes after boot, then every 12 hours
(each repeater with its own offset of up to an hour, so the network does not restart all at once), and after an error, in an
hour. `download` downloads and waits for `fw install`; `install` installs by itself and restarts into a trial
run: the firmware is kept if it has run for 2 minutes, and one that fails to get there three times is rolled back by itself.
A node does not install a rolled-back release by itself again, whether it rolled back by itself or by `fw rollback`; `fw check` and `fw update`
will install it. Turning the mode on on a companion starts a check at once.

A repeater that serves updates (needs Wi-Fi; the delta is kept in the tail of the running firmware's slot, up to 512 KB):

```
set fw.serve on                   # hand updates on to neighbors (off: do not)
set fw.server nw.ommesh.ru        # the release server (HTTP, port 80; host:port is allowed); a companion has it too
```

With no connection to the server (no Wi-Fi, or the server is unreachable) a repeater takes the delta from a neighboring repeater over
LoRa, as a companion does: with the same FW_QUERY/FW_GET requests, directly, from a neighbor with `fw.serve on`. It asks
up to four neighbors heard directly in the last two days, best SNR first; one that does not answer
twice is skipped. `set fw.source PKIO` (the neighbor's name from its advert, or the start of its key, 8 hex digits or more)
means from that neighbor only. A chunk is 156 bytes, with a 3 s pause between chunks: with the request and the reply that is ~4 s per
chunk and about a quarter of the airtime nearby; a 40 KB delta arrives in some 20 minutes. Repeating goes on as
usual meanwhile. Only what the pinned root has signed is installed.

A companion on Wi-Fi (Heltec V3/V4, Wireless Paper, XIAO C6 with `wifi.ssid`) asks the release server
itself and takes the delta the same way as over LoRa: in chunks straight into the update session, as they
arrive over HTTP; the whole file is not stored anywhere, no room next to the image is needed, and the air is not used.
The server is `set fw.server` (nw.ommesh.ru by default); the app has no variable for it. Without Wi-Fi, or
when the server is unreachable, the companion asks the best repeater it hears directly (or
`fw.source`: a contact's name or key; with it, only that repeater over LoRa, even on Wi-Fi). All in one
go:

```
meshcore-cli -s COM4 set fw_auto install
meshcore-cli -s COM4 cli "fw"
```

Channels: a CI release is built as `dev` (the default, a pre-release on GitHub) or `stable`; the channel
is written in the signed manifest (the `dev` flag) and is covered by the signature. By default devices follow
`stable` and take only stable releases by themselves; with `set fw.channel dev`, all of them. A node does not install a release older than
the one it runs: from dev it moves back to stable with the next stable release.
By hand (USB, BLE, the app, `ota_app.py`) any signed release can be installed.

The requests are anonymous (`ANON_REQ` with kinds `0x1C` FW_QUERY and `0x1D` FW_GET), sent only directly to a neighbor,
not by flood; a repeater answers at most once a second. A chunk is 156 bytes, and between chunks the companion waits
~1.2 s so as not to occupy the air. A T-Echo delta between adjacent releases is usually within a few
kilobytes (0.5.0 → 0.5.1: 986 bytes), that is, seconds to minutes of airtime.

## Wi-Fi and MQTT

```
set wifi.ssid <network>
set wifi.pwd <password>
set wifi.enabled off         # turn Wi-Fi off without forgetting the network; on turns it back on
set mqtt.iata OMS            # region code in the topics; UNSET: do not publish
set mqtt.ommesh on           # meshcoretel is on by default; ommesh is the only other broker
set mqtt.tx on               # publish the node's own transmissions too
get mqtt.status              # wifi:up ntp:up iata:OMS meshcoretel:up ... ommesh:up ...
```

Network settings take effect on restart. With Wi-Fi connected, `fw wifi` serves the upload
page at the node's address on the local network instead of an access point (uploading only with the code from the reply).

## Network time

The default time server, nw.ommesh.ru, is not run by this project; `set time.server` changes it. The server
signs its time with a key built into the firmware (`be02833c`), and a node checks that signature itself, not the
repeaters and gateways on the way.

- **Beacon.** A repeater with internet and `time.serve on` (a gateway) sends the signed time `time.beacon` times a day (4 by
  default) as a GRP_DATA flood packet in the `#time` channel. A node moves its clock by it
  only forward: a recorded beacon is always behind. A beacon that is more than a minute behind the clock
  makes a node in `auto` mode ask the gateway. A gateway skips its own beacon if it heard
  someone else's in the last half period.
- **Request.** An ANON_REQ with kind `0x1E` and a random nonce to the gateway, by the path its beacon or
  advert came by (bit `0x4000` in feat1). The gateway gets `GET /time/<nonce>` from the server and returns the token; the node
  sets its clock to `t + RTT/2` and does not take a reply later than 30 s. Only a request moves the clock back.
  A node asks after boot if it has heard no beacon for 15 minutes (a remembered gateway, after
  1–10 minutes), when a beacon was behind, and on `time sync`.
- A correct clock does not move further than 30 s plus 0.5 % of the time since the last sync, whatever arrives.

```
get time.status              # trusted 2026-11-15 12:04:32 UTC, beacon from 1A2B3C4D 2 hops, 41 min ago; ...
set time.sync listen         # off | listen (the default: beacons only) | auto (beacons and requests)
time sync                    # ask the gateway now
set time.serve on            # be a gateway (needs Wi-Fi)
set time.beacon 4            # beacons a day, 0–24
set time.server nw.ommesh.ru
set time.key default         # the server's key (from the USB console only)
```

A companion has the same `get time.status`, `set time.sync`, `time sync` in the console and the custom var
`time_sync` (`off`, `listen`, `auto`, `now`).

## Sensors

I2C sensors go into telemetry in the CayenneLPP format, as in upstream: every sensor found
takes its own channel, in order from 2 (channel 1 is the node itself, the battery voltage). On the Pro Micro the I2C
bus is on SDA P1.04, SCL P0.11; a missing sensor simply drops out of the telemetry, and a stuck bus does not
hold up the repeater (a timeout on every operation). A sensor can either be compiled in (when it needs
compensation math or a CRC check) or be **delivered as text without a rebuild** (`sensor add`),
for linear register sensors.

Built-in drivers (Pro Micro): AHTX0 (AHT10/20), BME280, BMP280, INA219 and SHT3X (SHT30/31/35,
0x44/0x45; upstream does not have it, so its channel comes after the others) are always there; SHTC3 and SHT4X are behind
the `extra-sensors` feature (off by default: the image has to fit in the 340 KB of the old update scheme;
`cargo build --release --features extra-sensors`). SHT4X and SHT3X sit on the same addresses but
differ in their commands, so one driver does not accept the other's chip.

At boot the firmware probes the whole I2C bus; `sensor scan` shows what was found (on a repeater in
the console and over LoRa, on a companion in the app's CLI): the sensors by telemetry channel with their addresses, and
the addresses that answer but are not recognized by any driver.

```
sensor scan                       # > ch2 AHTX0 0x38, ch3 BMP280 0x77, not known: 0x3C
```

A repeater on any board adds the chip temperature to its telemetry (channel 1, after the sensors, as in
upstream), even with no sensors and to a guest. On the ESP32 (Heltec, T3-S3, XIAO C6) it is the die's built-in
sensor: it reads 10–20 °C above the surrounding air and is updated once a minute along with the
battery. On the ESP32-S3 the factory correction from eFuse is added to the reading, as in ESP-IDF.

The Pro Micro companion reports the same built-in sensors (and the chip temperature on channel 1): to the app
always, to others if its telemetry settings allow environment data, as in upstream.
A companion has no text sensors: `sensor add` is a command of the repeater's console.

A text sensor is described in one line, is stored in flash and survives a restart (up to 8 of them):

```
sensor add <name> <address-hex> [init=<reg>:<hex>[,<reg>:<hex>]...] <field>...
  field = <lpp>@<reg>:<length><b|l><s|u>[p][*<multiplier>][+<offset>]
sensor list                       # what has been added
sensor del <name>                 # remove
```

`length` is 1..4 bytes, `b`/`l` is the byte order (big/little-endian), `s`/`u` is the signedness; the
register read gives `value * multiplier + offset` (both optional; the multiplier is 1 by
default, the offset 0; a negative offset is written `+-273.15`). `p` after the signedness means
that an SMBus PEC byte follows the data, and it is checked (MLX90614 and the like). `init=` is one-time writes
to registers after the sensor is detected (for example, INA226 calibration). `lpp` is the CayenneLPP type, one of
`volt cur pow temp hum pres alt`. All the fields of one sensor go to its one channel.

```
sensor add ina260 41 volt@02:2bu*0.00125 cur@01:2bs*0.00125 pow@03:2bu*0.01
sensor add mlx 5a temp@07:2lup*0.02+-273.15      # MLX90614 object T, kelvins -> °C, with PEC
```

The line is parsed on entry: `sensor add` answers `OK` or `err: <what is wrong>`, and a sensor of the same name
is replaced. This covers the whole linear-register tail (the INA family, simple barometers,
MLX90614) without flashing for every sensor.

## Migrating an existing node (keeping its ID)

```
cargo run -p provision -- --prv-file key.txt --prefs prefs.txt --admin <pubkey> --clock <unix-time> --out part.bin
espflash write-bin 0x400000 part.bin
```

`key.txt` is the key from `get prv.key` (128 hex characters). A file, not `--prv <key>`: other users of the machine
can see the command line, and it stays in the shell history.

## Checks

`cargo test -p meshcore`: keys/signatures/ECDH are checked byte for byte against the upstream C library,
AES/HMAC against FIPS-197/RFC 4231, regions against an independent implementation; end-to-end scenarios
(forwarding, login, CLI, TRACE, regions, dynamic CR, OTA over LoRa, the MQTT queue) are in `tests/network.rs`,
the room server (login, posts, delivery and ACK, keep-alive, room password, living alongside a repeater) in `tests/room.rs`,
the companion (messages direct and through a repeater, channels, login/status/CLI on a repeater, telemetry, path discovery,
import/export, the queue, CLI and signing) in `tests/companion.rs`; delta updates in the tests of `ota.rs`.
Companion compatibility with the apps: `cargo run -p companion-sim`, then
`python tools/companion-sim/interop.py` (the official `meshcore` library, 45 checks).

## Not supported

Deep sleep, sensors on boards other than the Pro Micro, GPS on boards other than the T-Echo, bridges (RS232/ESP-NOW), protocol V2.
