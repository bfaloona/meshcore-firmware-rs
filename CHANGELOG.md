# Changelog

What changes from release to release, for node owners. Newest releases on top. The release notes on
GitHub are taken from here: a release is not built until this file has a section with its version
(`## 0.9.0-dev.2` and so on). A change that will go into the next release is written into
its section right away, in the same commit. A stable release is a dev release that has lived 7 days on the test
nodes; it has no section of its own, its notes are assembled from the sections of the dev releases since the last
stable.

The sections up to and including 0.9.0-dev.29 come from [cm4ker/meshcore-rs](https://github.com/cm4ker/meshcore-rs); from that point this repository continues on its own.

## 0.9.0-dev.29

### Repeater telemetry on ESP32

- **ESP32 chip temperature in the telemetry of the repeater and the built-in room** (`Heltec V3/V4/Paper`, `LilyGo T3-S3`, `XIAO C6`, #68): added a driver for the built-in die temperature sensor (`mcu_temp`); readings are sent on channel 1 (as in upstream `board.getMCUTemperature()`) and refreshed at startup and once a minute together with the battery voltage, even without external I2C sensors.
  - On `ESP32-S3` the reading is implemented directly through the `SENS` registers, with switching of measurement ranges and the factory calibration from eFuse (`TEMP_CALIB`) applied, as in ESP-IDF; on `ESP32-C6` the `esp-hal::tsens` driver is used.
  - The sensor is switched on for each measurement and off after it, so as not to conflict with the Wi-Fi PHY (`phy_xpd_tsens`).
  - Deltas from `0.9.0-dev.28` (RAM layout unchanged): `ESP32-S3` repeaters 36–54 KB, `XIAO C6` 23 KB; companions and all `nRF52840` boards have no code changes.

## 0.9.0-dev.28

### Smaller firmware and lower RAM use during OTA

- **Compact streaming DEFLATE/zlib decoder instead of `miniz_oxide`** (all boards): our own pure Rust decoder (`crates/meshcore/src/inflate.rs`) with full support for RFC 1951 (stored, fixed and dynamic Huffman, including empty and single-symbol distance trees from `zopfli`) and RFC 1950 (zlib header check and Adler-32), without `unsafe`. It takes ~2.3–3.0 KiB of code instead of the ~7.8–8.9 KiB of `miniz_oxide` + `adler2`, and **~1.1 KiB of heap instead of ~11 KiB** (−10 KiB Heap during OTA on every board).
- **Shared AES-128 for LoRa and BLE** (`T-Echo`, `Heltec V3/V4/Paper`, `T3-S3`, `XIAO C6`): `meshcore-ble` uses `meshcore::crypto::aes128_encrypt_block` through `Config`, removing the second AES-128 implementation and the duplicate `SBOX` table (~0.8–1.1 KiB).
- **`panic = 'immediate-abort'` for `LilyGo T3-S3`** (`T3-S3`): enabled in the release profile, as on `Heltec` and `XIAO C6`; the images shrank by **~100–101 KiB** (to 982 / 905 KB, RAM layout unchanged). The one-time delta from `0.9.0-dev.27` on `T3-S3` is 193 / 169 KB (above the 160 KB automatic update threshold over LoRa: nodes on `r285` update over Wi-Fi, USB, BLE or by hand with `fw update`).
- **Image totals** (deltas from `0.9.0-dev.27` on `nRF52840` 24–40 KB, on `Heltec`/`XIAO C6` 39–61 KB, RAM layout unchanged): `Pro Micro` / `T096` / `T114` / `T-Echo` −5.2…6.1 KiB, `Heltec V3/V4/Paper` −5.9…6.5 KiB, `XIAO C6` −5.3…5.4 KiB, `T3-S3` −100…101 KiB.

## 0.9.0-dev.27

### Smaller firmware

- **UI rendering split by role and release build cleanup** (all boards with screens): the debug overlap tracker `Recorder`/`Probe` is moved behind the `samples` feature (tests and `ui-preview`), and screen drawing is split into `render_companion`, `render_repeater` and `render_repeater_net`; each firmware no longer carries the pages, icons and tables of the role it does not use (on `ESP32-S3` `<String as Debug>::fmt` and the `grapheme_extend` tables are gone too).
- **Unified fonts and the numeric `HUGE_DIGITS`** (`T-Echo`, `Heltec OLED`, `Pro Micro`, `T096`, `T3-S3`): all screen classes are brought to the single bold face `crox*hb_tf` (as earlier on `T114` and `Wireless Paper`), and on `T-Echo` the large digit font is moved from `u8g2_font_inr33_t_cyrillic` (9.6 KiB) to `u8g2_font_inr33_mn` (853 B).
- **Compression of the built-in `T-Echo` installer** (`T-Echo`): `installer.bin` is stored in the firmware compressed with DEFLATE and unpacked before control is handed over, as on `Pro Micro` and `T114`.
- **`log` turned off in release on `nRF52840`** (`Pro Micro`, `T-Echo`, `T114`, `T096`, `MeshPocket`): `log/release_max_level_off` is enabled (as on `ESP32`, −7.3…7.8 KiB per image); the interactive USB CLI and the output of crash codes `last reset: E01–E08` to the console and `boot_log` are kept.
- **`u128_div_rem` removed on `ESP32-S3`** (all boards): division by `10` in `scale_pow10` is moved to 32-bit arithmetic (`div10_u128`, −2.2 KiB on `Heltec`/`T3-S3`).
- **`XIAO ESP32-C6` moved to `nightly-2026-10-01` with `build-std` (`optimize_for_size`) and `panic=immediate-abort`** (`XIAO C6`): the images shrank by **~102–107 KiB** (to 1.05 / 1.11 MB), noticeably widening the slot's headroom for the cache of the serving `fwstore`.
- **Image totals** (deltas from `0.9.0-dev.26` on all production boards 50–71 KB, with no shift of the RAM layout on `ESP32-S3`): `T-Echo` −29…30 KiB, `Pro Micro`/`T096` −19…20 KiB, `Heltec V3/V4` −17 KiB, `T114` −15 KiB, `T3-S3`/`Paper` −12…14 KiB, `XIAO C6` −102…107 KiB.

## 0.9.0-dev.26

### Reliability of flash storage and OTA

- **Fault-tolerant contact log and snapshot protection** (all boards, #54, #55, #51):
  - A write to the ring log of contacts now commits the `LOG_MAGIC` marker last (after the header and body), aligns large snapshots to sectors and protects the last complete copy from being overwritten or erased on repeated failures (including for the full list of 350 contacts on `T096`/`MeshPocket`).
  - An incomplete scan or a flash read error is no longer taken for an empty log and does not start an overwrite of the contacts or a move without them in `lend()`.
  - The companion keeps the flag of a deferred contact save on a write error and retries after the regular 30 s interval.
- **Protection of paired settings and the rescue area during OTA** (`ESP32` and `Pro Micro`, #59, #61, #62):
  - `save_pair` no longer erases the slot with the settings or the key on a read error of the paired sector.
  - In the partition lending mode (`lend`/`take_back`) the write position after a failure is restored by the scanner, the rescue mark is removed by zeroing the magic instead of erasing the sector with records, and on a switch failure the live state is synchronized with a cold `mount()`.
- **Ownership of the OTA session until `COMMIT` completes** (all boards, repeater and companion, #47): resetting the resume offset on the move to `Ready` no longer loses ownership of the open session; on a `COMMIT` failure it is released correctly, someone else's manual upload is not interrupted, and an update downloaded by hand with `fw.auto off` stays ready for `fw install`.

### Radio drivers and GPS

- **SPI error handling and correct release of `NSS` on `SX1262` and `LR2021`** (all boards, #46, #53): errors of the bus and of the `NSS` line are no longer silently dropped and are returned as `Error::Spi` (with a mandatory `flush()` before `NSS` is released), letting the modem recovery mechanism kick in.
- **Timings and the CAD completion check on `LR2021`** (`XIAO C6`, `T3-S3`, #52): the CAD timeout is calculated from the symbol duration (including `SF12/BW31.25`), and the channel is considered free only when `IRQ_CAD_DONE` is present without `IRQ_CAD_DETECTED`.
- **Coherent GPS UTC time with no jump at midnight** (`Heltec`, `T-Echo`, `T114`, `T096`, #48): the time is taken only from a complete valid `RMC` sentence with an independent freshness mark; `GGA`/`GSV` are no longer glued to yesterday's date and do not extend stale time.

### Protocol, USB framing and companion

- **Routing and protocol protection** (all boards, #58, #50, #57):
  - An `ADVERT` with an unsigned tail beyond `MAX_ADVERT_DATA_SIZE` is rejected (closes a bypass of flood deduplication).
  - Validation of `TRACE` routes does not allow an overflow of the 6-bit SNR counter (`63` hops) or a silent truncation of the route.
  - Truncated `CMD_SET_DEFAULT_FLOOD_SCOPE` commands (2–47 bytes) return `ILLEGAL_ARG` instead of silently clearing the scope.
- **Companion and USB** (all boards, #44, #45, #49, #56, #60):
  - The buzzer setting (`buzzer_quiet`) is saved to flash and survives a reboot.
  - The sound notification for incoming messages works on boards without a screen too.
  - Manual adding (`CMD_ADD_UPDATE_CONTACT`) moves a temporary contact after an anonymous request into the permanent table.
  - The command parser drops frames longer than `MAX_FRAME_SIZE` entirely, and on `Pro Micro`/`T114`/`T096`/`T-Echo` resets its state when the USB port is closed (`DTR`) or on an endpoint error.

### Sensors

- **`INA226` driver fixes** (all boards with I2C, #42, #43): the unsigned range of the power register is kept (`u16`, values ≥ 20 W are no longer zeroed) and the documented die revision `DIE_ID = 0x2261` (TI SBOS547C) is supported.

## 0.9.0-dev.25

### Robustness and resuming of updates over LoRa

- **Resuming updates over LoRa after a break or a reboot of the serving node** (all boards, repeater and companion, #40): when the link is lost (`stopped answering`) or the file on the serving node is changed or evicted (`status::CHANGED`), the open OTA session is no longer dropped. The node goes into a pause (`paused X of Y KB`, on the screen "Pause · HH:MM" with a progress bar) and repeats the request after 5 minutes (for up to 2 hours, or at once on `fw check` / `fw update`); if the neighbor (or another neighbor with `fw.source auto`) serves the same delta, the download continues from the saved offset. On the `Pro Micro` / `Heltec T114` companions, where OTA borrows the contacts area, a long pause still frees the slot.
- **Adaptive timeout, backoff and tracking of every sent `tag` in a LoRa update** (all boards, #40): the receiver accepts a late answer to any of the last attempts for the current piece, lengthens the wait on retries (`8 → 12 → 18 → 27 → 40 → 60 s`) and adjusts the base timeout to the neighbor's real RTT. This removes the breaking off of long updates under `dutycycle` (`TxBudget`) and temporary load on the air.
- **Repeater fixes**: `FW_QUERY` / `FW_GET` answers from a neighbor that is also present in the `ACL` are now passed to the automatic update correctly; the rate limiters (`fw_limiter`, `anon_limiter`, `discover_limiter`, `timeserve`) are moved to monotonic time and do not depend on clock changes.

## 0.9.0-dev.24

### Radio, routing and repeater reliability

- **Shared airtime budget for the repeater and the built-in Room Server** (all boards, #28): the repeater and the built-in room now share a single `dutycycle` and a transmit scheduler that prioritizes answers.
- **Low `dutycycle` limits (`1..9%`) are kept** (all boards, repeater and companion, #23): the upper bound of `airtime_factor` when settings are loaded is raised from `9.0` to `99.0`, so `set dutycycle 1` (1% of airtime) is no longer reset to 10% after a reboot.
- **Hop limit for flood retransmission** (all boards, #32): the repeater stops retransmitting flood packets that have reached the maximum of the encodable path (`63` hops).
- **Exact timings and protection from SX1262 hangs** (all boards, #27, #24): the timings of CAD and of the hardware TX timeout are calculated from the effective channel bandwidth; a transmit watchdog timeout is added (`with_tx_watchdog`); on `Pro Micro` SX1262 recovery is added for a failure to start or to return to receive.
- **Extension protocol `MCRS v3`: paged ACL reading** (all boards, #31): the `SUB_ACL_PAGE` subcommand (`0x70 0x04 <offset>`) is added, which lets long ACL lists of a repeater and a room be fetched in parts within the LoRa packet limit.

### Reliability of storage, clock and OTA

- **Fault-tolerant storage of the clock and adverts** (all boards, #26, #33): the saved time is written to a log protected against power loss (interrupted records are dropped at boot), and the ring buffer of adverts keeps the previous record when an append fails (keeping to the `nWRITE ≤ 2` limit on nRF52840).
- **Safe OTA rollback** (ESP32 and nRF52840, #29, #25):
  - On ESP32 the OTA rollback state machine is fixed for slot selection errors.
  - On nRF52840 (in-place OTA) the firmware no longer installs an update silently without a rollback plan: when staging is short of space `NoRollbackSpace` is returned, the session stays open, and the CLI (`ota_app.py` / `meshcore_ota.py`) asks for explicit confirmation (`--allow-no-rollback`).
- **Timely servicing of ESP32 in light sleep** (`Heltec V3/V4/Paper`, `T3-S3`, `XIAO C6`, #30): the repeater's wake-up from light sleep is tied to the nearest deadlines of the background maintenance tasks.

### Power consumption, sensors and Pro Micro peripherals

- **Triggered measurement mode for `INA219` and `INA226`** (all boards with I2C sensors, #34): after each measurement the chip is put into `power-down` mode and starts a single conversion only at the moment telemetry is polled.
- **Lower consumption with the OLED off on `Pro Micro`** (#35): when the screen is dark, the loop waits for the button interrupt with no needless wake-ups.
- **Support for the external RTCs `DS3231` / `DS3231M` on `Pro Micro`** (#37): automatic detection over I2C and keeping exact time when there is no network or after a reboot.
- **Optional `L76K` GPS with duty cycle on `Pro Micro` (repeater)** (#38): enabled by the `mesh-repeater-gps` feature, it wakes periodically to get a position fix and keeps the last confirmed position between cycles.

### Update application (`tools/ota-app`)

- **The desktop and Android flasher is updated** (#22): support for signed `.mcfd` deltas, direct flashing of `.mcfw` through the ESP bootloader and over Android USB, offline checking of firmware and Bluetooth, and saving of operation logs to `Downloads` are added.

## 0.9.0-dev.23

### Protection from flood storms and a larger ACK buffer

- **Companion (all boards)**:
  - The table of expected `ACK`s is extended from `8` to **`32`** slots (8 main + 24 in overflow), so that early acknowledgements are not evicted when a series of messages or P2P datagrams is sent quickly.
  - An optional **`flood.guard`** mode is added (`set flood.guard on|off`, the app variable `flood_guard`, off by default): it deduplicates repeated incoming `TXT_TYPE_PEER_DATA` packets (the last 32), limits repeated `PATH+ACK` flood answers to a 20 s window (on a repeat it answers directly over the return or the saved path) and protects a fresh short route (≤ 2 hops, confirmed ≤ 180 s ago) from being overwritten by a long detour.
- **Repeater (all boards)**:
  - Optional settings are added: **`seen.size`** (`set seen.size 160..512`, default `160`) to enlarge the packet deduplication table, and **`flood.ttl`** (`set flood.ttl 0|5..60`, default `0`, which is off) to drop stale transit flood packets in the `outbound` queue, plus the `flood_expired` counter in `stats-packets`.

### Migration from upstream C++ MeshCore (Pro Micro / Heltec T114)

- **Automatic read-only import of settings on the first start** (`Pro Micro`, `Heltec T114`, repeater): with a clean `DATA_REGION` area the firmware reads the existing `InternalFS` (LittleFS v1 at `0xED000..0xF4000`) and carries over the node key (`_main.id`), the settings (`prefs.json` or the legacy `com_prefs`) and the ACL (`s_contacts`), without touching the upstream area.
- **`tools/uf2/elf2uf2.py`**: the `--zero-crc` flag is added, to find a 4-byte padding that gives `CRC-16 == 0x0000` (keeps in-place OTA working after flashing through BLE DFU).

## 0.9.0-dev.22

### Clearing the guest password and `owner.info` without a trailing space

- **Clearing `guest.password` and `owner.info` in the CLI of the repeater and the room** (all boards): the `set guest.password` and `set owner.info` commands are now accepted both without an argument or trailing space (resetting the value to an empty string) and in the earlier format with a space at the end (`set guest.password `). This fixes clearing the guest password in the local USB/UART console (where trailing spaces are cut off) and in consoles that do a `trim()` before sending.

## 0.9.0-dev.21

### No more pixel garbage on the OLED after a reset (#20)

- **The SSD1306 GDDRAM is cleared before the panel is switched on** (`Heltec V4`, `Heltec V3`, `LilyGo T3-S3`, `Pro Micro`, repeater and companion): after a reset and a power cycle of Vext the internal video memory of the SSD1306 holds random garbage, which used to light up briefly on the screen before the first frame was drawn (because `ssd1306::init` and `INIT` on Pro Micro sent `0xAF` right away). Now the GDDRAM is zeroed with the display off (`0xAE`), and the panel is switched on only when the first real frame is output; this also removes the false flash at startup in the `screen_mode = manual` and `off` modes.

## 0.9.0-dev.20

### `meshcore-rs` extension protocol (MCRS v2): binary P2P transport

- **The `MCRS` extension protocol is updated to version `2` (`MCRS_VERSION = 2`)** with the `cap::PEER_DATA` flag (`1 << 16`) for companions:
  - The companion commands `SUB_SEND_PEER_DATA` (`0x70 0x01`) and `SUB_SYNC_PEER_DATA` (`0x70 0x02`) are added, as well as the push notification `PUSH_CODE_MCRS` (`0xE0 0x03`, `SUB_PEER_DATA_WAITING`).
  - Binary P2P datagrams of up to **150 bytes** are carried over the standard encryption of `PAYLOAD_TYPE_TXT_MSG` (`TXT_TYPE_PEER_DATA = 0x38`), support `ACK`, route return (`path return`) and retries (`attempt > 3` through `ext_attempt`), and are relayed transparently by existing repeaters without updating them.
  - Incoming `PEER_DATA` packets are stored in the shared `offline_queue` queue, separated by tag: `CMD_SYNC_NEXT_MESSAGE` skips them (full compatibility with old and third-party clients), and `SUB_SYNC_PEER_DATA` takes only them.
  - Companions now also answer the remote LoRa request `REQ_TYPE_MCRS SUB_INFO` (`0x70 0x00`).
- **Minimal OTA delta size**: the original layout of `struct Companion` is kept, and the new cold handlers are moved into `#[cold] #[inline(never)]` (and on nRF52840 boards into the `.mcrs` section after `.rodata` in `memory.x`), so the companion firmware grows by **+1.36 KiB** on nRF52840 and **+1.76 KiB** on ESP32-S3, and the net `.mcfd` delta is **~17 KiB** / **~22 KiB** (2.3–3× smaller than a naive implementation).

## 0.9.0-dev.19

### I2C sensors (BME280, SHT31 and others) on Heltec V3 / V4

- **Support for external I2C sensors on `Heltec V4` and `Heltec V3` (repeater and companion)**: on `Heltec V4` the sensors share the OLED bus `I2C0` (`GPIO17`/`GPIO18`, `SharedI2c`), and on `Heltec V3` (where `17`/`18` are not brought out to the headers) a dedicated `I2C1` bus is used on the standard external pins `SDA=GPIO41` / `SCL=GPIO42` (and the GPS on V3 is moved to its standard pins `47`/`48`/`26`, so as not to hold `GPIO42` `LOW`). At startup `AHTX0`, `BME280`, `BMP280`, `INA219`, `INA226` and `SHT3X` are scanned in the order of the upstream channels; the `sensor scan` command, CayenneLPP telemetry (polled every 15 s) and the `SENSORS` flag in MCRS work.
- **User sensors (`sensor add`) are saved on ESP32 repeaters**: loading and saving of `Blob::Sensors` is added to the shared `repeater_app` loop, so that the descriptors survive a reboot.
- **Correct handling of bus timeouts in `Sensors::scan_bus`**: with a hung bus on ESP32 (`esp-hal` software timeout) the scan ends with the note `the bus is stuck` instead of writing every address down as `not known`.

### `meshcore-rs` extension protocol (MCRS v1)

- **The `MCRS` extension protocol is added (`MCRS_VERSION = 1`, prefix opcode `0x70`)** with the `INFO` subcommand (`0x00`) on the companion (USB / BLE / TCP) and on the repeater/room (LoRa `CMD_SEND_BINARY_REQ` and the local BLE OTA link). The answer carries the `MCRS` protocol version, the board and role code, the release number, the firmware version and a bitmask of hardware and software capabilities (`SCREEN`, `LED`, `BUZZER`, `GPS`, `WIFI`, `FEM_LNA`, `ADC_MULT`, `OTA`, `ROLLBACK`, `TIMESYNC`, `SENSORS`, `ROOM`, `BLE_OTA`, `WIFI_OTA`, `POWERSAVING`, `MQTT`).
- **The `mcrs` CLI command is added** on the companion and the repeater, to view the `MCRS` version, the build and the capability flags. Backward compatibility with the standard MeshCore v1.18 protocol is kept in full.

## 0.9.0-dev.18

### Answering ICMP ping over Wi-Fi

- **Automatic answering of ICMP Echo (`ping`) is enabled on all boards with Wi-Fi** (`Heltec V3/V4/Paper`, `LilyGo T3-S3`, `XIAO ESP32-C6`, repeater and companion): the `auto-icmp-echo-reply` flag is added in `embassy-net` (`smoltcp`); without it the firmware silently dropped incoming ICMP requests, despite an active Wi-Fi connection and an address obtained over DHCP.

## 0.9.0-dev.17

### Fix for INA219 readings on clones

- **The standard `INA219` configuration is restored (`0x399F`, 12 bits / 1 sample)**: the hardware averaging of 128 samples (`0x39FF`) from `0.9.0-dev.16` led to inflated current readings on some Chinese INA219 clones (~1.5–1.8 A at zero load).
- **The `INA219` current is read at the start of the sensor poll**: `REG_CURRENT` is now read by the first I2C request after wake-up (before BMP280/BME280/AHTX0 are polled), with the earlier order of CayenneLPP channels kept; the telemetry still gets the real current in sleep (`−6 mA` on Pro Micro / HT-RA62) with no incompatible ADC modes.

## 0.9.0-dev.16

### Lower power consumption on nRF52840 and INA219 current averaging

- **The FPU "insomnia" is fixed (nRF52840 Errata 87)** on all nRF52840 boards (`Pro Micro`, `Heltec T114`, `Heltec T096`, `Heltec MeshPocket`, `LilyGo T-Echo`, repeater and companion): before every `WFE` the `FPSCR` exception flags and the pending `FPU` interrupt are cleared, so the core reliably goes into System ON sleep between events.
- **`PWM0` is switched off at startup** (`Pro Micro`): the buzzer disables the `PWM0` generator right after initialization, so as not to keep the 16 MHz clock running on boards with `buzzer off`.
- **The 32 MHz crystal (`HFXO`) runs only with USB connected** (`Pro Micro`, `T114`, `T096`, `MeshPocket`): the external high-frequency oscillator is started on `VBUS` (through the `SoftDevice`, when it is active) and stopped after USB is disconnected.
- **Rare wake-ups of headless repeaters** (`Pro Micro` without a screen and GPS): the loop no longer wakes every 50 ms for nothing, and sleeps until the nearest timer (noise estimate every 2 s, packets, sensors, battery).
- **INA219 current averaging (128 samples / 68.1 ms)**: hardware averaging of the shunt is enabled in the `ina219` driver (`0x39FF` instead of the 532 µs `0x399F`), so that the telemetry shows the real average current in sleep and not the momentary spike at the moment of the I2C poll. On Pro Micro (Faketec + HT-RA62) the average receive current came to **6–7 mA**.

## 0.9.0-dev.15

### A concise instrument-style redesign of the screens

- **A single instrument style on all display classes** (OLED `128×64`, E-Paper `200×200`, E-Paper `250×122`, TFT `240×135`): the multi-line hints about the button on the home screen and the power-off screen are removed, as is the extra prose on the `Advert`, `Power`, `GPS`, `BLE` and `OTA` pages.
- **Compact 1-bit vector icons** with no new fonts: an envelope with an unread counter, a single hold pill `[◉ Action]`, icons for the radio beacon, power and GPS satellites, and a visual OTA download progress bar with percentages.
- **Short titles and formats**: `OTA` instead of the truncated `Updat...`, `BLE`, `Advert`, `Power`; compact hops and age (`0h`/`2h` on OLED, `2h · 14m` on wide screens), `3d 1h`, strict `RX`/`TX`/`CRC` and `Wi-Fi`/`IP`/`MQTT`/`NTP` tables, and concise OTA error reasons.
- **The repeater's QR contact page is removed**: the repeater has 1 page fewer (8 instead of 9, and 7 without the OTA window), and the built-in QR encoder and the unused large Cyrillic fonts are deleted, an additional saving of **2.7–6.7 KiB** of flash on different boards.

## 0.9.0-dev.14

### Major firmware shrink (−90…−108 KiB on nRF52840, −21…−36 KiB on ESP32)

- **More than 100 KiB free on all nRF52840 boards**:
  - **Heltec T096** companion: `361.5 → 267.7 KiB` (`+108.3 KiB` free out of 376 KiB).
  - **Heltec MeshPocket** companion: `363.8 → 269.3 KiB` (`+106.7 KiB` free out of 376 KiB).
  - **Heltec T114**: repeater `368.3 → 260.7 KiB` (`+127.3 KiB`), companion `363.4 → 267.2 KiB` (`+120.8 KiB`).
  - **Pro Micro**: repeater `362.9 → 257.6 KiB` (`+130.4 KiB`), companion `358.5 → 264.1 KiB` (`+123.9 KiB`).
  - **LilyGo T-Echo**: repeater `423.1 → 324.4 KiB`, companion `402.5 → 313.5 KiB`.
  - **ESP32 (Heltec V3/V4/Paper, XIAO C6, T3-S3)**: a further `21–36 KiB` saved through general optimization of the core and the cryptography.
- **How it was achieved**:
  - `dyn ota::Updates`, the `BTreeMap` in the companion and `core::slice::sort` (replaced with an in-place heapsort) are removed, the network stack is put behind `feature = "net"` (off on nRF52840), and `libm` and soft `f64` are removed.
  - The external crates `p256`, `aes`, `hmac` are replaced with compact implementations (constant-time P-256 ECDH for BLE LESC, FIPS-197 AES-128, RFC 2104 HMAC-SHA256); the unrolled loops in the 32-bit `curve25519-dalek` are rolled up; the built-in `installer.bin` is compressed with DEFLATE and unpacked into RAM.
  - For nRF52840, `build-std = ["core", "alloc"]` is enabled with `optimize_for_size`, `-Z location-detail=none`, `-Z fmt-debug=none` and `-C panic=immediate-abort`.
- **Compact crash codes `E01`–`E08` (nRF52840)**: instead of long panic texts, a crash reset records a structured code (`E01` a panic, `E02` out of heap `oom=<bytes>`, `E03`–`E07` Cortex-M hardware exceptions with `pc`/`lr`/fault registers, `E08` a SoftDevice failure) and the release number.
- **Over-the-air update from `0.9.0-dev.13`**: for nodes on `0.9.0-dev.13` the deltas are `128–136 KiB` (zopfli) and fit within the LoRa limit (`fw.auto`), and the forward plan (`181–190 KiB`) fits into the staging of all boards (including the `224 KiB` on T096/MeshPocket). After this step all further updates again go with a full rollback. Nodes on older in-place builds must first take `0.9.0-dev.13` (the bridge) or be flashed once over USB.

## 0.9.0-dev.13

### New: Heltec MeshPocket V1, screen mode and LED control

- **Heltec MeshPocket V1**: a companion build is added (`heltec-mesh-pocket-companion`) with an e-ink screen,
  a button, power management and in-place updates (as on T096).
- **Screen mode (`auto`/`manual`/`off`) and the LED (`led`) on all boards**: the screen can be left
  automatic, switched to manual turn-on by the button or turned off entirely (`set screen` /
  the `screen` variable in the app), and the LED can be turned on and off (`set led on|off` / `led`).

### In-place updates (Pro Micro, T114, T096, MeshPocket): a transitional bridge

- **A large update is installed without a rollback plan when staging is short of space**: if the forward
  update plan has fully passed the page-by-page SHA-256 check and fits in the staging zone, but the reverse
  rollback plan does not fit beside it, the update is now installed without a rollback plan (the header in the
  rollback zone is wiped, the trial mode is not started). Flash write errors, running out of heap or a failed
  integrity check still cancel the install.
- This release serves as a transitional bridge for the next major shrink of the nRF52840 firmware: nodes on
  `0.9.0-dev.13` will be able to take the shrunk release over the air (`fw.auto` / LoRa / BLE) without a USB connection.

## 0.9.0-dev.12

An empty release: no board's code has changed since 0.9.0-dev.11, the images in it are the same, only the
number and the version differ. It was built to check the delivery and install of an update over OTA on nodes with 0.9.0-dev.11
(T096, Heltec Paper, Pro Micro / Wan10).

It has no new images, so it is held from promotion to stable (the line `hold` in the release
notes): stable nodes have nothing to take from it. A node on 0.9.0-dev.11 goes back to its
earlier firmware after it as usual: with `fw rollback`, or by itself if the trial run fails.

## 0.9.0-dev.11

### Fixes: in-place updates with a large number of contacts, and OTA error handling

- **Streaming transfer of contacts during an update (Pro Micro, T114, T096)**: `Store::lend()` and
  `Store::take_back()` now pack and unpack the contacts snapshot as a stream, in 256-byte chunks
  on the stack, instead of allocating up to ~81 KiB on the heap at once, and `comp_log_append` no longer reads
  the previous snapshot into RAM for the sake of the log position. The data transfer (`FirmwareTarget::prepare()`) now
  runs in `BEGIN` **before** the ~43 KiB zlib buffer (`Inflater`) is allocated, and `contacts_load()` and
  `contacts_serialize()` allocate memory exactly by the number of contacts (`reserve_exact` / `with_capacity`).
  On T096 with 180–250 contacts and active BLE, the out-of-RAM failure in `Store::lend()` goes away.
- **Honest error diagnostics and the tail of `log`**: `Loader::feed()` no longer swallows slot write or
  decompression errors through the fire-and-forget `REQ_TYPE_OTA_DATA` (before, any `write_chunk` error
  was shown as `pieces of the update are missing`), and returns the real cause at once. The CLI command
  `log` trims the tail to the frame size (175 B / 155 B for remote), so as not to cut off the last
  line with the error.
- **No automatic retries after an update fails**: if the download or the install of the update itself failed
  (on a companion or a repeater), the node stops automatic retries (`retry = 0`, no
  `next try ...`) and waits for `fw update` / `fw check` to be run by hand (also fixed: the instant
  retry with `at = 0` after `fw_install` fails on a companion, and `OTA_ABORT` on a failure on a repeater).

## 0.9.0-dev.10

An empty release: no board's code has changed since 0.9.0-dev.9, the images in it are the same, only the
number and the version differ. It was built to check the delivery and install of an update on nodes with 0.9.0-dev.9
(including a Pro Micro companion with a full contact list and in-place updates).

It has no new images, so it is held from promotion to stable (the line `hold` in the release
notes): stable nodes have nothing to take from it. A node on 0.9.0-dev.9 goes back to its
earlier firmware after it as usual: with `fw rollback`, or by itself if the trial run fails.

## 0.9.0-dev.9

### Fixes: in-place updates (T096, T114, Pro Micro) and T-Echo

- **Less memory when installing an update**: when a delta is parsed, adjacent copies within a
  page are now merged into one `COPY` operation (before, the 256-byte buffer cut a page into
  16 fragments), and the reverse plan for rollback counts the fragments in two passes and allocates memory
  exactly for them (16 bytes per record through `try_reserve_exact`, with no doubling and no panic when the heap
  runs short). The zlib decompressor (~43 KiB) and the temporary buffers are freed right after the last
  block is received, before the rollback plan is built. On T096 the memory peak at commit fell from ~103 KiB to ~11 KiB
  (a companion with dozens of contacts no longer crashes with OOM during an update), and the sum of the forward and
  reverse plans shrank by ~24 KiB.
- **Robust flash writes with BLE (nRF52840 with SoftDevice)**: erasing and writing pages through the
  SoftDevice make up to 8 attempts with a 20 ms pause and a poll of SoC events between them.
- **Safe handover of control to the installer (`hand_over`)**: on Pro Micro, T114, T096 and T-Echo
  the final erase of the application's first page (`0x26000`), the write of the installer's vectors and the reset
  are moved into RAM (`.data`), so that erasing the first page can never touch executing code.
- **`log` diagnostics on the companion (Pro Micro, T114, T096)**: after USB switches to companion
  frames only the text output to USB is turned off, and the ring buffer in RAM keeps taking
  warnings and errors (including the `plan_back` steps and the trial run records); the CLI command `log`
  returns the tail of this log.
- **Small checks**: `BEGIN` for in-place updates checks the headroom for the rollback shift right away
  (`raw_size + shift <= room`), the bound of the nRF52 trailer search is fixed (`..=`), and a check of
  `Header::len >= PAGE` and a `checked_add` in `plan_at` are added.

## 0.9.0-dev.8

An empty release: no board's code has changed since 0.9.0-dev.7, the images in it are the same, only the
number and the version differ. It was built to check the delivery of an update on nodes that are already on
0.9.0-dev.7: the delta from it is the release number, about a kilobyte, and in `fw` it shows as
`downloading 0.9.0-dev.8 ... from nw.ommesh.ru`.

For Pro Micro this is the first such check on the new images: the companion has grown to 359,497 bytes, the repeater
to 366,245, and a one-kilobyte delta must fall into place, and `fw rollback` must bring back the earlier image.

It has no new images, so it is held from promotion to stable (the line `hold` in the release
notes): stable nodes have nothing to take from it. A node on 0.9.0-dev.7 goes back to its
earlier firmware after it as usual: with `fw rollback`, or by itself if the trial run fails.

## 0.9.0-dev.7

### New: screen, speaker and solar panel on Pro Micro

Pro Micro got what SmartUI 0.22 has: a 128×64 OLED screen (SSD1306 on I2C, address 0x3C,
upstream pins SDA 8 / SCL 7, the same bus as the sensors), a speaker on pin 9 (P1.06) and an INA226
(0x44) next to the already supported INA219: the solar panel's current and voltage in the telemetry.

The screen turns on by itself if the panel answers on the bus: on the companion, home, messages, nearby,
radio, Bluetooth, update, advert and power off; on the repeater, identity, neighbors, traffic, radio,
power, update, advert and contact. The pairing PIN is shown on it. Without a panel the board works
as before, with no screen. The speaker is off by default: it may not be soldered on. When on
(`set buzzer on`, on the companion the `buzzer` variable in the app) it gives a short beep at startup
and on a new message; the setting is stored.

The Pro Micro images have grown: companion 309,409 → 359,440 bytes, repeater 300,129 → 365,940. The application
slot is the same (420 KiB), but the installer needs 32 KiB of it to shift the running image,
so the image limit is 388 KiB (397,312 bytes) instead of 340 KiB, and CI now checks it. Nodes on
releases that updated by moving (≤ r62) will not take such an image over the air: they need USB
once. The delta from 0.9.0-dev.6 is about 100 KB for the companion and 110 KB for the repeater, and it passes over LoRa.

## 0.9.0-dev.6

An empty release: no board's code has changed since 0.9.0-dev.5, the images in it are the same, only the
number and the version differ. It was built to check the delivery of an update on nodes that are already on
0.9.0-dev.5: the delta from it is the release number, about a kilobyte, and in `fw` it shows as
`downloading 0.9.0-dev.6 ... from nw.ommesh.ru`.

It has no new images, so it is held from promotion to stable (the line `hold` in the release
notes): stable nodes have nothing to take from it. A node on 0.9.0-dev.5 goes back to its
earlier firmware after it as usual: with `fw rollback`, or by itself if the trial run fails.

## 0.9.0-dev.5

### New: Heltec Mesh Node T096

A new board: Heltec Mesh Node T096 (nRF52840, SX1262 with the KCT8103L amplifier, TFT 160×80 ST7735,
GNSS UC6580), companion only: the crate `firmware/models/t096`, the release files
`heltec-t096-companion` (`.mcfw` and `.uf2`), board number 9 in the manifest. The firmware is the same companion
as on Pro Micro (BLE on the SoftDevice, USB, console, I2C sensors), with its own screen, GPS and
antenna control: CTX switches between the transmit path and the bypass, the receive LNA is set from the app
(`set radio.fem.rxgain on|off`), and the SX1262 power defaults to 9 dBm before the amplifier. The pins follow the
Heltec V0.2 schematic and upstream `variants/heltec_t096`.

The ST7735 160×80 screen shows the companion pages of the 128×64 class in the center of the panel, and the PIN for
pairing on it too; the TFT and the GNSS are powered from a shared VEXT, which is on while the screen or the GPS is needed.
The GNSS is on UARTE0, with a GPS page in the interface; when the power is switched off the board releases the UART, so as not to
pull the line into an unpowered module.

Updates are in place, as on T114, but with its own layout: the application at 0x26000..0x84000, below
the factory file system (0xD4000) 32 KiB remain for the shift, the installer at 0x8C000, and the companion's
data lies at 0x9C000..0xD4000 and moves to the spare area for the time of the install. Three failed
trial runs bring back the earlier image; if there is not enough room for the data, the install is canceled.
The first firmware goes in as a `.uf2` file (the `HT-n5262G` drive). The board has no deltas in this release, since it is in
a release for the first time, and moving from a local build to a release over the air needs a separately signed
delta from the exact `.bin` of that build.

Checked on the bench: the release `.uf2` (family, application address, image content), the storage
and update tests, and in simulation on two built images a signed delta, an install,
a rollback and a continued install after three interruptions at different steps. OTA on air and a rollback on a live
board are still to come; the 3.3 V low-battery threshold of the stock bootloader is not carried over yet.

### New: LilyGo LoRa32 T3-S3

A board on the ESP32-S3FH4R2 (4 MB flash, 2 MB PSRAM) with an SX1262 without a FEM: the crate `firmware/models/t3s3`,
the images `t3s3-repeater` and `t3s3-companion`, a 4 MB layout as on XIAO C6, two slots of 1.75 MB each.
The console and the link to the app run on the chip's own USB (Serial/JTAG), there is no GPS and no ESP-NOW bridge,
the battery is read through a 100k/100k divider on GPIO1 (×2, as in upstream), TX LED 37, button 0. The pins follow upstream
`variants/lilygo_t3s3`.

The screen is a 128×64 OLED on SSD1306 (I2C: SDA 18, SCL 17, RST 21), as on Heltec: the firmware finds it on the
bus by itself, and without a panel works with no screen. Power saving is also as on Heltec V4: `powersaving on`,
light sleep between packets, woken by the radio IRQ and the button; with a USB host connected sleep is not entered,
so that the console answers. The board's images are built in releases, so a node updates over the air like
the others (a local build does not know the root key: run `set fw.root` before the first update).

Checked on a live node on 2026-11-17 (MAC `ac:27:6e:cd:57:58`): `ver` answers `v1.18.0-rs`,
`get radio` gives `868.731,62.5,7,7` after `set radio`, `advert` goes out (the SX1262 really does transmit on these
pins), the panel is found on the bus (0x3C) and its driver comes up, `powersaving on` turns on,
`fw ble` gives a PIN for 15 minutes, `get wifi.status` shows the station's state, and `fw check` asks for
`set fw.root`, that is, it waits for a signed release, as a local build should.

The companion was checked with a phone running the MeshCore app: the node is visible over BLE (`MeshCore-…`), pairing
goes through with the PIN, and the app gets the name (set to `T3S3`), contacts from the air (PKIO, Wan11, OIL-C-1) and
the battery charge: 4.14 V, 95 %. So the screen, BLE, LoRa and the battery divider work together on this
board.

## 0.9.0-dev.4

### Pro Micro: in-place update, 420 KB for the firmware

Pro Micro updates the same way as T114 (below): the delta is laid out into a plan, the new firmware
is written over the old one, and rollback goes back by the reverse plan (by itself after three failed trial runs, or with
`fw rollback`). Room for a second copy of the firmware is no longer needed, and the firmware is given 420 KB instead of
340 KB (an image of up to 388 KB); the mechanism itself took ~18 KB: the repeater is now 299 KB, the companion 308 KB. Only
a delta from one of the last releases comes over the air; a full image comes as a `.uf2` or
`.zip` file.

The move is an ordinary update (over LoRa, BLE or through the app): firmware before this release installs
the new one the old way, by swapping, and the earlier one stays intact where it was. Rollback to it still
works: by itself after three failed runs, or with `fw rollback`, until the next update
covers it (on the companion, until its data has returned to its place after the trial run). The companion's
data moves to its new place (from 0x7B000 to 0x8F000) by itself: after an over-the-air update as
usual, after flashing a `.uf2` or `.zip` at the first start.

### New: a repeater for T-Echo

LilyGO T-Echo now has a repeater too: the release files `t-echo-repeater` (`.mcfw` and `.uf2`). It
can do what the Pro Micro repeater does: room server, updates over LoRa and a Bluetooth window for
updating (`fw ble`, the PIN is in the answer and on the screen), a console on USB. Plus what T-Echo has:
the L76K GPS (`gps on|off`, with a fix the clock is set from GPS), I2C sensors (SDA P0.26, SCL P0.27, where
upstream has the BME280; `sensor scan` and `sensor add` work), chip temperature in the telemetry, and the repeater
pages on e-paper: home, contact (QR), neighbors, traffic, radio, power, firmware, advertise.
The button: a press is next, a double press is back, a hold is the page's action (on home, power off).
The counters on e-paper refresh no more often than once every 30 seconds; a page change is immediate.

The repeater's data (key, settings, ACL) lies on the QSPI flash separately from the companion's data: a board
reflashed into a repeater and back finds the earlier key and the companion's contacts, and the companion at its first
start after the repeater takes its radio settings. The first flashing as a repeater is with a `.uf2` file
(the `TECHOBOOT` drive). The repeater has not been checked on the board yet.

### T-Echo: update rollback

An update on T-Echo now runs on trial, as on the other boards: the installer swaps the new
firmware with the earlier one (the earlier one goes to the QSPI flash, where the update lay). If the new one
three times fails to last until the check (2 minutes), the node goes back to the earlier one by itself; `fw rollback` does it
by hand, until the next one arrives in the update area. Firmware that was rolled back from is not installed
again by itself. A power loss during the install is not a problem: the installer continues from the same step.
The install takes longer than before (a swap instead of a move). An update from firmware before 0.9.0-dev.4 is still installed by
its own installer, without rollback; rollback works from the next one on. Not checked on the board yet.

### New: Heltec Mesh Node T114

A new board: Heltec T114 (nRF52840, SX1262), repeater and companion. It is the same code as on Pro
Micro, with the T114 pins: everything Pro Micro can do is here too: room server, I2C sensors,
updates over LoRa and BLE, a companion over BLE and USB with up to 350 contacts. The release files are
`heltec-t114-repeater` and `heltec-t114-companion` (`.mcfw` and `.uf2`), board number 7 in the manifest.

The first firmware goes in as a `.uf2` file: press RST twice and copy
`heltec-t114-<role>.uf2` to the `HT-n5262` drive. After that the node updates over the air, and `tools/uf2/flash_uf2.py`
restarts it into the bootloader by itself. Checked on a board with bootloader 0.9.0: the repeater and the companion
receive and transmit, the companion is visible over BLE, the GPS answers.

- **The screen** (a 240×135 color TFT) has its own pages, white on black, like the OLED on Heltec V3/V4:
  on the companion home, messages, nearby, radio, Bluetooth, GPS, update, advertise,
  power off; on the repeater home, contact (QR), neighbors, traffic, radio, power, firmware,
  advertise. The button: a press is next, a double press is back, a hold is the page's action. The screen
  goes dark after a minute without presses.
- **GPS** (L76K, if soldered in): `gps on|off` on the repeater, a switch on the screen and in the app on the
  companion. With a fix the clock is set from GPS. The GPS power (P0.21) also powers the I2C connector: sensors on
  it work while the GPS is on.
- **The companion's Bluetooth PIN** is new for each pairing, on the screen, as in upstream with a
  screen: the PIN shown is the one the SoftDevice checks. A permanent PIN from the app
  still works. Pairing with an Android phone was checked on the board.

- **In-place update, with rollback.** T114 V2 has no external flash (checked on the board), and the
  internal one, split in half between the firmware and room for the update as on Pro Micro, would be enough for
  340 KB; the screen and the GPS were already up against the limit. So T114 updates differently: the delta arrives as
  usual (the same `.mcfd` files of the releases) and, while it comes in, is laid out into a page-by-page plan (~110 KB per
  release). Before the install the node reverses it into a reverse plan (~100 KB), which says how to make the current
  firmware out of the new one, and checks both. The installer shifts the old firmware 32 KB up and writes
  the new one over it page by page, the first page last, and after a power loss continues
  from the same step. Rollback goes the same way by the reverse plan: by itself after three failed trial runs,
  or on `fw rollback`, until the next update appears in the update area (on the companion, until its
  data has returned to its place after the trial run). The firmware is given 420 KB (an image of up to
  388 KB); now the repeater takes 358 KB, the companion 350 KB. Only a delta from
  one of the last releases comes over the air (both plans must fit in 284 KB); a full image comes as a
  `.uf2` file over USB. Checked on the board: a companion update by delta (15 KB, the new firmware in
  ~26 s), `fw rollback` (~30 s) and a rollback by itself after three failed runs of broken firmware.

### For developers

- T-Echo, rollback: the installer (`installer/src/lib.rs`) is a page swap, as on Pro Micro, but between
  the internal flash and QSPI (the QSPI addresses in its `Flash` start from `QSPI` = 0x1200_0000), a step log in
  the request page, host tests with a power loss at any operation
  (`cargo test --lib --target <host>` in `installer/`, in CI too); 6.2 KB (was 5.2). QSPI layout:
  node data 0..0x10000, companion 0x10000..0x110000, update 0x110000..0x1FC000, repeater
  sensors 0x1FC000..0x1FE000, first page of the firmware 0x1FE000, request 0x1FF000. `src/ota.rs`:
  `FwRecord` (with the length of the earlier image: searching for its tail over QSPI is slow), `check_trial`,
  `previous`, `rollback`, `confirm`; for the companion, `Platform::in_trial`/`other_slot`/`rollback`.
- T-Echo, repeater: `src/repeater.rs` (the `promicro::repeater_app` loop, on SDC and QSPI),
  `src/console.rs`, `src/screen.rs`, `src/bin/repeater.rs`. The BLE window is the same `ble::ble_task` as on the
  companion, turned off until the window (`BLE_ENABLED`); the window's PIN is `repeater::WINDOW_PIN`
  (`Host::set_passkey`). The chip temperature comes from MPSL. A build with `ble-trouble` has no window. Sizes:
  companion 404.5 → 410.5 KB, repeater 431.8 KB (slot 796 KB).
- T114 has its own folder `firmware/models/t114`: pins (`src/board.rs`, the `board_parts!` macro), screen
  and GPS; the repeater and the companion are shared with Pro Micro: `promicro::repeater_app` and
  `promicro::companion_app` (what the board adds goes through `repeater_app::Extras` and its own `Board`).
- `meshcore::release::board::HELTEC_T114 = 7`, name `heltec-t114` (ota-sign, ota-lora).
- `meshcore-ui`: the screen class `Tft240x135` (`layout/tft_240x135.rs`, bold fonts only, to
  fit in the application slot). The contact QR code is drawn by our own encoder `src/qr.rs` instead of
  qrcodegen: byte mode, level L, versions 1–10, mask 0; a test compares it with qrcodegen
  module by module. On all boards with a screen the QR became ~5 KB smaller.
- T114: `src/tft.rs` (ST7789 on SPIM2: SPIM3 corrupts what is sent, errata 198; the screen backlight
  is powered from VEXT P0.21, `board::vext`), `src/gps.rs` (UARTE0 without PPI: the SoftDevice has the PPI),
  `src/screen.rs` (the repeater pages); a random PIN is `ble::Params::pin` 0.
- In-place update: the crate `crates/inplace` (`meshcore-inplace`) has the plan format, `Planner`,
  `reverse` (the reverse plan), `Rebuilt`, `make_page`, `install` with a step log; the tests build a plan
  from a real bsdiff delta, reverse it and install both on a flash model with a power loss
  at any operation. The core (the `inplace` feature)
  builds a plan if the target has `FirmwareTarget::in_place_shift`, and checks the image by a hash
  computed on the fly; `promicro::ota` has the target and the `Updates` of both boards (`IN_PLACE` on T114,
  `IN_PLACE_AFTER_SWAP` on Pro Micro: its way back through the first such firmware is a swap,
  `WayBack::Swap`). There is one installer, `promicro/installer`: the plan in place, and with the `swap` feature (Pro
  Micro, 6.4 KB) also the swap by the old `MCRS-IN2` request (`lib.rs`, its tests); with the `t114` feature,
  the T114 LED (3.9 KB). The flash layout of both boards is the same (memory.x: the application up to 0x8F000).
- Companion data: `Store::with_lending(area, before)`, `storage::Before { base, ring, table }`,
  where it lay before (on Pro Micro at 0x7B000: in the ring up to 0xD1000, or with the advert table up to
  0xD6000); `mount` moves it from there through the spare area (`lend_from`, then `take_back`),
  with tests that include a power loss.
- CI: the Pro Micro images are no larger than 348160 bytes (340 KiB) while the network has nodes that update by swapping.

## 0.9.0-dev.3

### New: a clock on the companion's screen

As in upstream 1.18: `set ui.show_clock 1` puts a clock on the home page of the screen, in the time zone
`tz.offset`, with the number of new messages under it. While the node's time is unknown (after a power loss,
before a phone, GPS or network time), `--:--` stands in place of the clock. The clock is off by default, and
the home page looks as before.

- T-Echo and Wireless Paper: e-paper refreshes the home page once a minute, only while the clock is
  on.
- Heltec V4 and V3: on the OLED the clock is visible while the screen is lit.

### Changed

- `set tz.offset` accepts fractional zones, as upstream 1.18 does: `5.5` (India), `5.75` (Nepal),
  `-3.5` (Newfoundland). `get tz.offset` answers with one decimal place, and for
  quarter-hour zones with two (`> 3.0`, `> 5.75`). Before, the fractional part was dropped.
  The node's clock and everything that goes on air are still in UTC: the zone is needed only by the screen.

### For developers

- `Companion::screen_clock()` gives the screen the time in the `tz.offset` zone; in `meshcore-ui`
  `Body::Home` has a `clock` field, and the `ui-preview` samples have `home-clock*`. `ui-preview` takes
  a substring of the sample name as its second argument.
- Companion settings: `tz_offset` is written as a fraction, there is a new key `ui_show_clock`; old files
  are read as before.

## 0.9.0-dev.2

### New: network time

A node without the internet, GPS or a phone now learns the exact time by itself. There is one source: the server
nw.ommesh.ru. It signs its time with a key that is built into the firmware, and the node checks the signature
itself. Repeaters and gateways on the way only carry the time; they cannot forge it.

Why: after a power loss the node's clock stands at May 15, 2024 or at the last saved
time. While it is behind, neighbors drop its adverts as a replay
(`timestamp <= last_advert_timestamp`), repeaters do not let its clients in, and messages go out with
dates from the past. Until now only an admin fixed this, with the `clock sync` command.

The time arrives in two ways.

- **Beacon.** A repeater with the internet (a gateway) broadcasts the signed time across the whole network 4 times a day.
  A node moves its clock by a beacon only forward: a beacon can be recorded and replayed later, but such a
  beacon is always behind the current time, and the node does not apply it.
- **Request.** A node asks a gateway, adding a random number (a nonce). The gateway gets from the server a time
  signed together with this number, and the node sets its clock to this time plus half the answer's delay.
  The answer is known to be fresh, so only a request moves the clock back. A node asks by itself if
  it has heard no beacon for 15 minutes after boot, if a beacon is more than a minute behind its clock
  (no more often than once in 6 hours), and on the `time sync` command. The request goes by the path the beacon
  or the gateway's advert came by.

A node remembers the gateway that last answered it, and after boot asks it in
1–10 minutes, without waiting for a beacon.

**By default:**

- all nodes listen for beacons (`time.sync listen`) and transmit nothing new; on air they are
  indistinguishable from upstream;
- requests are off, and are turned on with the `set time.sync auto` command;
- a node does not work as a gateway until `set time.serve on` is turned on.

**How to turn on a gateway.** A repeater with Wi-Fi will do: Heltec V4, V3, Wireless Paper, XIAO ESP32-C6.

```
set wifi.ssid <network>   (if Wi-Fi is not set up yet)
set wifi.pwd <password>
set time.serve on
```

A gateway sets bit `0x4000` in feat1 of its advert, sends the first beacon 5 minutes after boot,
and then once every 6 hours. If the network has several gateways, each skips its own beacon when it has recently
heard another's: about 4 beacons a day go out for the whole network. The gateway sets its own clock by
the signed time too; SNTP remains as a fallback.

**Repeater commands:**

| Command | What it does |
|---|---|
| `get time.status` | what the node knows about its clock: correct, approximate or unknown, where the time came from and when, and how accurate it is |
| `set time.sync off\|listen\|auto` | leave the clock alone / listen for beacons (default) / listen and ask |
| `time sync` | ask a gateway now, in any mode |
| `set time.serve on\|off` | be a gateway; needs Wi-Fi |
| `set time.beacon N` | beacons a day from this gateway, 0–24, default 4; 0 means only answers to requests |
| `set time.server <host>` | the time server, default nw.ommesh.ru |
| `get time.key`, `set time.key <hex>\|default` | the time server's key; change it only from the USB console |

**Companion:** the console has the same `get time.status`, `get/set time.sync` and `time sync` (from
meshcore-cli: `cli "time sync"`); the custom var `time_sync` (`off`, `listen`, `auto`, and `now` to
ask now).

**Protection:**

- a beacon moves the clock only forward; a beacon that is more than a minute behind only
  makes the node ask a gateway;
- an answer is accepted only if it has this node's nonce and it came no later than 30 s after;
- if the clock is already correct, the node will not accept a time further off than 30 s plus 0.5 % of the time since the last check
  (about 7 minutes per day): a stolen server key will not take the clock far;
- a beacon's correction for delay is counted for no more than 8 transmissions: the packet's path is not signed, and
  forging it cannot take the clock more than 4 s ahead;
- the server does not sign the time until it has checked its own clock against NTP (answer 503).

**Compatibility with upstream v1.18:** a beacon is a GRP_DATA in the `#time` channel, a request is an ANON_REQ with kind
`0x1E`, an answer is a RESPONSE. Upstream repeaters forward them like any such packets, and cannot
read them. An upstream node is silent on a request, and the node asks another gateway.

**Accuracy** (an estimate for SF7 and 62.5 kHz, not yet measured on hardware): a request through a neighbor gateway gives
an error of up to ±1 s, through 6 hops up to ±5 s. A beacon is behind by the time the repeaters wait before
repeating: up to 1–7 s, depending on the number of hops.

**Airtime:** a beacon costs no more than one flood advert, and 4 beacons a day are 4 extra
flood adverts for the whole network, however many nodes it has.

### New: dev becomes stable by itself after 7 days

Every day CI (`promote.yml`) takes the newest dev release, if it is 7 days old, newer than the last
stable one and not on hold, and releases it as stable: the same images and the same build number, the name without
`-dev.N` (0.9.0-dev.3 → 0.9.0), signed with a stable manifest. Nodes on dev download nothing; nodes on
stable get exactly what ran for a week on the test nodes. A new dev release starts the count
again. To hold a release, put the line `hold` in its notes on GitHub; by hand, run
`gh workflow run promote.yml -f tag=<tag>` (with `-f force=true`, without waiting the 7 days). The releases
page of nw.ommesh.ru shows when a dev release will become stable and which dev release a stable one was made from.

### Changed

- The clock is set to the millisecond; before, to the second.
- `time_sync` is added to the companion's custom vars, before `fw_status`.

### For developers

- `crates/meshcore/src/timesync.rs`: the token, beacon and request formats, the node's logic;
  `crates/meshcore/src/repeater/timeserve.rs`: the gateway; `firmware/common/src/timefetch.rs`: HTTP to
  the server on ESP.
- The token (85 bytes): `ver=1 | unix_ms u64 | nonce 8 | key_id 4 | Ed25519 signature 64`, the signature over
  `"meshcore-time/1" | ver | unix_ms | nonce`; `key_id` is the first 4 bytes of the SHA-256 of the public key
  (`be02833c`).
- Tests: `crates/meshcore/tests/timesync.rs` (a gateway, a repeater and a node in a line: a beacon, a repeated beacon,
  a clock ahead, a forgery, a request through a repeater, a gateway with no link, a remembered gateway, beacon
  suppression), a companion test in `tests/companion.rs` and unit tests in `timesync.rs`.
- Server: meshmap `GET /time/<nonce>` (85 bytes) and `GET /time/key`, the key in `OMMESH_TIME_KEY`.
- CI takes the release notes from this file.
- Promotion to stable: `.github/workflows/promote.yml`, the release choice `tools/release/promote_pick.py`
  (with tests), re-signing `tools/release/promote.sh`; the deltas of a release and of a promotion are made by one
  script, `tools/release/deltas.sh`.
