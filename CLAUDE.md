# CLAUDE.md — ESP32-C5 Local Zigbee Hub (plan)

This file is the **plan and working notes**. `README.md` describes the finished
product as if every phase below were done; when the two disagree, this file is the
truth about what actually exists.

## Goal

One ESP32-C5 board that is, on its own:

1. **Provisioned by the flash script** — it joins the Wi-Fi network the flashing
   machine is connected to, **strictly on 5 GHz**. 2.4 GHz Wi-Fi is disabled in
   firmware; the 2.4 GHz band belongs to Zigbee.
2. **A web UI** served by the board itself.
3. **A Zigbee 3.0 coordinator**, with device enrollment driven from the UI
   (scan / permit-join, live discovery, interview, naming), and the OTA Upgrade server that
   updates the devices' firmware (added 2026-11-18; Home Assistant's app finds the updates,
   the hub keeps no OTA database).
4. **A Tailscale node** on the user's tailnet, so the UI is reachable from anywhere.
5. **A local automation engine** — scripts in an interpreted language (Lua),
   pasted into the UI and run on the board, with no cloud and no Home Assistant.
6. **Optional Home Assistant integration** — an opt-in setting (off by default).
   When it's on, the board speaks the **ESPHome native API**: every Zigbee device
   appears in Home Assistant as a native sub-device of the hub, and the hub adds its own
   entities plus whatever the enabled scripts publish (see Phase 6).
7. **A motion sensor itself** (added 2026-11-08) — Wi-Fi sensing (CSI) of the router's
   signal says moving / not moving, for scripts, the keys alarm and Home Assistant (Phases 5b, 6).

## Priorities (user decision, 2026-11-04)

**Zigbee + local automation must be rock solid. Wi-Fi is allowed to drop.**

Everything below follows from that ordering:

1. **Zigbee and the automation engine never depend on Wi-Fi or Tailscale.** They
   start before Wi-Fi, keep running with no uplink, and nothing in their paths
   blocks on the network.
2. **A Wi-Fi reboot is a last resort, taken only at a safe moment.** The reference
   repo found the C5 can get stuck not finding an AP that is right there, and only
   a reboot was proven to bring it back. So the escalation ends in a reboot, but
   it is gated on the automation/Zigbee side being idle (see the Wi-Fi watchdog in
   Phase 1), and timers that call a named function survive it.
3. **Coex preference favours 802.15.4.** With Wi-Fi on 5 GHz there's no band
   overlap, but the C5 shares RF resources; when they contend, Zigbee wins.
4. **Watchdog and memory budgets are set by the Zigbee/automation side.** The UI
   and Tailscale get what's left; if memory is short, Tailscale buffers shrink
   first.
5. **Automation side effects that touch the network never block a script.**
   HTTP requests are queued to their own task; results come back as callbacks.
   A dead uplink delays them (or, with `retry_for`, holds them until it's back) but
   can't stall a trigger or timer — the local buzzer still sounds at once.
6. **The HA integration doesn't change the priority.** The ESPHome API server is a
   consumer of the device registry like the UI; it must never block Zigbee. Automations
   built in HA depend on Wi-Fi by definition — the user's choice; local scripts run on
   the hub whatever HA does.

## Ground rules

- **Reference repos are inspiration only.** `vendor/zigbee2esphome` and
  `vendor/microlink` are gitignored clones. Read them for ideas and measured
  facts; never build them, never follow their install steps. Code that is
  reused gets copied into `components/` with its license, deliberately.
- **Everything stays in this folder.** The toolchain lives in `.esp/`
  (gitignored), activated by `source ./env.sh`. Nothing in `~/.espressif`,
  `~/.cache/Espressif` or system packages.
- **No system Python.** Python is uv-managed (`.esp/python`, `.esp/venv`).
  Host-side helpers that need Python run with the venv's interpreter or `uv run`.
- **Measure on hardware before claiming.** The reference repo is full of
  conclusions that were wrong until measured. Every "done" below needs a serial
  log or a UI observation behind it.
- **Always the latest stable version of everything** (user rule). ESP-IDF,
  managed components, vendored code (Lua, microlink's deps), host tools. Check
  upstream before adding anything; never inherit a version from a reference
  repo. Old code gets ported forward, not pinned.

## Toolchain (done, 2026-11-04)

| | |
|---|---|
| ESP-IDF | **v6.1.1** (since 2026-11-18; v6.1 before), shallow clone in `.esp/esp-idf` |
| Compiler | `riscv32-esp-elf-gcc` 15.2.0 in `.esp/tools` |
| Python | CPython 3.14.11 via uv, venv `.esp/venv`, deps via `uv pip` + Espressif constraints |
| Activate | `source ./env.sh` (sets `IDF_*`, `UV_*`, `ESPPORT`, runs `export.sh`) |
| Verified | hello_world built, flashed, ran (`.esp/smoke-test`) |
| Updating IDF | `git fetch --depth 1 origin tag vX` + checkout + `git submodule update --init --depth 1 --recursive`, then `idf_tools.py install --targets esp32c5` (tools only) and the venv with `uv pip install -r requirements.core.txt -c espidf.constraints.vX.Y.txt` (fresh constraints from dl.espressif.com). **Never `install.sh`**: it deleted the uv venv to rebuild its own and failed (2026-11-18). `idf_tools.py uninstall --remove-archives` drops tools the version no longer uses |

Serial monitor without a TTY (what Claude uses):

```bash
stty -F /dev/ttyACM0 115200 raw -echo && timeout 15 cat /dev/ttyACM0
```

`idf.py monitor` needs an interactive terminal — the user can run it with `! idf.py monitor`.

## Hardware (read from the chip)

| | |
|---|---|
| SoC | ESP32-C5HR8, rev v1.0, single-core RISC-V 240 MHz |
| Flash | 16 MB external |
| PSRAM | 8 MB embedded |
| Radios | Wi-Fi 6 2.4+5 GHz, BLE 5, IEEE 802.15.4 |
| USB-UART | CH343 (`1a86:55d3`), `/dev/serial/by-id/usb-1a86_USB_Single_Serial_*-if00` (env.sh finds it) |
| Console | UART0 on GPIO 11/12, 115200 |
| Board | Waveshare ESP32-C5-WIFI6-KIT-NXRX, [schematic](https://files.waveshare.com/wiki/ESP32-C5-WIFI6-KIT-NXRX/ESP32-C5-WIFI6-KIT-NXRX-Schematic.pdf); bare plated holes, no header pins |
| eFuses (read 2026-11-08) | factory: `UART_PRINT_CONTROL` 0, `JTAG_SEL_ENABLE` 0, `DIS_PAD_JTAG` 0, `DIS_USB_JTAG` 0. `espefuse` leaves the chip in download mode: reset it afterwards (RTS pulse) or the hub stays down |

The user is in group `uucp` (serial access).

### GPIO map of this board (2026-11-08; schematic + ESP32-C5 datasheet v1.5 §2, §3)

"At reset" = what the chip reads from the pin at reset, with the eFuses above. The
datasheet's strapping list is GPIO2, 3, 7, 25, 26, 27, 28 (IDF's docs list only 2, 7,
25, 27, 28). Its restriction list says "GPIO27: the VDD_SPI pin" — a typo: its pin table
has VDD_SPI = pin 29 = GPIO19.

| GPIO | On the board | Chip function | At reset | Scripts |
|---|---|---|---|---|
| 0 | header P1-5; 32 kHz crystal Y1, R12, R17 **NC (not fitted)** | XTAL_32K_P | — | yes (buzzer 3 −) |
| 1 | header P1-6; crystal not fitted | XTAL_32K_N, ADC1_CH0 | — | yes |
| 2 | header P1-3 | MTMS (JTAG TMS), ADC1_CH1 | strapping (floating), but no boot setting in §3 uses it | yes (buzzer 3 +) |
| 3 | header P1-4 | MTDI (JTAG TDI), ADC | SDIO-slave sampling/driving edge (with 25): never used | yes |
| 4 | header P2-8 | MTCK (JTAG TCK), ADC; pull-up after reset | — | yes |
| 5 | header P2-9 | MTDO (JTAG TDO), ADC1_CH4 | — | yes (buzzer 1 +) |
| 6 | header P1-7 **and BAT_ADC**: R39 0 Ω from the 200 k/100 k battery divider + C14 100 nF | ADC | — | yes (buzzer 2 +); with a battery fitted, driving it loses the reading |
| 7 | header P1-8, no pull resistor | — | JTAG source: ignored (`JTAG_SEL_ENABLE` 0) | yes |
| 8, 9, 10 | header P1-9/10/11 | — | — | yes (8 = buzzer 2 −) |
| 11 | header P2-2 "TX", R37 0 Ω → CH343 RXD | U0TXD | carries the boot log | **no** |
| 12 | header P2-3 "RX", R33 0 Ω ← CH343 TXD (driven) | U0RXD, pull-up | — | **no** |
| 13, 14 | header P2-14/13, R21/R23 22 Ω → "USB" USB-C (D−/D+) | USB Serial/JTAG; 14 has the USB pull-up at reset | — | **no** |
| 15 | header P2-6 "NC/GPIO15" | **SPICS1, PSRAM chip select** | — | **no** (CPU_LOCKUP, 2026-11-08) |
| 16–18, 20–22 | inside the module | SPI0/1 flash + PSRAM bus | — | **no** |
| 19 | inside the module | VDD_SPI (flash supply) | — | **no** |
| 23, 24 | header P2-5/4 | — | — | yes |
| 25 | header P1-13 | — | SDIO-slave edge (with 3): never used | yes |
| 26 | header P1-12 | — | boot mode only with 27 = 0 and 28 = 0 (BOOT held) | yes |
| 27 | header P2-7, R8 10 k pull-up, R3 0 Ω → **WS2812B RGB LED** (LED2) DI | — | ROM UART printing (ignored, eFuse 0); with BOOT held 1 = download mode 0 (pull-up holds it) | **ground only** (buzzer 1 −) |
| 28 | header P2-11, R9 10 k pull-up, **BOOT** button Key2, auto-download transistor T1 (DTR/RTS) | — | **SPI boot (1) or download (0)** | **no** |

Allowed for scripts: **0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 23, 24, 25, 26; 27 as ground
only** (user decision 2026-11-08). GPIO 0/1 only because this board leaves the crystal
out. Auto-download (schematic table): DTR/RTS equal → EN 1, BOOT 1 (no reset); RTS
alone → EN 0 (reset); DTR alone → BOOT 0.

## The flashing machine's network (observed 2026-11-04)

The home network: WPA2/WPA3 mixed, **5 GHz channel 52 (5260 MHz) — a DFS channel.**
The reference repo measured the C5 on DFS channel 64: API logins took 10–28 s and
often timed out; on channel 48 they took 0.8–2.6 s. Espressif documents that the
C5 cannot detect radar or vacate DFS channels. Tested on DFS as is (user decision): the 42 h
soak passed (Phase 1), so nothing forces a move; the router has been on ch 36 since the
Phase 3 tests. The flash script warns on DFS channels but doesn't refuse.

Visible 2.4 GHz neighbours: Wi-Fi channels 6, 8, 9, 11 → Zigbee channels 15 and
25 are the clean ones.

## Tailnet

The user's personal tailnet (not a work account). The board will be
`zigbee-hub.<tailnet>.ts.net`; the dev machine is on the same tailnet, so
`tailscale ping zigbee-hub` works from it for verification. Concrete names
(network, tailnet, machines, device identifiers) are in `CLAUDE.local.md`
(gitignored, not published).

## Architecture

```
            ┌──────────────────── Web UI (static, gzipped in flash) ───────────────┐
            │  Devices (+ enrollment) · Automations · Status · Settings            │
            └──────────────────────────────┬───────────────────────────────────────┘
                              REST + WebSocket (esp_http_server, port 80)
            ┌──────────────────────────────┴───────────────────────────────────────┐
            │         public calls + callbacks that only copy (no event bus)       │
            ├──────────────┬────────────────┬─────────────────┬────────────────────┤
            │  Zigbee      │  Device        │  Automation     │  Tailscale         │
            │  coordinator │  registry      │  engine (Lua)   │  (microlink port)  │
            │  zb_*        │  + persistence │  ── and ──      │  WireGuard netif   │
            │              │  (LittleFS)    │  ESPHome API    │  in lwIP           │
            │              │                │  (HA, :6053)    │                    │
            ├──────────────┴────────────────┴─────────────────┴────────────────────┤
            │  Wi-Fi (STA, 5 GHz only) · motion (CSI) · coex · provisioning (NVS)  │
            └──────────────────────────────────────────────────────────────────────┘
```

The HTTP server binds to all interfaces. microlink adds its WireGuard interface to
lwIP's netif list, so the same server answers on the LAN IP and on the `100.x`
tailnet IP without extra code (verified in Phase 4).

### Source layout (as built, 2026-11-15)

```
CMakeLists.txt  sdkconfig.defaults  partitions.csv  flash.sh  env.sh
.luarc.json      Lua language server settings for editors (points at tools/lua)
main/            app_main, boot order, Wi-Fi watchdog's reboot gate
components/
  prov/          read provisioning NVS partition
  wifi5g/        STA manager, 5 GHz only, watchdog
  hubsys/        planned reboots, OTA bookkeeping, core-dump summary
  hublog/        on-board diagnostic log (LittleFS)
  zb/            coordinator, enrollment, interview, ZCL helpers, and the device
                 registry with persistence (zb_dev.c; no separate devices/ component);
                 device firmware updates, the OTA Upgrade server (zb_ota.c); reads, writes and
                 manufacturer commands on any cluster (zb_raw.c)
  web/           http server, REST (web_api.c, web_auto.c, web_motion.c, web_ha.c), WebSocket,
                 auth, access mode
  web/ui/        index.html, app.js, style.css, favicon.svg (no build step, gzipped by
                 CMake), and cm.js (CodeMirror editor, prebuilt by tools/codemirror, committed)
  automation/    Lua engine (auto_engine.c), store, GPIO, HTTP, ha.* entities (auto_ha.c)
  lua/           Lua 5.5.1 source (MIT), vendored unmodified
  tailscale/     microlink (MIT) ported to IDF v6, wrapped
  hubcrypto/     X25519 (STROBE, MIT) + ChaCha20-Poly1305 via PSA, shared by tailscale and
                 esphome_api
  motion/        Wi-Fi motion sensing (CSI): moving / not moving, two-button calibration
  esphome_api/   ESPHome native API server (Noise), HA integration: ha_server.c (task,
                 sockets, messages, settings), ha_model.c (entities + states), ha_noise.c,
                 ha_pb.c (protobuf subset)
examples/        example Lua scripts offered in the editor (*.lua; put into app.js at
                 build time by components/web/gen_app_js.py; template.lua = new-script text)
ha_app/          local Home Assistant app: nginx Ingress proxy to the hub's UI (run.sh), and
                 the OTA index checker that leaves firmware offers on the hub (check_ota.sh)
tools/
  mkprov.py      provisioning image for flash.sh
  gpio_probe/    Phase 1b buzzer/GPIO probe firmware
  codemirror/    editor bundle: pinned package.json + lockfile, entry.js, build.sh, LICENSE
  lua/hub.lua    the hub's Lua API as LuaLS definitions (completion, no "undefined global")
```

### Partition table (16 MB)

Eight partitions, contiguous. Small ones packed first, ending on the 64 KB boundary
the app slots need; app slots and LittleFS take everything else (2026-11-06).

| Name | Type | Offset | Size | Purpose |
|---|---|---|---|---|
| nvs | nvs | 0x9000 | 0x4000 | app settings, Wi-Fi driver state, radio calibration (~3 KB used, measured) |
| otadata | ota | 0xD000 | 0x2000 | |
| prov | nvs | 0xF000 | 0x3000 | **written by flash.sh**: SSID, PSK, admin password, hostname, `lanreset` nonce, optional HA setting + API key (< 1 KB). The Tailscale auth key is entered in the UI (app NVS) |
| zb_storage | nvs | 0x12000 | 0x1E000 | Zigbee stack NVRAM (network key, PAN, children). esp-zigbee-lib 2.x needs NVS, not FAT. Generous on purpose: resizing it later means re-pairing every device |
| coredump | coredump | 0x30000 | 0x10000 | ELF core dump on panic; summary logged on next boot, `/api/coredump` |
| ota_0 | app | 0x40000 | 0x400000 | |
| ota_1 | app | 0x440000 | 0x400000 | |
| storage | littlefs | 0x840000 | 0x7C0000 | device registry, scripts and their state, GPIO config, HA entity definitions, logs |

Credentials live in their own partition so re-provisioning never touches the
Zigbee network (re-pairing every device would be the cost) or app settings.

## Still to do

Every open item, once, in one place (2026-11-15). The phases below keep what is done and its
evidence; where something is still open there, it points here.

### To build
- [ ] Zigbee network backup and restore, downloaded from the UI, so a replacement board takes
      over without re-pairing; the Wi-Fi watchdog's reboot gate must defer while a backup runs
      (Phase 1 lists it) (Phase 7)
- [ ] Factory reset: UI + long-press BOOT (Phase 7)
- [ ] lights (Level / Color Control: brightness, colour), when the first one is paired. On/Off is
      built (`zb.set`, `zb.toggle`, HA switch, UI button; 2026-11-17, Phase 3)
- [ ] pairing reliability: a router's Device_annce is a broadcast and is lost when it lands in
      Wi-Fi's coex slot (measured 2026-11-17, Phase 3). Registration no longer depends on it;
      giving 802.15.4 priority while pairing is open would make joins themselves more reliable
      (user's call: Wi-Fi slower during those minutes)
- [x] **No new WireGuard session after a peer restart** (2026-12-14: HA's VM rebooted, the
      hub's dials to HA timed out for 44 h): with no valid keypair the hub dropped the data and
      asked for no handshake. Fixed 2026-12-16 (8fd8c05), as wireguard-go: data starts a
      handshake and waits in a PSRAM queue. Verified: HA's Tailscale off 6 min, its entry
      disabled (only the hub can start), first dial after → `wg: no session … data asks for a
      handshake`, refused by HA 0.4 s later: packets through
- [ ] Optional: signed updates (design in Phase 2)
- [ ] Where the key is, from Home Assistant (Phase 5c): the hub reading HA states, the keys-alarm
      rule; waits for a Pixel Tag sold in the EU
- [ ] Zigbee device firmware updates (built 2026-11-18, Phase 3; the S60ZBTPF updated to 2.1.3
      from HA): still unseen: the jitter-only notify of a real offer, Cancel during a transfer, a
      wrong sha512, a battery device's update. Open decision: how HA shows versions (now the
      decimal OTA file version, 4098 / 8451; proposed: hex `0x00001002`)

### Tests: router off for about an hour (one session)
- [ ] triggers, timers, cron and buzzers keep working; `net.on("down")` fires; a `retry_for`
      request made while offline goes out once the router is back (Phase 5)
- [ ] the keys alarm: every opening without a tap sounds (no motion signal). Since 2026-11-18
      the Echo reminder goes through Home Assistant ("Allarme" on for 30 s), so with the router
      off it is dropped, not sent late (accepted by the user) (Phase 5b)
- [ ] the Wi-Fi watchdog firing: driver restart after 5 min, reboot after 20 min (Phase 1)
- [ ] the reboot gate deferring that reboot (pairing open, a script running, a timer or cron
      job due within 2 min, a buzzer playing) (Phases 1 and 5)

### Tests: hardware in hand
- [ ] `flash.sh --prov-only --ha` with the board on USB. `.esp/secrets/ha_key` holds the
      hub's current key, so HA keeps working; the log should say "turned on by flash.sh --ha"
      (Phase 6)
- [ ] `gpio.on` with an input
- [ ] the hub still boots normally with something attached to GPIO 7 and 25
- [ ] the boot-loop guard's real case: wiggle a buzzer during an alarm until the chip resets →
      one reset, the script disabled, no loop. Also shows whether RTC memory survives a real
      `RTC_PWR_GLITCH` (every boot logs "RTC memory kept/not kept"); if it doesn't, the buzzer
      marker moves to NVS, written by the automation task when a pattern starts (the plan's
      fallback) (Phase 5)

### Tests: Tailscale security update (2026-11-18, Phase 4)
- [ ] a refused connection under the enforced packet filter: every peer that talks to the hub is
      allowed by the policy's one rule, so a drop was never shown live (needs a tailnet device
      the policy doesn't allow)
- [ ] the WireGuard replay fix's positive control: a fresh (not yet delivered) packet from
      another port must move the endpoint; capturing one needs NFQUEUE/tcpdump, not on the dev
      machine
- [ ] the hub's own handshake initiation right after a reboot accepted by a peer (monotonic
      timestamps); and a long-poll delta (a peer going on- or offline) shown in `/api/ts` after
      the reassembly rewrite, compared with `tailscale status`

### Tests: waiting or long runs
- [ ] availability: a battery sensor marked offline after 25 h of silence (Phase 3)
- [ ] internal heap low-water mark under full load: Zigbee + Tailscale + a UI client + 3
      scripts, and the same with HA connected (20.9 KB lowest with HA at boot after the Tailscale
      security update, 2026-11-18) (Phase 7)

### Built, never seen with a real device of that kind (none here)
- [ ] temperature, humidity and occupancy sensors (UI, `zb.*`, HA entities)
- [ ] motion, water leak, smoke, CO and vibration sensors: only contact sensors were verified;
      the others depend on the IAS zone type, never seen for those kinds
- [ ] the network map with a device more than one hop away (behind a repeater): shown unlinked,
  the coordinator's table doesn't say which router it is behind
- [ ] mains devices: the first plug is paired (2026-11-17, Phase 3); its availability pings
  (after 10 min of silence) and a device paired through it (more than one hop) never seen

### Small leftovers
- [ ] `examples/morning-check.lua` never run
- [ ] the safe-mode banner in the UI never looked at (the mechanism is tested)
- [ ] `door-alarm.lua`: two doors open at once, an alarm running past 10 s
- [ ] the forged-packet test with the tailnet input hook removed (the control experiment) (Phase 4)
- [ ] `gpio.beep`'s cap of 2 s per pulse stays until a longer continuous tone is measured on the
      buzzers (only up to 1 s was) (Phase 1b)

### Open decisions (the user's)
- [ ] keys alarm F2 (B leaves while A has the key → alarm) was accepted "only if it stops when
      the door closes **and** the hub guarantees A has the key and it isn't in the house". The
      first part holds; the second only with Phase 5c, and only when HA confirms the key is away
- [ ] keys alarm F4 (B opens the door while A is away with the key → alarm, and B can't stop it
      with a tap): never accepted (user, 2026-11-22). Phase 5c silences it when HA confirms the
      key is away; with the key in the house it stays an alarm (Phase 5b)

### Cannot be tested yet
- Home Assistant auto discovery on the LAN: no Home Assistant on the hub's LAN, and the hub is
  in tailnet-only mode (mDNS off)

## Phases

Status markers: `[ ]` todo · `[~]` in progress · `[x]` done and verified on hardware. Open items
are tracked only under "Still to do" above.

### Phase 0 — Skeleton (done 2026-11-04)
- [x] Project `CMakeLists.txt`, `sdkconfig.defaults` (16 MB flash, PSRAM quad
      80 MHz + malloc, custom partitions, 240 MHz, app rollback in bootloader).
      WPA3 setting moves to Phase 1 together with Wi-Fi
- [x] `partitions.csv` — boot log listed the partitions at the planned offsets.
      (Re-laid out in Phase 3 to the 8-partition table above; boot log confirms it)
- [x] Boot log: `flash: 16 MB`, `esp_psram: Found 8MB PSRAM device`,
      `Adding pool of 8192K of PSRAM memory to heap allocator`
- [x] Baseline (skeleton only): app image 218 KB (5 % of a 4 MB slot);
      HP SRAM static 68 KB of 321 KB; heap at boot **313 KB internal free**
      (largest block 252 KB), **8189 KB PSRAM free**

Notes from the first boot:
- The PSRAM self-test cost ~1 s of boot (`psram timing tuning` at 191 ms →
  `memory test OK` at 1238 ms). **Disabled** (`CONFIG_SPIRAM_MEMTEST=n`, user
  request) after it passed on every boot; app now starts at 0.49 s.
- Rev v1.0 silicon: PSRAM is not encrypted even with flash encryption (not used here); mbedTLS
  allocations went to PSRAM in Phase 4 (RAM lever 3)

### Phase 1 — Provisioning + 5 GHz Wi-Fi (done 2026-11-04; 42 h soak passed 2026-11-06)
- [x] `flash.sh` (+ `tools/mkprov.py`):
  - finds the active Wi-Fi connection with `nmcli`; reads SSID + PSK (sudo
    fallback only if NetworkManager withholds the secret — here it didn't)
  - rejects open / enterprise networks (WPA2/WPA3-Personal only)
  - **refuses** if the SSID is only visible on 2.4 GHz; **warns** on DFS (52–144)
  - `--backup-ssid/--backup-psk` (or `--no-backup`), `--hostname`; remembered in
    `.esp/secrets/prov.env` (0600) for the next run. `--lan-access` (one-shot, not
    remembered) turns tailnet-only access off (Phase 4)
  - admin password generated once (`.esp/secrets/admin_password`); only a
    PBKDF2-SHA256 hash (10k iters, random salt) goes to the board
  - country code from `iw reg get` (here `IT`) → `esp_wifi_set_country_code`
  - builds, creates `prov.bin` (secrets passed via env, never argv; temp CSV 0600,
    deleted), flashes app + prov in one esptool call, waits for `HUB_READY`
  - `--prov-only` re-writes credentials without rebuilding
  - [x] `--ota [--host H]` updates over the network instead of USB (board side in
    Phase 2; see "Remote firmware updates")
- [x] `wifi5g`: band set to `WIFI_BAND_MODE_5G_ONLY` **after** `esp_wifi_start()`
      (the API returns `ESP_ERR_WIFI_NOT_STARTED` before) and **before** the first
      connect — nothing connects on `STA_START`. Re-applied on every driver
      restart. **No fallback to 2.4 GHz, ever.** Association on channel < 36 is
      refused defensively
- [x] `threshold.authmode = WIFI_AUTH_WPA2_PSK` (a floor); the home network negotiates
      **WPA3-SAE with PMF** (`auth 6`, `pmf:1`)
- [x] PMF capable, not required; power save off (mains powered)
- [x] **Primary + backup network** (user request): if the current network is
      unreachable for 2 min, the other is tried, alternating. Covers "move to a new
      router remotely": switch to a phone hotspot (must be 5 GHz), fix the primary,
      hotspot off → back to primary by itself. UI editing + "switch now with
      60 s rollback" in Phase 2; UI-edited networks (app NVS) override `prov`
- [x] **Fast reconnect** (measured, see below): `WIFI_FAST_SCAN` from the last
      channel (stored per network in NVS, written only on change), and after an
      auth timeout the retry is pinned to that BSSID immediately
- [x] Wi-Fi watchdog: one task, 1 s tick, downtime measured from the first
      disconnect (never re-armed by retries). Escalation:
  1. reconnect with backoff 1 → 30 s
  2. driver restart every 5 min of downtime
  3. after 3 driver restarts: **reboot at 20 / 30 / 60 min** of downtime (consecutive
     watchdog reboots in one outage, counted in RTC memory), **only when the
     reboot gate says it's safe** (`wifi5g_set_reboot_gate`, wired up by later phases):
     - no `timer`/`cron` due within the next 2 min, no script mid-run
     - no permit-join, interview, OTA, or backup in progress
     - registry, script `state`, and pending timer deadlines flushed
       (timers saved to RTC memory and restored after the soft reset)
     - if not safe, re-checked every second until it is
  4. so a router that's off overnight costs a handful of reboots, never a loop
  - [x] watchdog reboot logged on the next boot; [x] shown in the UI (Status → Wi-Fi recovery)
  - gate (`reboot_gate` in `main.c`, 2026-11-06) defers while the pairing window is open, a
    device is being interviewed, a firmware upload is being written, a device firmware update is
    fetched or sent (`zb_ota_busy`), or `automation_reboot_blocker` says no (a script running, a
    timer or cron job due within 2 min, a buzzer pattern playing); it flushes the registry,
    script `state` and named timers first (timers with a global function name survive in RTC
    memory; anonymous ones are lost). Seeing it fire and defer: Still to do (router-off session)
  - the cost being guarded: a reboot takes a few seconds until Zigbee is back
    (network restored from `zb_storage`, no re-pairing), and reports sent in that
    window are lost. Hence the gating
- [x] Log channel + RSSI + band on connect; `HUB_READY ip=… net=… ch=… rssi=… boot_ms=…`
      line for tools
- [x] mDNS `zigbee-hub.local` (espressif/mdns 1.15.0; 1.15.1 since 2026-11-15, 1.16.0 since 2026-12-16) — resolves from the dev machine
- [x] Verified on the home network **as-is, DFS**: see measurements. 22 min serial soak: 0 disconnects.
      **`hublog` soak 2026-11-04 21:18 → 2026-11-06 15:43 UTC (42.4 h, 508 samples, no gaps):
      0 disconnects, 0 NO_AP_FOUND, 0 failovers, 0 driver restarts, 0 watchdog reboots,
      1 connect.** Router stayed on ch 112 (DFS) throughout. Heap flat at 132 KB free /
      97 KB min (the min is from boot), PSRAM flat — no leak. No WARN/ERROR after boot.
      DFS stays; no need to move the router
- [x] **Bug: RSSI was stale** — read once at connect and never refreshed, so the UI,
      status API and `sample` lines showed the association-time value (−20 dBm for
      42 h). Fixed 2026-11-06: the 1 s tick refreshes RSSI (`esp_wifi_sta_get_rssi`,
      last beacon) and the channel (follows an AP channel switch). Verified: −22/−23
      alternating in the status API

#### Phase 1 measurements (2026-11-04, home network, WPA3-SAE, RSSI −30…−43 dBm)

**DFS works so far.** During the session the router moved itself from channel 52
to **112** (also DFS — radar or auto-channel); the board followed without help.

Reboot → IP (abrupt RTS reset, 4–6 boots each, identical every time). First four
rows are app time (`boot_ms`, excludes the bootloader + PSRAM init); the last two
are host wall-clock from releasing reset to the `HUB_READY` line:

| Change | Time | Where the time went |
|---|---|---|
| all-channel scan | 23.3 s app | AP heard at 2.9 s, scan continued to 9.9 s; auth timeout 4 s; retry scan another 7 s |
| + fast scan & channel hint | 15.1 s app | auth from 2.6 s; after the timeout the driver **blacklists the AP**, retry walks every channel (DFS passively, 360 ms each) |
| + BSSID-pinned retry | 8.3 s app | `set_config` with a BSSID clears the blacklist; retry connects in 0.7 s |
| + no backoff on that retry | 6.9 s app | 4 s stale-SAE timeout, ~1 s DHCP ARP check |
| + PSRAM memtest off, DHCP lease restore, no DHCP ARP check | 5.9 s app | memtest −1 s (only visible in wall-clock), ARP check −1 s |
| + **early auth abort** (2 s after connect) + pinned retry | **4.07 s wall** | associated 4.09 s, IP 16 ms later |

The stale association: after an abrupt reset (crash, RTS, short power blip) the
router still holds our old WPA3/PMF association and ignores the first auth; the
driver would wait its full 4 s. The router accepts a retry ~1.8 s after the first
auth started. A manual abort *also* blacklists the AP, so the retry must be
pinned to the BSSID. Healthy connects take 1.34 s from connect() — the 2 s abort
leaves margin. First boot after a long idle (no stale association): associated
2.05 s after boot.

What's left of 4.07 s: ~0.5 s bootloader + early init, ~0.2 s to `wifi5g_start`,
~0.6 s radio start (PHY init), 1.8 s waiting for the router, ~0.5 s auth + assoc.

Ping from the dev machine: 80/80 over 7 min, avg 9.6 ms, max 96 ms. 0 disconnects.

#### Compared with the reference repo (same chip; numbers from its README/CLAUDE.md)

With Zigbee + coex running, as the reference measured (Phase 3, 2026-11-06; ch 112 DFS, then ch 36):

| | reference (zigbee2esphome) | ours |
|---|---|---|
| boot → Wi-Fi | 25–27 s | **1.67 s** (5.9 s after an abrupt reset with a stale association); was 17.7 s until the coex-boost bug was fixed |
| scanning | all-channel (their own test: longer passive dwell made it *worse*, 51 s vs 27 s) | fast scan + per-network channel hint + BSSID-pinned retries |
| DFS | ch 64: API login 10–28 s, frequent timeouts | ch 112 (Phase 1, no Zigbee): `GET /api/status` p50 19 ms, max 27 ms; login 0.92 s (all PBKDF2) |
| AP loss (reason 201) | periodic, at −50 dBm, recovered by watchdog | none in 42.4 h (Phase 1) nor in the 43.4 h full-stack soak (Phase 7) |
| 2.4 GHz | falls back to AUTO band after failures | never |
| Zigbee up | after Wi-Fi in their boot order | network restored in 13 ms, **before** Wi-Fi starts (formed in 576 ms on first boot) |
| reports lost under Wi-Fi load | not measured | 0 of 32 (14 idle + 18 loaded) |
| ping while associated | not reported | 19 ms avg, no power save (vs 7–10 ms without Zigbee) |

### Phase 1b — Buzzer & GPIO hardware validation (user request; done 2026-11-07)
The user's buzzers: **RUNCCI-YUN "DC 3V active piezo, continuous sound"** (Amazon B0FMXS7H4N,
no datasheet): 12 mm sealed, legs natively 2 header holes apart (5.08 mm). No other parts
(no transistors, resistors, wires, multimeter), so the board measured itself. Results feed
Phase 5's `gpio.*` API. Pins and why: "GPIO map of this board" (Hardware). Final placement:
**buzzer 1 = + IO5 / − IO27, buzzer 2 = + IO6 / − IO8, buzzer 3 = + IO2 / − IO0** (the − pins
driven low as grounds). A buzzer pin must stay low through reset and boot (no chirp, no
stuck-high pin in a crash): checked by ear across software and USB hardware resets.

- [x] **Probe firmware** `tools/gpio_probe/`, flashed app-only into `ota_1` (`prov`,
      `zb_storage` untouched). UART0 commands `r`/`m`/`b`/`p`; `w` = Wi-Fi STA from `prov`
      pinging the gateway every 50 ms; `l R G B` = RGB LED frame; IO27 only as a ground. It
      drives a pin and reads the same pad with the ADC
- [x] **Measured 2026-11-07**:
  - method works: IO5 driven high with nothing attached reads 3355–3365 mV at drive
    strengths 0–3, 0 mV driven low
  - **active, electromagnetic** (continuous tone on DC; the loaded pad swings ~0.4–3.35 V =
    coil switched at audio rate). Average loaded voltage at drive 0/1/2/3: 2.03/2.37/2.70/
    2.95 V (sticker on), 3.00 V at drive 3 with the sticker off (lowest sample 2.42 V): ~20 mA
    average, ~50 mA short peaks (±30 %, against the ESP figure of 40 mA at VOH 2.64 V).
    Loudness rises with drive strength
  - **a loose buzzer resets the chip**: `rst:0x19 RTC_PWR_GLITCH` (`esp_reset_reason()` 14),
    4 times in ~20 drives at drive 2–3 (never at 0), once more with buzzer 2 badly seated. The
    C5 bootloader always arms the power-glitch reset on **VDDPST**, the I/O pad supply
    (`bootloader_esp32c5.c:96`); the coil's pulses and turn-off spikes (no flyback diode) dip
    it. The enable bits (`LP_ANA_POWER_GLITCH_CNTL_REG.PWR_GLITCH_RESET_ENA`) are R/W from the
    app; an anti-fault-injection feature, not changed. Reseated firmly: **50/50 alarm rounds,
    0 resets** (serial capture): making and breaking contact is what throws the spikes
  - the alarm the user picked ("perfect"), drive 3, 5 rounds of 2 s: ping-pong A/B 40 ms
    each × 10 → both 30/30 ms × 10 → both on 0.5 s (the two pitches beat) → 0.1 s off
- [x] **Follow-up 2026-11-08: the hub reset-looped, the pins changed**
  - `t_buzz` (the alarm at script start): `RTC_PWR_GLITCH` ~1.7 s into every boot → reboot
    loop, Zigbee down, until the buzzers were pulled out. The board has **bare plated holes**:
    a ~0.5 mm leg in a ~1 mm hole touches only where it leans. A breadboard with unsoldered
    header pins was worse (contact only while pressed)
  - not the radios: probe with Wi-Fi associated and pinging every 50 ms (2163/2163), 50/50
    rounds, 0 resets; Zigbee and Wi-Fi load on the hub: Phase 5 buzzer endurance
  - user rule: legs straight into two holes **2 apart**, **on the antenna side of the IO9/NC
    row**; the case holds them. Buzzer 3's pair (2–0) is the closest free one to buzzer 2
  - **IO15 must never be used**: its pad is **SPICS1, the in-package PSRAM chip select**
    (board label "NC/IO15"). Driven low as a ground: `rst:0x1a (CPU_LOCKUP)`, then `invalid
    header` / `SPI flash busy`. No damage
  - **IO27 as a ground** (strapping pin + RGB LED data): its reset level only selects ROM UART
    printing, ignored with this chip's eFuse 0. Buzzer on IO5/IO27: 10 resets booted normally,
    no chirp; download mode entered 6/6 (esptool)
  - new pins: probe 50/50 rounds, 0 resets; hub `t_buzz` full alarm, 0 resets, both heard
  - **tooling**: the CH343 auto-reset resets the chip whenever DTR and RTS differ, even
    briefly (setting them one after the other in pyserial reset the hub twice). Leave both at
    their defaults (equal) to read the port without a reset
- [x] **Decision rule**: loaded voltage ≥ 3.0 V → direct drive; 2.5–3.0 V → direct drive at max
      strength, beeps only; < 2.5 V → transistor (BC547/2N2222 + 1 kΩ). Applied: 3.00 V at drive
      3 → direct drive at drive 3, buzzers firmly fixed
- [x] Phase 5 defaults (`auto_gpio.c`): allowed pins 0–10, 23–26, **27 as a ground only**;
      drive strength 3; a second GPIO driven low as a buzzer's ground. Continuous on-times
      tested up to 1 s and the 10 s pattern, nothing longer → `gpio.beep` caps a pulse at 2 s

### Phase 2 — Web UI foundation (done 2026-11-04, verified from the dev machine)
Components: `web` (server, auth, API, UI in `web/ui/`), `hubsys` (planned reboot,
OTA bookkeeping), `wifi5g` (runtime network API).

- [x] `esp_http_server`, UI gzipped at build time (`gzip -9 -n` in CMake →
      `target_add_binary_data`), served with `Content-Encoding: gzip`, ETag = build
      id → 304 on revalidate. CSP on the page (scripts self only). **UI = 7.0 KB gzipped**
- [x] Login: PBKDF2-SHA256 (PSA `PSA_ALG_PBKDF2_HMAC`, 10k iters) → **0.96 s per
      login** on the C5. 3 free attempts, then 2…60 s lockouts. Session = 256-bit
      random token in an HttpOnly SameSite=Strict cookie; only its SHA-256 is stored,
      in NVS (8 slots, LRU), so reboots/OTA don't log anyone out
- [x] Anti-CSRF: every POST needs an `X-Hub` header (cross-site pages can't send
      custom headers without a CORS preflight, which we never answer). Verified:
      no header → 403, no cookie → 401
- [x] WebSocket `/ws`: status pushed every 2 s, sends queued with
      `httpd_queue_work` so only the httpd task touches sockets. **Auth runs in
      `ws_pre_handshake_cb`** (see findings). Verified: no cookie → refused at the
      handshake; with cookie → pushes at 2.0 / 4.0 / 6.0 s
- [x] System page: Wi-Fi (network, channel + DFS badge, RSSI, IP, MAC, time to IP),
      recovery counters, memory bars, uptime, reset + planned-reboot reason, firmware
- [x] **Wi-Fi page**: primary + backup editable; empty password = keep the stored
      one (passwords never leave the board). Switch / save / "reset to flash.sh
      networks" all on a 60 s trial; only success writes NVS. Verified: wrong
      password → offline 60 s → reverted + reconnected; correct one → OK in < 2 s,
      saved; reset → back to `prov`
- [x] Vanilla JS, no framework, no build step
- [x] 2026-11-08: header **light/dark toggle** (follows the system until used; `localStorage`,
      `data-theme` on `<html>`), `/favicon.svg`, links themed for contrast in both modes, the
      Tailscale status line rewritten only when it changes (a re-created link flashed). Verified
      by the user

#### Remote firmware updates (OTA)
- [x] `POST /api/ota`: streams into the inactive slot in 4 KB chunks (PSRAM
      buffer); checks image magic, chip id (C5) and project name *before*
      writing; `esp_ota_end` validates the whole image
- [x] UI: Firmware page with upload progress; after the reboot it polls and
      reports "running the new firmware" / "rolled back"
- [x] Bookkeeping in NVS (`ota`: pending build id, from id) → on the next boot
      `updated` or `rolled_back`, shown in the UI and the status API
- [x] **Confirmation rule**: Phase 3 version — confirmed once Zigbee is up and the web
      server runs, held 5 s (Wi-Fi not required); not healthy within 120 s →
      `esp_restart()` → bootloader rolls back. Verified 2026-11-06 over the air:
      confirmed in 26.6 s and 35.2 s total
- [x] Planned reboots disconnect Wi-Fi cleanly first (`wifi5g_prepare_reboot`), so
      the next boot doesn't hit the stale-association login delay
- Updates restart into the new firmware immediately, never gated (user decision
  2026-11-06: an update is intentional). Only the Wi-Fi watchdog's reboot is gated (Phase 1)
- [x] `flash.sh --ota [--host H]` (default `<hostname>.local`, falling back to the
      MagicDNS name `<hostname>` when that doesn't answer — tailnet-only access): build → login (password via stdin) → upload → wait →
      report. **Measured: upload 5.6 s, confirmed 16 s after upload start, ~21 s
      for the whole command when nothing needs rebuilding.** Faster than USB
- [x] Rollback demonstrated 2026-11-06: an image that calls `abort()` at the start of
      `app_main`, installed with `flash.sh --ota` → crashed on its first boot → the
      bootloader loaded the previous slot (`ota_0`), the hub logged `ROLLED_BACK` and the
      core-dump summary, Wi-Fi back in 2.5 s, `flash.sh` reported the rollback
- [x] What OTA can't change: bootloader, partition table — USB only, by design
- **Optional: signed updates** (not built; listed under Still to do) (`CONFIG_SECURE_SIGNED_APPS_NO_SECURE_BOOT` +
      `CONFIG_SECURE_SIGNED_ON_UPDATE_NO_SECURE_BOOT`, RSA-3072, Secure Boot V2
      signature format, no eFuses burned):
  - verification runs in the **running app** when an update arrives — no
    bootloader change, so it can be switched on later through a normal OTA
    (the old firmware doesn't check, the new one does from then on)
  - `flash.sh --gen-signing-key` creates the key in `.esp/secrets/` (gitignored);
    builds sign automatically (`CONFIG_SECURE_BOOT_SIGNING_KEY`)
  - effect: even with the admin password, nobody can install firmware you didn't sign
  - **the key must be backed up**: lose it and every future update needs USB.
    `flash.sh` refuses to enable signing until the user confirms a backup exists
  - USB flashing keeps working regardless (this isn't hardware secure boot)

#### On-board diagnostic log (`hublog`, user request; stays in the final build)
For long tests without a serial cable: log on the board, download later.
- [x] `/storage` = LittleFS (joltwallet/littlefs 1.23.1; 1.23.4 since 2026-12-16) on the `storage`
      partition; first mount formats it (one-time "Corrupted dir pair" error is
      just the blank partition). Mount 5 ms
- [x] `esp_log_set_vprintf` hook keeps WARN/ERROR from everything + INFO from
      `wifi5g hubsys web* sample boot hublog prov` (later also `zb ts auto auto.http script ha`);
      strips colour codes; drops
      prefix-only fragments (the Wi-Fi driver prints capability dumps in pieces)
- [x] The hook only copies into a 32 KB PSRAM ring (it can run inside the Wi-Fi
      driver: no flash I/O there); a task writes to flash every 10 s, and a
      shutdown handler flushes on every `esp_restart()` (watchdog, OTA, planned).
      A hard crash loses ≤ 10 s
- [x] Two rotating files, 256 KB each (`/storage/logs/events{,.1}.log`)
- [x] UTC timestamps via SNTP (`pool.ntp.org`, synced 3 s after IP); the RTC keeps
      time across soft reboots; `+Ns` uptime before the first sync after power-on
- [x] `sample` line every 5 min: uptime, Wi-Fi state, channel, RSSI, counters, heap
- [x] `GET /api/logs` (authenticated, flushes first, streams both files) +
      "Download log" on the System page (in Settings since 2026-11-06)
- Cost: 64 KB PSRAM, no internal RAM; flash writes only when there are new lines
  (~50–100 KB/night), wear-levelled over 7 MB
- Phase 5 builds the script log (`log(...)`, script errors) on this

#### Phase 2 findings
- **IDF 6.1 never calls the WebSocket URI handler for the handshake.** The
  common pattern `if (req->method == HTTP_GET) { /* auth */ }` is dead code: an
  unauthenticated client got a socket. Auth must be in `ws_pre_handshake_cb`
  (`CONFIG_HTTPD_WS_PRE_HANDSHAKE_CB_SUPPORT`), registration in the post hook
- **Don't drop the link right after replying.** Switching Wi-Fi 30 ms after the
  `202` lost the reply in flight; the client received it only when the board came
  back (60 s later on a failed trial) — the UI would have hung. Switches now start
  ≥ 800 ms after the request is accepted
- **Status must not show a stale result.** The trial state is set to `running`
  when the request is accepted, not when the Wi-Fi task picks it up
- **`flash.sh` waiting on serial**: `cat | tr | sed | awk` held the ready line for
  minutes (`tr` block-buffers into a pipe; `cat` only died on its next write after
  awk exited, ~30 s). awk now reads the port directly: `--prov-only` 42 s → 15 s
- Internal heap with web server + a logged-in WebSocket client: ~139 KB free
  (min ~111 KB)

### Phase 3 — Zigbee coordinator + enrollment (done 2026-11-06; availability tracking not yet observed firing)
- [x] `espressif/esp-zigbee-lib` **2.1.0** (released 2026-10-30; **2.1.1** since 2026-12-16; built against IDF
      5.5.6) builds and links on IDF 6.1. Stack NVRAM in the NVS `zb_storage` partition
- [x] **Coex before Wi-Fi connects**: `esp_coex_wifi_i154_enable()` in `zb_start()`,
      before `wifi5g_start()`
- [x] **Coex priority — measured 2026-11-06** (802.15.4 PTI via `esp_ieee802154_set_coex_config`):
  - txrx/txrx_at HIGH permanently: Wi-Fi never associates (NO_AP_FOUND after 15 s,
    every attempt). A coordinator is always receiving, so HIGH never yields
  - driver defaults (idle 4, txrx LOW, txrx_at MIDDLE) from boot: network formation
    never completes, with Wi-Fi `PS_NONE` or `PS_MIN_MODEM`
  - **chosen**: HIGH until the network is formed/restored, defaults after.
    Formation 576 ms, restore 8 ms (done before Wi-Fi starts)
  - Wi-Fi **without power save** (`WIFI_PS_NONE`) since 2026-11-06. Modem sleep was used
    first ("formation never completed with PS_NONE"), but that was measured with the
    boost bug below. Re-measured with PS_NONE: ping 19 ms avg (2–60; modem sleep ~60 ms),
    80/80 Door events strictly alternating under load (3927 small downloads + ping every
    50 ms, 2966/2966 answered; lighter in bytes than the modem-sleep test: 2 MB vs 29 MB),
    boot → IP unchanged. User decision: modem sleep not needed
  - **Zigbee reception with these priorities — measured 2026-11-06**, Door sensor
    opened/closed by hand (~2 s per state): Wi-Fi idle 14/14 events, Wi-Fi loaded
    (1059 downloads = 29 MB in 170 s from the hub + ping every 50 ms) 18/18 events.
    Strict open/closed alternation, longest gap 3.7 s: **no report lost**
  - **Boot → Wi-Fi was 17.7 s with Zigbee — root cause found and fixed 2026-11-06:
    our coex boost never ended.** `esp_ieee802154_set_coex_config()` only *stores* the
    PTI values; the 802.15.4 driver applies a PTI when an operation starts (`enable_rx`,
    transmit, ED — `esp_ieee802154_util.c`, `esp_ieee802154_dev.c`). The coordinator sits
    in one long receive, so the HIGH set for the restore stayed in force until its first
    transmit. Measured with a link-time `--wrap` on `esp_coex_ieee802154_txrx_pti_set`:
    PTI HIGH at 0.85 s, LOW only at the first TX (10.9 s / 13.9 s). While 802.15.4 is HIGH,
    Wi-Fi can't transmit at all: the first connect's single probe on ch 36 (at 1.7 s) never
    reached the air (laptop mt7925 in monitor mode on ch 36: 0 of 5 boots; 0 of 30 extra
    36-only probes), so the walk went on through every channel (15 s, DFS ones passively)
    → NO_AP_FOUND, and the retry at 18.4 s connected. Rare fast boots = an early 802.15.4
    transmit. **Fix**: `coex_settle()` also calls `esp_coex_ieee802154_txrx_pti_set(txrx)`.
    Verified: PTI LOW at 0.864 s; boot → IP **1.67 s** (no stale association) and **5.9 s**
    after an abrupt reset (4 s = AP holding the stale association; 5 boots). Zigbee keeps
    the priorities the plan chose — this only ends the boost when it was meant to end
  - How it was found (so nobody repeats it): not DFS passive scanning (moving the router to ch
    36 changed nothing), not "coex denies Wi-Fi until the first connect failure" (an early
    failure didn't help). The A/B that pointed at Zigbee: no Zigbee → probe on air at 1.74 s
    every boot; Wi-Fi started 20 s after Zigbee → connected at once. The early auth abort
    (Phase 1), re-measured after the fix: with a stale association the AP ignored the retried
    auth too (IP ~8.5 s vs 5.9 s without the abort), so it stays removed. Planned reboots deauth
    first (`wifi5g_prepare_reboot`), so only crashes and power blips pay the AP's ~4 s
  - Laptop capture notes: the mt7925 monitor interface works only as `wlan0` itself
    (NetworkManager told `managed no`, RF-kill unblocked), and in that mode it captured
    on ch 36 but nothing on 40 even from a hub probing without coex
- [x] Form network on first boot: channel mask {15, 25} → channel 15; random PAN
      (0x4668); network key generated by the stack. Starts **before Wi-Fi**, never waits for it
- [x] Device registry (`zb_dev.c`): PSRAM table (32 devices), persisted to
      `/storage/zb/devices.json` by a saver task (no file I/O on the Zigbee task),
      **including endpoints and cluster lists**
- [x] Interview (Basic "magic" read + Active EP in parallel on announce → Simple Desc
      → IAS CIE write + unsolicited enroll + zone read → bind + reporting; 2 s retries
      ×6, then resume on the next check-in). **Verified 2026-11-06 with two Zbeacon DS01
      contact sensors** (Tuya-made, IEEE a4c1…, ep 1: Basic, Identify, Power Config,
      IAS Zone, Poll Control; zone type 0x0015):
  - join → card in the UI within a second; Basic answered 0.7 s after the announce
  - open/closed via Zone Status Change Notifications from the first second, before
    the interview finished (they notify the coordinator without being enrolled)
  - after the fix below: interview resumed on the next wake-up and **completed in
    ~0.7 s** (EPs → descriptor → CIE write ok → zone type → reporting configured →
    the device's own Enroll Request answered)
  - bug found: ZDO callback context carried the 64-bit IEEE in a pointer (32-bit on
    the C5) → truncated → every Active EP response dropped. Context is now slot+short
  - battery 100 % / 3.0 V, RSSI −44…−66 dBm at a few metres
  - Power Configuration, read from Keys through `/api/zb/raw` on 2026-11-18 20:53 (answered when
    woken by a tap): only 0x0020 BatteryVoltage (30 = 3.0 V) and 0x0021 BatteryPercentageRemaining
    (200 = 100 %); 0x0000/0x0001/0x0010/0x0011, 0x0031, 0x0033–0x003A, 0x003E all 0x86
    (unsupported). No battery size, thresholds or alarm mask: its low-battery signal is the IAS
    zone status bit
- [x] Web: Devices page (default), `GET /api/zb`, `POST /api/zb/{permit,rename,remove}`;
      live over WebSocket (polls only when the socket is down). Permit-join round trip verified (open 10 s → 9 s left → closed)
- [x] OTA health = Zigbee up + web server (Wi-Fi no longer required)
- Internal heap with Zigbee + Wi-Fi + web (no client): **95 KB free, lowest 63 KB**
  (Phase 2: 133 / 98) — Zigbee costs ~40 KB
- [x] Enrollment ("Scan for devices" in the UI):
  - [x] permit-join 120 s (button toggles open/close) with live countdown over WebSocket
  - [x] devices appear live as they announce (WebSocket push within 100 ms)
  - [x] interview: active endpoints, simple descriptors, Basic cluster (manufacturer,
    model, power source); the card shows "interviewing" until done
  - [x] bind + configure reporting (battery, temperature, humidity, on/off, occupancy)
    (reference bug: never initialised → no reports ever arrived). Only battery reports have
    been seen; the others need such a device (Still to do)
  - [x] user names the device; persisted to LittleFS **including the cluster list**
    (reference bug: restored devices had none)
  - rooms: not doing (user decision 2026-11-06)
- [x] **Acceptance test: a cheap no-name reed/contact sensor** — passed 2026-11-06 (above): press
      "Scan", insert the battery, it shows up, gets interviewed and reports open/closed. Sleepy
      end devices give seconds, not minutes, so: the interview starts **immediately** on the
      announce, reads batched, retries short; Tuya "magic packet" (Basic attributes incl.
      0xFFFE in one request; many Tuya devices stay silent without it); IAS enrollment (CIE
      address write, Enroll Response to the request plus an unsolicited one; without it a
      contact sensor **never reports**); Zone Status Change Notifications as the state source;
      a sensor asleep mid-interview is finished at its next check-in
- [x] Capability mapping, sensors only: IAS Zone and Power Config (battery) verified with the
      contact sensors (zone type contact). Motion / water / smoke / CO / vibration zones,
      Temperature, Humidity, Occupancy and On/Off are built but never seen with such a device
      (see Still to do). Pressure and illuminance: not doing (user decision 2026-11-06)
- [x] Device page: live state, LQI/RSSI, last seen, availability, rename, remove — done;
      re-interview (redoes every step; battery devices at their next check-in) — verified
      2026-11-06 on the Door sensor: pressed twice, each time "waiting for it to wake up",
      then on the next open/close the full interview ran and completed in 620 / 639 ms.
      Controls (on/off) since the first plug, 2026-11-17 (below)
- Availability tracking — built: battery devices offline after 25 h of silence; mains devices
      pinged after 10 min of silence. Never seen firing: see Still to do
- [x] Network map from the coordinator's neighbour table (both sensors listed with
      LQI/RSSI/depth; only direct neighbours have been seen)
- [x] **First router: a SONOFF S60ZBTPF smart plug (2026-11-17)**. It joined but never showed up:
      the registry was filled only from `DEVICE_ANNCE`, none reached the hub, and `DEVICE_UPDATE`
      / `DEVICE_AUTHORIZED` were dropped. Now three ways in: announce, join signals (a new device
      adopted and interviewed at once) and the neighbour table every second (devices removed
      since boot skipped until they announce or join again). Without an announce a router's MAC
      capability is guessed as FFD + mains + receiver on (the table's rx-on flag is false for a
      router heard only via link status). The interview also reads On/Off at once. Verified:
      adopted from the neighbour table 57 s after boot, interview 379 ms (ep 1: Basic, Identify,
      Groups, Scenes, On/Off, Metering, Electrical Measurement, Diagnostics, 0xFC57, 0xFC11; ep 242
      Green Power proxy); at later pairings `DEVICE_UPDATE` → interviewed in 395 ms →
      `DEVICE_AUTHORIZED` 2 s later
- [x] **Why the plug's announce never arrived (measured 2026-11-17)**. Four pairings, one
      `DEVICE_ANNCE` (the stack doesn't drop it). A temporary raw 802.15.4 receive log
      (`--wrap=esp_ieee802154_receive_done`) showed the plug's MAC seq 219 and 223 received and
      **220–222 never delivered by the hub's radio**, within 63 ms; the announce was among them.
      RSSI −54 dBm, 0 CRC errors (`CONFIG_IEEE802154_TXRX_STATISTIC`): the radio wasn't listening.
      ~1,190 "rx aborted by coex" per 2 min with or without Wi-Fi load (the radio handed to Wi-Fi
      ~10×/s, Phase 4's 102.4 ms cycle); 47–70 % of the hub's own transmissions aborted by coex.
      A lost unicast is retried by the MAC, a broadcast isn't; an end device's announce is a MAC
      unicast to its parent, so Door/Keys never lost theirs. Diagnostics removed afterwards.
      After `Mgmt_Leave` with rejoin the S60ZBTPF went silent until its button was held
- [x] **On/Off and the meter (2026-11-17)**: `zb_set_on()` (ZB_ON/OFF/TOGGLE, queued to the
      Zigbee task) behind Lua `zb.set(dev, "on", bool)` / `zb.toggle(dev)`, the HA switch
      "Power" (was a binary sensor) and `POST /api/zb/set` (the card's Turn on/off button).
      Electrical Measurement (W, V, A) and Metering (kWh) with the device's own multipliers
      and divisors (read at the interview, persisted); in the UI, `zb.get` ("power",
      "voltage", "current", "energy"), `zb.on` and HA. Found while testing:
  - reporting setup frames get lost (coex): the plug once confirmed only 0x0B04, so on/off
    never reported. The setup is now tracked per cluster (answered = configured or refused)
    and re-sent to always-on devices every 20 s, up to 5 times, and again 30 s after each boot.
    Seen: try 1 after boot → 0x0006, 0x0B04, 0x0702 all configured
  - after every on/off command the state is read back at 1.5 s and 4 s (the meter at 4 s), so
    a lost report can't leave a wrong state
  - the S60ZBTPF freezes power and current while the relay is off (raw 88 W / 66 at 4 s, 30 s and
    17 min after off; live while on); voltage stays live (raw 22111 → 22188 after 17 min, the
    line side): power and current are shown as 0 while the device reports off. It can't measure
    what a load would draw while off, so "turn on only if the load wants > 10 W" has to be
    on → measure → off (the hub reads the meter back 4 s after a command), or auto-off when
    the draw stays low
  - verified on the plug (an ~88 W load: 88 W / 221 V / 0.63–0.66 A) from Lua (set, toggle,
    off, `zb.on` true then false, the errors), aioesphomeapi 46.30.0 (switch + 4 sensors, on →
    88 W, off → 0 W) and `/api/zb/set`; the card's button and the map in the browser by the
    user (2026-11-17)
- [x] **Attribute survey** (2026-11-17; a temporary tool, since removed: Discover Attributes on
      Metering, Electrical Measurement and every manufacturer cluster ≥ 0xFC00, then everything
      listed read and logged). The S60ZBTPF, complete lists:
  - 0x0702: 0000 summation (0), 0200 status, 0300 unit (0 = kWh), 0301/0302 = 1/1000, 0303,
    0306 (0 = electric). No instantaneous demand
  - 0x0B04: 0000, 0505 V, 0508 A, 050B W, 0600–0605 = 1/100, 1/100, 1/1. **No 0x0300: it does
    not report AC frequency**
  - 0xFC11 (19): 0x7004 = 660 (mA), 0x7005 = 221885 (mV), 0x7006 and 0x7008 = 88172 (mW): the
    same readings as 0x0B04 in finer units (identified by matching them); 0x700d = 17000,
    0x700f = 253000, 0x7011 = 4000000: by their values probably the 17 A / 253 V / 4000 W
    protection limits, with uint8 flags 0x700c/0x700e/0x7010; 0x7009–0x700b (uint32) and
    0x700c = 0; also 0001, 0010, 001c, 7003 (a string), 7007. Labels other than the matched
    readings are inferred, not confirmed
  - 0xFC57 (14): bool/uint8/uint16 settings (0002–0013). Identified 2026-11-18: Amazon's
    Works With All Hubs (WWAH) cluster, whose attribute list is exactly 0x0002
    (DisableOTADowngrades) … 0x0013 (OTAMaxOfflineDuration)
  - 0xFC11 0x0001 (bool) and 0x7007 (uint8) were later set up as the switches "Network LED" and
    "Overload protection" (below); both read 1. What writing them does is not recorded here
- [x] **Time server on the hub endpoint** (2026-11-17): Time cluster server with TimeStatus,
      TimeZone, DstShift, LocalTime. The stack serves the Time attribute from
      `ezb_zcl_time_server_interface_register` (`get_utc_time` returns ZCL time, seconds since
      2000-01-01 UTC, 0xFFFFFFFF until SNTP; the stored attribute stays 0xFFFFFFFF); the other
      four are set every second on the Zigbee task (TimeStatus master | synchronised | master
      zone/DST). Verified by the hub reading its own Time cluster over Zigbee (the reply a device
      gets): 0 s from the clock, TimeStatus 0x07, TimeZone 3600, DstShift 0. Writing the Time
      attribute with `ezb_zcl_set_attr_value` and no interface asserted in the stack (`zigbee`
      task) on the trial boot, rolled back. Incoming Time-cluster frames are logged ("asked the
      Time server"): the S60ZBTPF reads it 4 times at power-up (2026-11-18), so the server stays
- [x] **Firmware version per device** (2026-11-18): read at every boot, after a rejoin or
      announce, and 60 s after an update the hub ran (user: all three); always-on devices 40 s
      after boot, 20 s apart; sleepy ones when heard from, 30 s apart; 5 tries. Persisted in
      `devices.json`, `fw` in `/api/zb`, "Firmware" row on the card. Basic 0x0001/0x0003/
      0x0006/0x4000 and the device's OTA **client** attributes 0x0002/0x0007/0x0008 (read with
      the ZCL direction bit set). S60ZBTPF: app 16, hw 16, date 20250411, build "1.0.2", OTA
      file 0x00001002, manufacturer 0x1286, ImageTypeID **0xFFFF** (not filled in)
- [x] **Device firmware updates, the OTA Upgrade server** (built and first used 2026-11-18).
      Design agreed with the user: no OTA database on the board; Home Assistant
      keeps the index. Pieces:
  - `components/zb/zb_ota.c`: OTA Upgrade server cluster on the hub endpoint (file table 1). One
    image at a time, in **PSRAM** (≤ 1 MB): the stack reads blocks on the Zigbee task, where file
    I/O is not allowed, so not LittleFS. Stage = a task (PSRAM stack) downloads it (HTTPS with
    the CA bundle, or http:// to LAN/tailnet only), checks sha512 (PSA), the OTA header (magic,
    length, total size, optional destination IEEE) and the header against the device
    (manufacturer code, image type, not its current version). Start = `add_ota_file` + Image
    Notify, jitter only (sleepy target: when next heard from; always-on: every 5 min, 6 at
    most; no ask 5 min after the 6th → failed, "the device didn't ask for the image"). Cancel =
    image removed from the stack (on the Zigbee task, so never mid-read) and freed; the device's
    next block request gets NO_IMAGE_AVAILABLE (untested; API only). Every
    server step goes through `zb_ota_on_server_progress`: START admits only the target's short
    address with the image's manufacturer code and image type and another file version, else
    `NO_IMAGE_AVAILABLE`; FINISH answers upgrade time 0 (now); 10 min without a block = failed.
    The reboot gate waits while fetching or sending (`zb_ota_busy`)
  - Every Query Next Image is also taken from the raw frame (`ezb_zcl_raw_command_handler`,
    returns false so the stack still answers it): what the device runs, whether or not an image
    is offered. **Ask** = an Image Notify with only a jitter, so an always-on device answers
  - Offers (`zb_ota_offer`): newer file version + URL + sha512 + notes, persisted with the
    device, dropped once it runs that version or newer. Install = stage from the offer, start
    by itself once staged
  - API: `GET /api/zb/ota` (state, progress, error), `POST /api/zb/ota` with `action` stage /
    start / cancel / ask / offer / install. Card:
    offer + **Install**, progress
  - Home Assistant: an `update` entity "Firmware" per device with an OTA client, listed once its
    version is known (ESPHome ListEntitiesUpdate 116 / UpdateState 117 / UpdateCommand 118:
    install → `zb_ota_install`, check → asks HA for the index check, below). Versions as the
    decimal OTA file version (HA compares them as numbers; the index lists them that way);
    title = make + model, release notes = the offer's. `HA_MAX_ENT` 384 → 416
  - `ha_app/check_ota.sh` in the HA app (moved from `tools/` to the root, user 2026-11-18):
    Koenkk/zigbee-OTA `index.json` against `/api/zb`, matched as Zigbee2MQTT does
    (zigbee-herdsman `findMatchingOtaImage`: manufacturer code + image type, min/max file
    version, modelId, manufacturerName), highest version offered; never installs
  - **When to check is HA's** (user, 2026-11-18; app 1.2.0 dropped its own 6 h timer): HA's
    "Controlla aggiornamenti" sends CHECK to each Firmware entity; the hub, which has no index,
    sends HA a HomeassistantActionRequest (35, to the client that subscribed with 34)
    `hassio.addon_stdin` {addon `local_zigbee_hub`, input `check`}, at most once per minute;
    the app reads "check" from stdin (`stdin: true`) and runs the checker. Needs the ESPHome
    entry option `allow_service_calls`. HA never checks an ESPHome update entity by itself
    (`should_poll` False; 0 CHECKs in 70 min), hence the automation
    `automation.zigbee_controlla_aggiornamenti_firmware` (every 6 h at :00,
    `homeassistant.update_entity` on the ESPHome update entities)
  - library notes: esp-zigbee-lib is closed source; how the server behaves came from Espressif's
    `examples/ota_upgrade/ota_server` and another project using the same calls (raw handler for
    the query, START gate with `NO_IMAGE_AVAILABLE`, finish times 0)
- [x] **S60ZBTPF update found, checked without installing** (2026-11-18): asked → Query Next
      Image: manufacturer 0x1286, image type **0x000b**, file 0x00001002. Its own query right
      after a hub restart and the ImageTypeID read both said 0xFFFF (the wildcard) and overwrote
      the real type: fixed, 0xFFFF never replaces a known type. Index:
      `SN-TLSR8656-S60-01-v2.1.3.ota`, 0x1286 / 11 / file 8451 (0x2103), 148864 bytes (listed as
      "SONOFF S60ZBTPF\S60ZBTPG"). The checker offered it; HA showed the update entity on,
      installed 4098, latest 8451, install + progress + release notes (served through
      `update/release_notes`; `release_summary` stays null). In the user's HA:
      `update.bike_firmware`, `update.door_firmware`, `update.keys_firmware` (Door/Keys: 0x1286,
      file 0x10030007, ImageTypeID 0xFFFF, nothing in the index)
- [x] **The check path, end to end** (2026-11-18): Bike offer cleared → HA off →
      `homeassistant.update_entity` (what the native button calls) → hub asks the app → app
      "offered … file 8451" → HA on, latest 8451, within 15 s. The 6 h automation, triggered by
      hand: same path
- [x] **First device update: the S60ZBTPF, 1.0.2 → 2.1.3** (2026-11-18, Install pressed by the
      user in HA): fetched, sha512 + header ok and staged in 2 s. **The plug didn't ask** after
      the image notify with payload type 3 (manufacturer, image type, version); a jitter-only
      notify (type 0) → its Query Next Image 64 ms later, admitted. Transfer 148864 bytes in
      408 s, Upgrade End success, restart; 60 s later: app 17, date 20260907, build "2.1.3",
      file 8451; offer dropped; online and on throughout. Fix: the offer's notify is jitter-only
      too (type 3 answered 0 of 1, type 0 4 of 4; one lost frame can't be ruled out)
- [x] **The S60ZBTPF's late energy total: fixed by 2.1.3** (2026-11-18). On 1.0.2 the summation
      stayed 0 through a whole charge and published ~70 Wh only after the load ended (not the
      Time server's doing). On 2.1.3 it rises in 1 Wh steps while charging (every ~40 s at 86 W).
      Unplugged mid-charge, the total came back lower (0.094 → 0.080 kWh): the plug keeps its
      counter in RAM and saves it now and then (HA's total_increasing takes the drop as a reset,
      no double counting)
- [x] **The S60ZBTPF after a power cut, and its power-on behaviour** (2026-11-18). Came back with
      the relay **off** (it was on), and the hub kept showing "on" for 5 min: no report after the
      restart, no announce seen, so the registry kept the old state (the hub's mistake, read
      back and corrected by a re-interview: `on: false`). So its factory StartUpOnOff was off or
      toggle; it was overwritten (with "on") before being read, so which one is unknown. Now:
  - `zb_set_power_on()` writes StartUpOnOff (0x4003: 0 off, 1 on, 2 toggle, 0xFF previous) and
    reads it back; read at the interview, persisted, `power_on` in `/api/zb`; `/api/zb/set`
    `{"power_on": …}`; a select on the card ("After a power cut"); HA select "Power on behavior"
    (Off / On / Toggle / Previous, config category; the API's first select: ListEntitiesSelect
    52 / SelectState 53 / SelectCommand 54). The S60ZBTPF accepted 0x01 and then 0xFF
    (status 0, read back 0xff): set to Previous at the user's request
  - the Devices page doesn't redraw while a select in a card has focus (an open list would close)
  - always-on devices with On/Off: state (+ 0x4003) read every 5 min and as soon as one
    rejoins or announces, so a silent power cut is corrected within 5 min
  - the plug's clusters, all of them (after 2.1.3, re-interview): ep 1 server: Basic, Identify,
    Groups, Scenes, On/Off, Metering, Electrical Measurement, Diagnostics, 0xFC57, 0xFC11; ep 1
    client: Identify (new with 2.1.3; the hub's gateway endpoint has the Identify server), Time
    (served), OTA (served); ep 242: Green Power proxy (client 0x0021)
- [x] **Any attribute, any command: `zb_raw.c`** (2026-11-18). Read up to 8 attributes, write
      one, or send a command on a manufacturer cluster (≥ 0xFC00; standard clusters keep their
      dedicated calls), with optional endpoint (default: the one with that cluster), manufacturer
      code and client side. Sent from the Zigbee task; the answer is matched by source address +
      cluster + kind (a read response holding one of the asked attributes, so the hub's own reads
      stay its own; a write response; a Default Response for a command or a refused read/write),
      8 requests in flight, no answer in 4 s = timeout (a sleepy device answers only while awake).
      The registry still applies every answer. Exposed as `POST /api/zb/raw` (waits up to 5 s;
      numbers as JSON numbers or "0x…" strings) and Lua `zb.read` / `zb.write` / `zb.command`
      (the answer comes back through the automation queue to a callback; a script never waits).
      Used through the API (the dialog's Test read, below) and from scripts (user, 2026-11-18)
- [x] **Per-device Home Assistant settings** (2026-11-18): a **Home Assistant** button on each
      device card opens a dialog listing what the device publishes:
  - the hub's own entities, each with a publish checkbox; a hidden one is stored by a stable key
    (`zone`, `power_draw`, `voltage`, `current`, `energy`, `power_on`, `signal`, …; from
    `ha_device_builtin_json`, so the UI and the HA model share one list)
  - up to 8 own entities per device: name, sensor / on-off / switch, cluster, attribute, ZCL
    type, manufacturer code, endpoint, scale (value = raw ÷ scale), unit, device class, state
    class (none / measurement / total_increasing), read interval (10 s – 1 h; sleepy devices:
    when heard from), and "0 while the device's switch is off" (the dialog, all fields, seen in
    the browser by the user, 2026-11-18). **Test read** reads the
    attribute through `/api/zb/raw` and fills in its type. The hub reads each at its interval
    (first read 45 s after boot) and also takes reports of that attribute; a switch writes 0/1
    and reads it back 1.5 s later
  - `GET /api/zb/ha?ieee=` / `POST /api/zb/ha` (replaces a device's settings), persisted in
    `devices.json` (`"ha"`), applied by the HA model (entity set change → HA reloads)
  - HA's entity identity is type + name (Phase 6), so an own entity with the same type and name
    as a hidden built-in one takes over its entity id and history
  - `HA_MAX_ENT` 416 → 448; own entities count against it (32 devices × 8 own would not fit:
    the model stops adding at the limit). `max_uri_handlers` 56 → 64 (52 in use)
- [x] **The Bike's precise readings** (2026-11-18, set up with the dialog): 0x0B04 gives whole
      watts and 1/100 A; 0xFC11 has mW, mA and mV (survey above). Built-in Power draw, Voltage
      and Current hidden; own sensors with the same names: Power draw 0x7006 and Current 0x7004
      (÷1000, every 10 s, 0 while off), Voltage 0x7005 (÷1000, 60 s); switches Network LED
      (0x0001) and Overload protection (0x7007). In HA under the same entity ids as before:
      25.78 W / 0.216 A on, 0 / 0 at the off, no stale reading while off
- **SONOFF inching, first attempt** (2026-11-18, removed): it sent mode 0x81 as "auto-off"; the
      plug never switched itself off and an "off" was undone 5 s later. An off → on test (relay
      read every second) showed **0x81 = back on N s after each off, 0x80 = off N s after each
      on**. Frame as zigbee-herdsman-converters `inchingControlSet` (`src/devices/sonoff.ts`):
      command 0x01 on 0xFC11, manufacturer code 0x1286, endpoint 1, bytes as `LIST_UINT8` (no
      length prefix): `01 17 07 80 <mode> 00 <seconds × 2, LE> 00 00 <XOR of the 10 bytes
      before>` (mode 0x00 = never). The plug answers status 0 even without the manufacturer
      code, so acceptance proves nothing
- [x] **Inching, rebuilt with both modes** (user, 2026-11-18): `zb_set_inching(device, mode,
      seconds)`: never (mode byte 0x00), turn off N s after each on (0x80), turn on N s after each
      off (0x81); 1–3599 s. For eWeLink devices (0xFC11 server, manufacturer code 0x1286 or Basic
      "SONOFF"). The plug can't be asked, so the hub keeps what it last sent (`devices.json`
      `st.inching` / `st.inching_s`; unknown until first set). HA select "Inching" (config, key
      `inching`): Never, Turn off after 5 s / 30 s / 1 min / 5 min / 15 min / 30 min / 59 min, Turn on
      after the same; card select "By itself"; `/api/zb/set {"inching": "none"|"off"|"on",
      "seconds"}`. **Verified through the ESPHome API** (aioesphomeapi `select_command`, as HA sends
      it), relay read from the plug every second: "Turn off after 5 s", on at 19:41:32 → off by
      19:41:37; "Turn on after 5 s", off at 19:41:47 → on at 19:41:53; "Never" → state Never, Bike
      left on. The name is SONOFF's (eWeLink calls the feature "inching")
  - the same file names more of 0xFC11 (`addCustomClusterEwelink`): 0x7009 energyToday, 0x700a
    energyMonth, 0x700b energyYesterday (uint32), read 2026-11-18 on 2.1.3: 56 / 136 / 80
    (0 on 1.0.2; Wh by their size: yesterday's charge was ~70 Wh). 0x0010 faultCode =
    50462720. 0x0002 backLight, 0x0014/0x0015 delayed power-on, 0x0017 detach relay: 0x86
    (unsupported) on this plug
- **Green Power is not supported** (user, 2026-11-18): battery-free switches (Hue Tap and
  similar) need a Green Power sink on the coordinator; the hub has none, so their presses are
  never received, even when a mains device (the S60ZBTPF has a proxy on ep 242) relays them.
  README says so
- [x] **Network map drawn** (2026-11-17): SVG, hub in the middle, every device around it; a line
      per direct link from the neighbour table, coloured by LQI, dashed for sleepy end devices;
      square = router, circle = end device; devices not in the table sit unlinked ("route
      unknown")
- [x] **Web server stalls (found and fixed 2026-11-06; re-interview re-tested by the user)**:
  - one WebSocket client that stops reading blocked the server's only task for
    `send_wait_timeout` (10 s) per push — measured 12 s + 7 s freezes for every page
    and login. Now WS sockets get `SO_SNDTIMEO` 0.5 s and a failed push closes that
    client (browser reconnects). Re-measured: one 1.6 s blip (mostly the test
    client's own 0.9 s login), then 11–32 ms
  - `zb_network_json` took the Zigbee lock on the HTTP task (up to 200 ms per
    snapshot); during an interview, every state change queued another snapshot and
    the server fell behind ("ctrl socket queue full"). Now the Zigbee task refreshes
    a copy of PAN/channel/neighbours every second and the HTTP task only copies it
  - the Devices page didn't redraw while anything in the cards had focus, so the
    clicked Re-interview button froze the cards. Now only a focused text field pauses
    it; Re-interview shows requested → re-interviewing → done
- UI tabs: Devices (incl. the hub's motion sensor card), Automations (Phase 5), Status
  (read-only: Wi-Fi, recovery counters with the last disconnect reason in words, memory, system,
  firmware), Settings (everything that changes something: Wi-Fi networks, firmware update, log
  download, restart, Tailscale, Home Assistant, time zone)
- [x] Zigbee lock around every stack call from other tasks — audited 2026-11-06, none
      missing. All `ezb_*` calls in `zb_dev.c` (interview, enroll, bind/report,
      availability pings) are reached only from the Zigbee task (signal/ZCL/ZDO callbacks,
      `zb_dev_tick` posted via `esp_zigbee_task_queue_post`). From the HTTP task:
      `zb_permit_join` and `zb_network_json` take `esp_zigbee_lock_acquire`; `zb_remove`
      posts the Mgmt_Leave to the Zigbee task; rename/list/lookup touch only the registry
      (`s_mtx`). Lock order is always Zigbee lock → `s_mtx` (web never nests them), and the
      saver copies under `s_mtx` and writes the file after releasing it.
      A failed registry save sets `s_dirty` again and is retried (fixed 2026-11-06, `e0997a7`);
      since 2026-11-07 the retries back off (4 s doubling to 60 s) and log every 10th failure

### Phase 4 — Tailscale (done 2026-11-07)
- [x] **Spike**: microlink builds and runs on IDF v6.1 / mbedTLS 4: ChaCha20-Poly1305
      through PSA (the chachapoly module is private in mbedTLS 4), randomness from
      PSA (no entropy/CTR-DRBG contexts), DERP TLS verified against the IDF CA bundle
      (upstream used `VERIFY_NONE`), failed DERP connects free their TLS context
      (upstream leaked ~20 KB per attempt)
- [x] microlink + wireguard-lwip in `components/tailscale/` with their licences
      (`microlink/LICENSE`, `microlink/x25519-license.txt`, `wireguard/LICENSE`; the X25519
      code itself moved to `components/hubcrypto/` with its licence on 2026-11-15).
      Cellular/PPP/AT-socket transport gone; the last dead `ml_at_socket_is_ready()`
      branches and the unbuilt `ml_peer_nvs.c` removed 2026-11-07
- [x] We own Wi-Fi: `ts_task` starts microlink once the STA has an IP; microlink has
      no Wi-Fi calls left (the optional TX-power setter was removed 2026-11-07)
- [x] Memory: H2/JSON buffers and all four microlink task stacks (42 KB) in PSRAM;
      mbedTLS buffers in PSRAM (`CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC`, lever 3). Audited:
      no PSRAM-stack task writes flash (node keys and settings are written by
      `ts_task`, internal stack). With Zigbee + Wi-Fi + web + Tailscale (no UI
      client), after IPv6 was turned off: **79 KB free, lowest 42 KB** (2026-11-07)
- [x] Settings in our UI: auth key, on/off, log out, access mode. The hostname comes
      from `flash.sh --hostname` (prov). No peer allowlist, on purpose: who can reach
      the hub is decided by Tailscale ACLs
- [x] UI: state, tailnet IP, MagicDNS name, home relay region, peers with
      offline / direct / "relay (DERP fra)" (Status page)
- [x] Verified: `tailscale ping zigbee-hub` from the dev machine (direct, 4–5 ms);
      from peer A (another house, same ISP) direct via the NAT-PMP endpoint, 10–27 ms,
      15/15. UI from a phone on cellular: works (user, 2026-11-07)

#### What the port needed (measured 2026-11-06/07)
- **Online state**: microlink's "online" meant "has a slot in my table"; it now uses
  the control server's `Online` and live `OnlineChange` updates (parsed in the
  wrong format upstream, so they never matched)
- **DISCO key cache**: every DISCO message did a fresh X25519 (tens of ms);
  now once per peer. `tailscale ping` 85 → 62 ms
- **Logging cost**: ~10 INFO lines/s of per-packet DISCO/DERP logs, each ~7 ms on the
  115200-baud console, inside the tasks that move packets. Demoted to DEBUG:
  `tailscale ping` 50 → **4 ms**. `POST /api/ts/debug` turns them back on for 10 min
- **Home DERP region was hard-coded to Dallas** (`ML_DERP_REGION` 9, also the STUN
  server): every relayed packet crossed the Atlantic, and a DERP server only
  delivers to clients connected to it, so peers homed elsewhere (peer A on fra,
  peer B, a cloud VM, on iad) got `PeerGone` for every DISCO ping and CallMeMaybe and never
  answered. Now: home region by STUN latency to every region (3 rounds, minimum per
  region — the minimum filters the coex sleeps), reported as `PreferredDERP`:
  **fra, 19–22 ms**. Plus up to 2 extra DERP connections to peers' home regions,
  opened on demand, closed after 60 s without our traffic, 60 s back-off for a
  region that fails. peer B relay → direct
- **DERP Nagle**: each frame was two TLS records (header, payload) and Nagle held the
  second for the server's delayed ACK. One record per frame + `TCP_NODELAY`:
  peer A → hub via DERP 58–199 ms → 41–49 ms (plus the coex sleep, below)
- **Pongs** went out over DERP even for direct pings, keeping other-region DERP
  connections alive for nothing; now only when the ping came via DERP
- **LAN vs hairpin**: a LAN peer answers on its LAN address and via the router's
  public address (through the ISP's CGNAT, 90–280 ms); whichever pong came first won.
  A trusted LAN path is no longer replaced by a public one
- **CallMeMaybe** was sent once, at startup (before DERP was even connected); now with
  every relay probe, and a direct ping from a relayed peer is answered with a burst
  of pings back (0, 0.2, 0.5, 1, 2, 3.5 s) to the address it came from
- **Probing follows need** (user request; upstream: 3 s heartbeats and 15 s probes
  for every peer, forever):
  - active peer (WireGuard data, not keepalives, within 45 s): direct → heartbeat 3 s;
    relay → probe + CallMeMaybe every 5 s
  - idle, UI open (a WebSocket client connected): direct → heartbeat 10 s (inside the
    15 s trust); relay → probes taper 15 → 30 → 45 s. Opening the UI refreshes every
    path at once (measured: all direct again within 2 s)
  - idle, no UI: nothing. Traffic starting restarts discovery at once
  - offline (control server): never. The control server pushes their return live
- **No persistent WireGuard keepalive** (was 25 s for every peer with a session,
  forever); Tailscale peers don't use one either
- **NAT-PMP** (`ml_pmp.c`): see "A peer behind the same ISP" below
- **IPv6 off** (`CONFIG_LWIP_IPV6=n`): nothing used it; cost 43.6 KB flash and 2.0 KB
  static internal RAM. microlink's unused IPv6 STUN code is behind `LWIP_IPV6`

#### Latency over the tunnel: the coex sleep (measured 2026-11-07)
- Despite `WIFI_PS_NONE`, the hub sends QoS-Null PM=1 / PM=0 once per beacon (laptop
  mt7925 in monitor mode, 25 s, 244 of each for 243 beacons): **Wi-Fi sleeps 56 ms
  (54.6–58.2) of every 102.4 ms** while 802.15.4 has the radio: PM=1 at ~43 ms after
  the beacon, PM=0 ~3 ms before the next. The AP holds frames for the hub meanwhile
  (delayed ping replies arrive on exact multiples of 102.4 ms). It's the coex
  scheduler (closed `libcoexist`; the IDF docs describe 802.15.4 coex as priority
  only). Not changed: it is "Zigbee wins"
- Effect: ~53 % of packets to the hub wait 0–56 ms (~15 ms average) per direction,
  LAN and tunnel alike
- Tunnel cost on the hub: 5.4 ms turnaround on air vs 1.8 ms LAN (+3.6 ms per packet)
- `tailscale ping` showed a clean 48 / 100 ms alternation via DERP: it sends the next
  ping 1 s after the previous reply, so the RTT shifts the next ping's phase in the
  102.4 ms cycle by ±26 ms — in, out, in. An artifact of the tool, not of the hub
  (hub-internal DERP ping → pong measured flat at 4–7 ms)

#### The "post-boot stall" was the dev machine (measured 2026-11-07)
- Symptom: right after an OTA or restart, the UI and pings from the dev machine stalled for
  3–21 s at a time (up to 202 pings in a row lost), while the router and the phone lost nothing
- Ruled out on the hub, each measured: lwIP core lock (longest hold 102 ms), socket exhaustion
  (peak 9 of 24), CPU stalls (none > 300 ms), coex (default priorities 1.5 s after boot)
- Cause: **ARP flux on the dev machine**: Ethernet and Wi-Fi on the same subnet with Linux's
  default `arp_ignore=0`, so both answer the hub's who-has for the Ethernet IP (Wi-Fi 68 ms
  later) and lwIP keeps the last answer: the hub sends that address's traffic to the laptop's
  power-saving Wi-Fi card. Only after a boot (empty ARP table). Not a hub bug; fix on the dev
  machine if it matters: `arp_ignore=1` + `arp_announce=2`, or not both interfaces on one subnet
- Diagnostics added while hunting it, kept: `lwIP core lock held N ms by <call>` (WARN,
  ≥ 200 ms; normal holds are 50–100 ms) for every WireGuard call, a 50 ms sampler of the
  core-lock holder, a socket census (`lwIP sockets in use: N of 24`, full list at ≥ 21), and a
  CPU-stall detector

#### A peer behind the same ISP: why IPv4 direct needs NAT-PMP (measured 2026-11-07)
- Peer A (a container in another house, same ISP) never got a direct path: its pings reached
  the hub, no IPv4 packet from us reached it. The ISP routes between its own customers before
  the CGNAT, so our packets arrive from our router's ISP-side address <router WAN 10.x> with
  whatever port the router picked, and peer A's router filters by exact address:port
- tailscaled on the dev machine gets a NAT-PMP mapping and advertises <router WAN 10.x>:41641:
  why its IPv4 path "sometimes" worked (IPv6 otherwise; at similar latency it prefers IPv6)
- Now the hub maps UDP 51820 on the router (NAT-PMP, RFC 6886; 2 h lifetime, renewed at
  half-life, retried every 10 min) and advertises <router WAN 10.x>:51820 as a "portmapped"
  endpoint (and in CallMeMaybe): peer A → hub **direct, 10–27 ms, 15/15**, both sides (was
  120–220 ms via DERP)
- With a public IPv4 from the ISP (user plans to ask) the CGNAT goes; NAT-PMP stays useful (a
  predictable port)

#### Access mode: "Tailnet only, no password" (user request; built 2026-11-07)
Offered in the UI (Settings → Tailscale) once Tailscale is connected. Code:
`components/web/access.c` (+ `hub_ip4_input_hook` in `components/tailscale/ts.c`).
- [x] Web UI, `/api`, `/ws` and OTA accept connections **only via the Tailscale
      interface**, and the admin password is not asked there (`web_guard`, the WS
      pre-handshake check, `/api/session`, `/api/login` all pass for tailnet
      connections in this mode). The ESPHome API (Phase 6) must use the same check
- [x] Enforcement, two layers (lwIP is a weak host):
  1. `httpd_config_t.open_fn` = `access_open_fn`: in this mode a connection whose
     local address isn't the tailnet IP or whose peer isn't in 100.64.0.0/10 is
     closed before a byte is read
  2. `LWIP_HOOK_IP4_INPUT` (custom hook header `hub_lwip_hooks.h`, set on the lwip
     component from `components/tailscale/CMakeLists.txt`): packets that arrive on
     the Wi-Fi netif addressed to the tailnet IP are dropped — **always**, not only in
     this mode (they're never legitimate). Armed once Tailscale has an IP; counter
     `forged_dropped` in `GET /api/access`
- [x] mDNS stopped in this mode (`mdns_free`), restarted when the LAN opens again
- [x] Switching on: `POST /api/access` needs the password once more, a connected
      Tailscale, and the request itself coming over Tailscale (LAN → 409)
- [x] Lockout recovery: BOOT (GPIO28, the C5's download-mode strap) held 10 s →
      LAN with password for 15 min; `flash.sh --prov-only --lan-access` writes a fresh
      nonce into `prov` (`lanreset`), a nonce not seen before turns the mode off at
      boot. USB path verified by Claude; BOOT press verified by the user (2026-11-07).
      GPIO28 reads 1 = released at boot
- [x] Who on the tailnet can reach it is decided by Tailscale ACLs (README says so). **Not
      true until 2026-11-18**: microlink had no packet filter, so any peer in the hub's netmap
      reached any port (in this mode without a password). Enforced since (below)
- [x] Verified 2026-11-07: forged TCP SYNs from a LAN host (scapy, frames straight to the hub's
      MAC) to <tailnet IP>:80: 0 of 3 answered, `forged_dropped` 3; to the LAN IP 3 of 3. Switch
      on: from the LAN → 409, wrong password → 401, right one → on. In the mode: LAN port 80 reset
      before any response, mDNS gone, over the tailnet `/api/status` 200 without a cookie (also
      from peer A). `flash.sh --ota` with no `--host` → tailnet name, no password, upload 22.8 s,
      mode kept after reboot. `flash.sh --prov-only --lan-access`: mode off, LAN + password and
      mDNS back

#### Library check (2026-12-16)
IDF, Lua, wireguard-lwip, microlink (past 1cb8d1c: README/CI) current. Updated: esp-zigbee-lib
2.1.1, mdns 1.16.0, littlefs 1.23.4, CodeMirror (cm.js rebuilt), CPython 3.14.11, HA app Alpine 3.25

#### Security update from upstream (2026-11-18)
Library check (user: "check if ANY of the libraries we use have updates"): ESP-IDF v6.1.1,
wireguard-lwip advisory **GHSA-7grw-r329-8g8c** (2026-11-10), and microlink 207 commits past our
base (216da33, 2026-03-17) including a release audit; everything else was current. Ported by hand
into our fork (security first, then robustness; feature commits like cellular, subnet router,
OTA, Ethernet skipped):
- [x] **WireGuard (GHSA-7grw)**, `wireguard.c` and the refc crypto patched as is, `wireguardif.c`
  by hand: the replay check runs right after authentication and before the endpoint or any state
  moves, keep-alives included (ours also skipped it for keep-alives); a cookie reply doesn't move
  the endpoint; inner IPv4 header length checked; 64-bit replay difference; base64 padding;
  Reject-After-Messages on the received counter; index collision loop; initiation rate limit (it
  was inverted, never applied); keys wiped after use; a peer reset wipes the handshake and all
  three keypairs expire. Kept ours: the endpoint revert on peer reset (microlink: "any" = DERP).
  Test: 40 replays of a captured transport packet from another port during a download, **0** hub
  packets reached that port (no positive control: Still to do)
- [x] **Control plane**: Noise msg2 heap overflow on a 1–2 byte body, msg2 exactly 48 bytes, "HTTP/1.1
  101" status line (af3a58e, dd29cf6); Noise frames over 16 KB refused before allocating (d6493c0);
  keys used only when exactly 32 bytes (e72ef92); KeyExpiry range-checked; H2 window underflow and
  stitched JSON (d0aa0c3). The server is authenticated by its pinned Noise key (`ml_noise.c`), so
  port 80 needs no TLS
- [x] **Revocation**: `PeersRemoved` is a list of NodeIDs and `PeersChangedPatch` of PeerChange objects
  by NodeID; both were parsed as nodekeys, so **a removed or revoked node kept WireGuard access
  until a reboot** (5d4536b). Now by NodeID, a rotated key replaces the old one (patch or peer list,
  944055b), and after a complete peer list the peers not in it are removed
- [x] **Long-poll reassembly** (ideas of 630a525, 963298c, 847f2b0, b133022; our own code): one Noise
  frame was parsed alone and only the last stream-5 DATA frame kept, so an HTTP/2 frame continuing
  into the next Noise frame was cut and a MapResponse over several DATA frames silently dropped,
  while "connected" — a missed `PeersRemoved` or `PacketFilter`. Now partial frames carry over,
  messages split by the 4-byte LE length, anything out of bounds reconnects
- [x] **Packet filter (ACLs)**, `ml_filter.c` + `ml_routes.c` copied from upstream 1cb8d1c (MIT; IPv6
  parsing compiled out): new TCP connections and UDP/ICMP need a rule of `PacketFilter(s)`, replies
  to the hub's flows pass, only the tailnet IP is a destination, nothing new before the first policy.
  First installed **log-only** with would-drops logged: 306 accepted, 9 would-drops, all IP protocol
  99 (TSMP disco-key advertisements, which Tailscale handles before its filter, so they pass now).
  Then **enforced** (`TS_FILTER_MODE` in `ts.c`): 72 accepted, 0 dropped, UI and HA fine.
  `/api/ts` `filter` {mode, policy, rules, accepted, dropped}. A refusal not seen live: Still to do
- [x] **STUN / DISCO / endpoints**: our home-region probe loop parsed *every* STUN reply, so anyone
  could set our advertised public address; now only an answer to one of our probes (f2ade3e,
  worse here). DISCO from keys not in the netmap dropped before X25519 (CPU DoS). One ping per
  destination with its own txid, a pong accepted only from the address pinged and sealed by that
  peer's key (2cfc1fb: a re-sent pong made an attacker the "direct path"); first pong of a round
  wins and a trusted path stays unless a LAN one appears (1637300, simplified). Tunnel-internal,
  loopback, link-local, multicast endpoints refused (2e567c6, 3f2216a); no unvalidated endpoint at
  peer-add, DERP until DISCO validates (da55beb: one-way tunnels to CGNAT peers). Seen: all 4 online
  peers direct (two VPN nodes, HA, the dev machine)
- [x] **WireGuard robustness**: handshake timestamps from wall time, else an NVS floor + uptime, so peers
  don't drop the hub's initiations after a reboot (484fcc4, aec27f9; NVS by `ts_task`, never the
  PSRAM-stack task). It was uptime: maybe the unexplained first HA dial with no answer (Phase 6).
  Timer handshake retries stop after 90 s (a476b46); 64-packet replay window; MTU 1280 like
  Tailscale (2748d1c, was 1420); nonstring constants for GCC 15
- [x] **DERP**: a frame header split across TLS records is finished, not a reconnect (6a7d72f,
  0a1e403); a stale connect request no longer reconnects over an unfreed session (2778a2d, leak)
- [x] **Control reads and DISCO load** (ported after the user asked whether *every* update was done):
  a read that has started must finish within 30 s without progress / 90 s in all and stops on
  shutdown (it retried up to minutes; debc839); an early Noise frame cut off by the first read after
  the handshake is completed before use instead of being parsed as a new header later (cf2fea8); a
  peer's CallMeMaybe answered at most once per 5 s, and a full probe table reuses its oldest slot
  (9996bcd, e422812). Installed: tunnel direct 30 ms, 4 peers direct, filter 0 dropped, HA connected,
  lowest internal 20.9 KB
- Not ported, and why: the keypair locking commits (d17a212, ac8ad21, f389f4f, 12796da): every
  WireGuard call here already holds the lwIP core lock (`wgl_*`), so TX can't reuse a nonce; RX via
  `netif->input` (5c8d60c…): ours calls `ip_input` under the core lock; 787cf01 (handshake kick per
  pong): ours sends at most one per peer; 9018254 (endpoint off the best path): every heartbeat pong
  moves it back; 876200a (two slots, one /32): a key rotation removes the old slot first; dcba23b
  (full peer table): 16 slots, 9 peers in the netmap; event-driven idle, subnet router/exit node,
  OTA, Ethernet, cellular, config UI: features we don't use
- RAM: the 64-slot probe table and the filter's tables first sat in internal RAM (lowest 16.7 KB),
  then were moved to PSRAM: **58 KB free, lowest 20.9 KB** (22.0 KB before the update)
- `tailscale ping` 5–61 ms direct, UI requests 33–95 ms, `cm.js` 120 KB in 0.74 s over the tunnel
  (as before); HA (2026.11.2) reconnected after every install

### Phase 4b — Subnet router for a remote Home Assistant (not doing, user decision 2026-11-07)
Asked: could the hub advertise the home LAN on the tailnet so a remote HA finds devices
like Ariston and hOn? **Not needed**: both are cloud integrations, so a remote HA reaches
them already. hOn = pyhOn → Haier's hOn cloud. Ariston NET water heaters/boilers = Ariston
cloud (HACS integration). The only local Ariston path is Ariston *air conditioners* via HA's
Midea integration (HA 2026.8, local polling); revisit only if one of those shows up.
The user's Ariston is a water heater (cloud only). Typing device IPs by hand in HA would be
fine for the user, so missing discovery is no blocker if a local-only device comes along.

Findings, in case it comes back: feasible (`Hostinfo.RoutableIPs` in `ml_coord.c`, to verify
against tailscaled; lwIP `CONFIG_LWIP_IP_FORWARD` + `CONFIG_LWIP_IPV4_NAPT` with NAPT on the
WireGuard netif) but no discovery (mDNS/SSDP don't cross Tailscale). If built: route approval or
`autoApprovers`; HA's Tailscale app needs `accept_routes: true`; per-device /32 routes; drop
packets from Wi-Fi that aren't for the hub; no MSS clamping in esp-lwip NAPT (MTU 1280); NAPT
table 512 entries (~16 KB); forwarding costs CPU on the WireGuard path, so rate-limit (Zigbee
first)

### Phase 5 — Automation (Lua 5.5) (built and mostly verified 2026-11-07; boot-loop guard, RGB LED, new pins, buzzer endurance 2026-11-08; router-off test pending)

**Tests** (user: "tests are last"; the open ones are under Still to do): `zb.on` on real door
changes (`t_door`, 2026-11-07/08); the door's state back after an OTA restart, before any report
(Keys stays `nil` until it reports once); UI on the phone (Automations layout, the CodeMirror
editor, Settings → Time zone; user, 2026-11-08). Buzzers: Phase 1b and "Buzzer endurance" below.

Built in addition to the list below: `zb.devices()`, `timer.cancel(id)` (also cancels
cron), timers by global function name (survive a restart), `json.encode/decode`,
`print` = `log`; since 2026-11-18 `zb.read` / `zb.write` / `zb.command` for any attribute or
manufacturer command (Phase 3, `zb_raw.c`).

**Decided (user, 2026-11-04): Lua.** Why: most pasted scripts will be written by
the user or an AI, and Lua is widely known; the C API gives per-script memory caps
(custom allocator) and runaway-loop aborts (instruction hook); ~200–250 KB flash;
MIT. Rejected: Berry (Tasmota; lean but niche), QuickJS (full JS, viable but
heavier), mJS/Elk/Espruino (JS subsets — pasted normal JS often fails). ESPHome
has no runtime scripting (YAML compiled to C++), so nothing to borrow there.

- [x] Vendor Lua 5.5.1 (latest at time of writing; MIT) into `components/lua/`; allocator into PSRAM with a
      per-script memory cap (default 256 KB). Unmodified sources; `LUAI_MAXCCALLS=100`
- [x] One `lua_State` per script, all run on one automation task (events are
      queued to it — Lua never runs on the Zigbee or HTTP task)
- [x] Sandbox: no `io`, `os.execute`, `require`, `load` of bytecode; instruction
      count hook aborts runaway scripts; errors reported to the UI with line numbers
- [~] API — verified on hardware: `timer.*`, `cron`, `state` (kept across reboots),
  `json`, `http` (HTTPS, POST + headers, LAN plain HTTP, bad host → 0), `secret` + masking,
  `gpio.*`, `net.online`/`net.on("up")`, `zb.devices`/`zb.get`, `zb.on` (door changes, see
  the tests above). `net.on("down")`, `retry_for` across an outage and `gpio.on`: see Still to do. Last known device state (zone status, on/off, occupancy within 2 s of a
  change; battery/temperature/humidity at most every 5 min) is saved in `devices.json` and
  restored at boot, so `zb.get` and the UI have it right after a restart (verified
  2026-11-08: the door's state was back after an OTA restart, before any report). Side effect:
  the first report after a boot no longer counts as a change unless the value differs
  - `zb.on(device, attr, fn)` — state change triggers
  - `zb.get(device, attr)`; `zb.set` / `zb.toggle` since the first plug (2026-11-17, Phase 3)
  - `timer.after(s, fn)`, `timer.every(s, fn)`, `cron("0 7 * * 1-5", fn)`
  - `state.get/put(key, value)` — small persistent KV for scripts
  - **HTTP requests** (user request; first used for an Alexa routine trigger URL)
    - `http.request{url=, method="GET"|"POST"|"PUT", headers={}, body= | json={},
      timeout=10, retry_for=0, on_done=function(status, body) end}`
      plus shorthands `http.get(url, opts)` / `http.post(url, body, opts)`
    - **never blocks the script**: queued to one dedicated HTTP task, the result
      comes back later through `on_done` on the automation task (status 0 =
      network error / gave up)
    - **HTTPS** with the ESP-IDF certificate bundle (public CAs), certificates
      verified; plain HTTP only to LAN / tailnet addresses (private, link-local, 100.64/10)
    - **`retry_for = seconds`**: while offline or on errors (5xx, timeouts),
      retried with backoff until that deadline — for alarms that must arrive
      once Wi-Fi is back. Default 0 = one attempt, dropped when offline
    - limits: response bodies truncated at 16 KB; queue of 16 requests;
      per-script rate limit (default 10/min); one TLS connection at a time
      (mbedTLS buffers in PSRAM since Phase 4; no visible change in the internal
      low-water mark when a script made HTTPS calls)
  - **Secrets**: `secret("alexa_alarm_url")` reads a value stored under
    Automations → Secrets (write-only in the UI, kept in NVS, never shown in script
    text or logs). URLs with tokens belong there, not pasted into scripts;
    `log()` masks secret values if a script prints one
  - `log(...)` → UI log stream
  - **GPIO** (user request: 3 V buzzers on the board's pins):
    - `gpio.claim(pin, ...)` — top level only (2026-11-07, see GPIO safety)
    - `gpio.write(pin, 0|1)`, `gpio.read(pin)`, `gpio.on(pin, "rising"|"falling"|"both", fn)`
      (debounced, delivered through the automation queue — never from the ISR)
    - `gpio.beep(pin, ms)` / `gpio.beep(pin, {on=100, off=100, times=3})` for
      **active** buzzers (on/off), non-blocking, driven by a timer not the script
    - `gpio.tone(pin, hz, ms)` for **passive** buzzers (LEDC PWM)
    - **`gpio.pattern(pins, steps, {rounds=N})`** (user request 2026-11-07) for several
      buzzers in step: `steps` = `{{mask, ms}, …}`, bit *i* of `mask` = `pins[i]` on.
      Played by C on a precise timer (30–40 ms steps would jitter if Lua timed them),
      non-blocking; `gpio.stop(pins)` ends it. The alarm from Phase 1b is the built-in
      example. A buzzer's ground may be a second pin driven low (Automations → GPIO), set as
      "ground for <output>". Defaults from Phase 1b: drive strength 3, 2 s cap per pulse
  - **Network state** (user request 2026-11-07): `net.online()` (Wi-Fi associated with
    an IP, now) and `net.on("up"|"down", fn)`, so a script can change what it does
    when the uplink is gone (e.g. a longer local alarm when Alexa can't be reached)
- [x] GPIO safety — verified 2026-11-07 (buzzer1 IO5, buzzer2 IO6 + ground IO8, config
      left on the hub): pins 28 and 11 refused; a second script using an owned pin stops
      with "GPIO 5 is used by script …"; a script that errored 0.3 s into a 5-round
      pattern left both pins low, the pattern stopped and no owner (checked 1 s after the error)
  - only pins enabled in the UI (Automations → GPIO: name, direction) are usable;
    scripts may refer to them by name (`gpio.write("buzzer", 1)`)
  - pins that are never allowed: SPI flash / PSRAM bus (15–22), USB D−/D+ (13/14), UART0
    console (11/12), BOOT (28); 27 as ground only. Exact list and reasons: "GPIO map of
    this board" (Hardware section), from the C5 datasheet + this board's schematic
  - [x] **the 2026-11-08 allow list is in code** (`auto_gpio.c`, `app.js`, the probe, the
    error message). Verified on the hub: GPIO 0, 1, 2, 7, 25 each configured as an output,
    driven high/low and read back 1/0 (booting with something attached to 7 and 25: Still to do)
  - one script owns a pin at a time. **Claims only while the script loads** (user decision
    2026-11-07): any gpio call at top level claims, `gpio.claim(...)` for pins used only in
    handlers; a handler using an unclaimed pin gets an error. So a conflict is reported at
    Save (the save response carries it: `started: false`), never when the trigger fires
  - **fail-safe**: when a script stops (disabled, error, timeout, OOM, deleted),
    every output it owned goes low and any beep/tone stops — a crashed script
    must never leave a buzzer screaming
  - the UI GPIO page shows each enabled pin's state and owning script
- [x] **RGB LED on IO27** (user request; built and verified 2026-11-08): the WS2812-type LED
      between the USB ports (WS2812B-0807 per the schematic) **takes R, G, B order**, not the
      usual G, R, B (GRB showed red for green). Values go out as given, no white balance
      (user: scripts balance it). It latches its colour until the next frame or power-off.
      Verified: colours, fail-safe off when the owning script errors, off after a crash
      reboot, a colour requested during a buzzer pattern shown when it ends, the "ground for"
      link and its validation. Design (user):
  - **Lua never sees IO27 as a pin**: it is buzzer 1's ground (a setting, held low by C from
    boot; `gpio.write(27, …)` is an error like any ground pin). The LED has its own API:
    `led.set(r, g, b)`, `led.off()`, and `led.claim()` with the same rules as GPIO claims
  - the LED takes power and ground from the board; IO27 is only data-in. Steady low = no data,
    the colour stays. A frame ≈ 80 µs (24 pulses ~30 µs + ≥ 50 µs low latch)
  - **C arbitrates the pin**: a ground pin names the output(s) it is the ground for; for a
    frame those must be low, are switched to **input** (undriven, so no current through the
    buzzer either way) for the ~80 µs, then driven low again. A ground naming no output
    releases **every** configured output (never wrong, only slower). If one is high (pattern,
    beep, tone, `gpio.write(…, 1)`), the colour is sent once all are low; `led.set` never blocks
  - **fail-safe**: when the owning script stops, C sends "off" in the same path that drives its
    outputs low (after another script's pattern if one plays), and once at every boot (the LED
    keeps its colour through a reset)
- [x] **Time without Wi-Fi** — event triggers and `timer.*` need no clock. The RTC keeps the time
      through soft resets, panics and watchdog reboots, so cron works at once after them (seen:
      after the panic reset on 2026-11-07, cron fired at 15:25 before Wi-Fi was up). Only a
      power-off loses it; then cron waits for SNTP and the Automations page says "clock not set".
      No last-known time in NVS: after a power-off it would be wrong by the time the hub was off
- [x] Engine survives a script crash: one script's error/timeout/OOM disables that
      script only; the engine task and other scripts keep running. Verified: endless loop
      stopped at 1000 ms, OOM at 256 KB, C-stack overflow as a Lua error, others unaffected.
      **And if the hub itself crashes while a script runs** (RTC marker `s_rtc_run`), the
      next boot disables that script (persisted, reason shown) — verified with a deliberate
      32 KB-stack build: one panic, next boot disabled it, the other script ran normally
- [x] **Boot-loop guard** (user, 2026-11-08; built 2026-11-08). A script must never be able to keep the hub
      in a reset loop — Zigbee is the top priority. Found the hard way: `t_buzz` played at
      start, a loose buzzer reset the chip (`RTC_PWR_GLITCH`) ~1.7 s into every boot, and
      `s_rtc_run` didn't catch it because the pattern runs in C after the script's top
      level has returned (Phase 1b follow-up). Two layers:
  - **Buzzer marker**: whenever a pattern, beep or tone is playing, a marker in RTC memory
    names the owning script(s); cleared when the last one stops. At boot, if the reset was
    abnormal and the marker is set, that script is **disabled** (persisted, like
    `s_rtc_run`) with the reason shown in the UI: "the hub reset (power glitch) while this
    script's buzzer was playing". Abnormal = power glitch, CPU lockup, brownout, panic,
    interrupt/task watchdog. Normal = power-on, the RST button/serial reset, `esp_restart()`
    (OTA, planned reboots, the Wi-Fi watchdog's reboot)
    - whether RTC memory survives a real `RTC_PWR_GLITCH` is unknown (Still to do; fallback:
      the marker in NVS, written by the automation task when a pattern starts)
  - **Safe mode**: a counter (NVS) of abnormal resets less than 60 s after boot, cleared once
    the hub has run 60 s. At 3 in a row the engine **starts no scripts** this boot (nothing
    disabled or deleted): UI banner with "Start scripts" and the last reset reasons. Zigbee,
    Wi-Fi, web and Tailscale start as always
  - neither layer changes Zigbee's boot order or blocks it: both run inside the engine's
    start, after the device registry is loaded
  - **Tests**, each verified from the serial log and the UI:
    - [x] RTC marker survives a panic: `rtc_kept: true` after every deliberate crash
      (test build: `idf.py -DHUB_TEST_HOOKS=1`, `POST /api/debug/crash`; installed by OTA
      and crashed only after the trial was confirmed)
    - RTC across a real `RTC_PWR_GLITCH`: unknown until one happens (Still to do) — every boot
      logs "RTC memory kept/not kept" with the reset reason. The safe-mode counter is in NVS,
      so safe mode doesn't depend on it
    - [x] panic while a pattern plays → next boot: that script disabled with "the hub reset
      (crash) while this script's buzzer was playing…", LED off (was red), the other
      script running, Tailscale and Zigbee back
    - [x] safe mode: crash 5 s into each boot (`{"boots": 3}`) → counter 1 → 2 → 3, then "SAFE
      MODE, scripts not started" (the enabled `t_door` stayed stopped), Wi-Fi + Tailscale +
      API up, API `boot.safe_mode: true`; `POST /api/auto/safe` (the banner's "Start
      scripts") → safe mode off, `t_door` running. The UI banner itself: not looked at yet
    - [x] normal reboots never disable anything: Settings → Restart and an RST pulse (reports
      power-on), each during a playing alarm → script still enabled, reset reason "normal".
      OTA restarts use the same `esp_restart()` path as Settings → Restart
- [x] **Buzzer endurance on the hub** (user, 2026-11-08), buzzers held by the case (legs 2
      holes apart, IO5/IO27 + IO6/IO8), serial captured:
  - [x] 50 rounds with Zigbee traffic — **passed 2026-11-08 with three buzzers** (buzzer 3 =
    + IO2 / − IO0 added; GPIO config `buzzer3`=2, `gnd3`=0 "ground for buzzer3"), a harsher
    pattern than the alarm: 2 s rounds of a 30 ms A→B→C chase, all three stuttering 25/25 ms,
    rotating pairs 50 ms, all three on 400 ms, 60 ms off; 50 rounds (100 s). The user flipped
    the Keys sensor during the first ~65 s: **62 changes received, strict open/closed
    alternation, 0 repeats** (each also seen by `t_door`); **0 resets** (uptime 849 → 992 s
    unbroken, 150 s serial capture with no WARN/ERROR). Heap afterwards: 69 KB internal free,
    lowest since boot 30 KB
  - [x] the same with Wi-Fi load — **passed 2026-11-08**: the 3-buzzer chime, 50 rounds,
    while the dev machine downloaded `cm.js` over the tailnet in a loop (163 × 120 KB = 19.6 MB,
    0 failed) and pinged the LAN IP every 50 ms (2471/2471, avg 21.6 ms, max 93 ms): **0
    resets** (uptime unbroken), 0 Wi-Fi disconnects. Together with the Zigbee run above this
    settles Phase 1b's open question: neither radio makes the buzzers reset the hub
- [x] UI editor (verified by the user, 2026-11-08): paste/edit,
      Save → syntax check (`luaL_loadbuffer`) before storing, enable/disable,
      live log, last error; a load error (e.g. GPIO conflict) is shown at Save with its line.
      Automations page = scripts, pins, editor, script log, **Secrets, GPIO** (moved from
      Settings 2026-11-07; Time zone stays in Settings)
  - **Editor = CodeMirror 6** (user decision 2026-11-07; Monaco rejected: no mobile support,
    MBs). Lua highlighting, search, bracket matching, completion of the hub's API. Theme =
    only background, text, font, gutter and syntax colours from the page's CSS variables;
    everything else is CodeMirror's own light or dark default, chosen by the page's mode
    and switched live with the toggle / the system. Sources + pinned versions in
    `tools/codemirror/` (`build.sh` → `components/web/ui/cm.js`, committed; npm cache and
    `node_modules` under `.esp/`), so the firmware build needs no Node. **120 KB gzipped**
    (view 177 KB + state 46 KB minified are most of it; search + autocomplete ~15 KB gz).
    Loaded only when the editor opens; the textarea is shown at once and stays if `cm.js`
    can't load. Measured over the tailnet: 0.71 s for the 120 KB, then 304 (ETag = build
    id, so once per firmware update). App image 2.0 → 2.2 MB
- [x] Scripts persisted in LittleFS (`/storage/scripts/*.lua`), started at boot
      after the device registry is loaded (before Wi-Fi: `net.online()` false at start,
      then `net up`)
- [~] Built-in examples: `examples/*.lua` in the repo (since 2026-11-07, user
      request: a clear location), compiled into `app.js` at build time, offered in the editor;
      none is stored on the hub until saved (door opens → buzzer + Alexa URL with `retry_for`; weekday-morning
      `cron` that logs which doors are still open; `morning-check.lua` not run yet: Still to do)
  - [x] `door-alarm.lua` verified 2026-11-08: the alarm plays on all three buzzers while a door is
    open (pattern capped at the engine's 10 min) and stops when the last open door closes; the
    routine URL (secret `alexa_alarm_url`, deleted from the hub 2026-11-18) is called once per
    alarm start → HTTP 200 in 1.5–2.7 s from the hub (0.22 s from the dev machine: the hub pays
    a full TLS handshake), and Alexa ran the routine. 4 open/close cycles on Keys: alarm off the
    moment Keys closed, "perfectly" (user). A door reopened right after closing starts a new
    alarm and a new call
  - [x] `keys-alarm.lua`: the user's alarm, see Phase 5b

#### Phase 5 findings (2026-11-07)
- **A script crashed the hub into a boot loop.** The engine task had 32 KB of stack "sized
  for `LUAI_MAXCCALLS=100`" — but Lua bounds the *number* of nested C levels, not their
  size. A `string.gsub` callback level costs ~1.15 KB (gsub's frame alone is 880 B), so a
  script nesting pcall/gsub/sort overflowed the stack (`Stack protection fault`, task
  `auto`); the script was saved as enabled, so every boot crashed ~2 s in, before Wi-Fi
  (USB reflash needed). Measured worst case at 160 KB: **116.4 KB** (gsub nested to the
  limit, uncaught, traceback at the deepest point); mixed pcall/gsub/sort 73 KB; also tried:
  `__tostring`, `string.format`, `__index`, `table.sort`, coroutines, deep patterns — all
  end in a clean "C stack overflow" error. Stack now **160 KB in PSRAM**
- **Pre-auth crash in the web server (fixed)**: cJSON recurses 64 B per nesting level up
  to `CJSON_NESTING_LIMIT` (default 1000). A 255-byte login body of `[` (LAN mode, before
  the password) needed ~16 KB on the 8 KB httpd stack. `CONFIG_CJSON_NESTING_LIMIT=32`
  (Kconfig of the managed component) bounds every parse site: web bodies, `json.decode`
  of HTTP responses, microlink (netmap still parses). Verified: 4000 `[` to
  `/api/auto/tz` → 400, hub up
- A firmware that crashes on its trial boot is rolled back before it can be tested —
  test builds that are meant to crash must go over USB (or expect the rollback)
- Internal heap with the engine (no scripts): **74 KB free, lowest 37–40 KB** (Phase 4:
  78.5 / 41.5); the engine and HTTP task stacks are in PSRAM. HTTPS from a script: no
  visible change in the low-water mark (mbedTLS in PSRAM)
- App image 2.0 MB (50 % of a slot); UI 19.1 KB gzipped

#### Phase 5 findings (2026-11-08)
- **Two failed OTA trials** (2026-11-08), both rolled back by the bootloader as designed:
  1. stack overflow on the main task (3.5 KB): a 2 KB config buffer on its stack in
     `agpio_init` → heap corruption → crash. Buffers moved to the heap
  2. `ESP_ERR_HTTPD_HANDLERS_FULL`: the URL-handler limit (40) was reached → abort at boot.
     Raised to 56 (~40 in use; 64 since 2026-11-18, 52 in use). Found only by capturing the console during the trial boot
     (the core dump's backtrace stopped at `abort`)
- **Two crashed trial boots in a row suspend Tailscale** (its own crash guard, `ts.c`):
  after the rollback the hub stayed off the tailnet, so in tailnet-only mode the UI was
  unreachable until a clean (power-on) reset or BOOT held 10 s (LAN access). **Kept as is**
  (user decision 2026-11-08): a rolled-back OTA trial counts toward Tailscale's crash guard
  like any other crash
- **`espefuse` leaves the chip in download mode**: the hub stays down until reset (RTS
  pulse). The CH343 auto-reset resets the chip whenever DTR and RTS differ, even briefly

### Phase 5b — The user's own alarm script (user request 2026-11-07; built and verified 2026-11-08, router-off test pending)
Built on Phase 5, before Home Assistant: it runs entirely on the hub, so it needs
nothing from Phase 6.
- [x] **The script is the keys alarm** (`examples/keys-alarm.lua`, installed as `keys-alarm`
      2026-11-08; its header states the rules): Door + Keys tap + Wi-Fi motion, nothing
      remembered between openings. Door opens ≤ 60 s after a Keys tap (`KEYS_WINDOW`) → silent,
      the tap used up; nothing moved inside in the minute before (`motion.moved(62, 2)` false) →
      silent, coming home; anything else, no motion signal included → alarm: 3 buzzers for 10 s,
      stopped by a tap or the Door closing, and "Allarme" in HA (below) at most once per 30 s
      (every alarm was "too eager", user). `STILL_S` = 60 s, `GAP_S` = 2 s (the door and the
      person at it move the signal themselves): user, 2026-11-17 (F10); a longer `STILL_S` means
      fewer silent openings, more homecoming alarms
- [x] Lua API for it: `motion.moving()` and `motion.moved(from_s, to_s)` (10 min of history,
      one flag per 500 ms; movement anywhere in the window → true even where part of it
      wasn't seen; otherwise any unseen part → nil). Verified with a throwaway script:
      true/false/nil as expected, bad windows raise an error
- [x] **Buzzers always**, Alexa in addition (user decision 2026-11-08)
- [x] **Alexa through Home Assistant (user, 2026-11-18)**, replacing the third-party skill:
      the script publishes `ha.binary("Allarme", …, {device_class = "safety"})`, defined false
      at load (a new entity's first value never reaches HA), on for 30 s from an alarm start
      (`ALERT_S`, the old cooldown). An HA automation on it has the Echo speak through Alexa
      Media Player (`type: tts`: no announcement chime; volume raised to max only if lower,
      then restored, because every remote volume change makes the Echo beep). Verified: the
      reminder plays, no chime at max volume, restore after 8 s. Trade-off accepted: HA down or
      router off → buzzers only; nothing is retried. Secret `alexa_alarm_url` deleted
- [x] Verified by the user on hardware (2026-11-08): open without a tap → alarm; tap then open →
      silent; come home after more than a minute with nobody inside → silent; tap to stop an
      alarm, close, later open without a tap → alarm; tap, open, don't go out, close, later
      open without a tap → alarm; the alarm stops when the door closes, and on a tap

#### Keys alarm (`examples/keys-alarm.lua`): failure decisions (user, 2026-11-08)
Setup: "Door" contact sensor; "Keys" contact sensor on the inside of the door, a magnet on
the one key; tapping the key on "Keys" = "I'm leaving with it". The hub never knows where the
key is (Phase 5c would ask Home Assistant), so every wrong guess must be an alarm, never
silence. No procedures: nobody does anything except tap when leaving with the key. A Door
opening is silent only after a Keys tap within the window, or when the house was still for a
set time before it (coming home); anything else sounds the alarm. Every alarm is the same
(user): 3 buzzers + Alexa for 10 s, stopped earlier by a Keys tap or the door closing; the tap
only stops it and changes nothing else.
- Accepted:
  - M1: tap, key put down, out within the window (window may be 60 s)
  - M6: a buzzer unplugged or broken
  - M7: door propped open, no Door event (closing it is loud)
  - F1: coming home while someone else is home → alarm
  - F6: leaving with the key without tapping → alarm until a tap
  - F7: Wi-Fi down → every homecoming alarms
  - F8: hub restarted recently → homecomings alarm
  - F9: something moving in the empty house → homecoming alarms
- Accepted only on conditions:
  - F2: B leaves while A has the key → alarm: only if it stops when the door closes
    **and** the hub guarantees A has the key and it isn't in the house. The second part can't
    be met by the hub alone; Phase 5c meets it when HA confirms the key is away
  - F3 (A leaves the key for B, B at home), F5 (second person let in by the first) → alarm:
    only if the tap that silences it causes no further problem. Met: a tap during an alarm only
    stops it (`keys-alarm.lua`), it doesn't open a window
- Not accepted:
  - F4: B opens the door (to go out or look out) while A is away with the key → alarm, and B
    can't tap (the key is with A). Never accepted (user, 2026-11-22; it was listed here with F3
    and F5 by mistake). Phase 5c
- Rejected:
  - F12: delaying the Alexa call. Alexa is called the moment the alarm starts
- Decided:
  - F10: the house must be still for 60 s before an opening counts as coming home, the last
    2 s before it left out (user, 2026-11-17; `STILL_S`, `GAP_S`)
- Tested, doesn't happen (user, reported 2026-11-22):
  - M2: Wi-Fi sensing misses a walk to the door: the sensing test saw the walks
  - F11: the person coming home seen on the landing before opening → alarm: being on the
    landing didn't count as movement inside
- Accepted as long as a natural action resets everything to normal (rule for every
  failure, user): M3 (still by the door for long, out within 3 s of moving), M4 (Door
  report lost, sensor offline or flat), M5 (hub down or script disabled). The design keeps
  nothing from one opening to the next (no `away`, no key location), so once the door is
  closed the next opening is judged fresh: closing the door is the reset

#### Wi-Fi motion sensing (`components/motion`; built and installed 2026-11-08)
The motion sensor card (Settings until 2026-11-15, now first on Devices) shows **Moving** / **Not moving**; two buttons are the only calibration:
"Not moving" (stay still 30 s → still level = p99) and "Moving" (move 15 s → moving level =
p25); threshold = geometric mean of the two (still only: 2.5 × still; neither: 800), kept in
NVS. "Moving" = a 500 ms score above the threshold within the last 2 s. Used by scripts
(`motion.moving`, `motion.moved`), the keys alarm and Home Assistant. A first version logged scores and events to LittleFS for analysis;
removed at the user's request once the live test below was convincing.
- How: the hub pings its gateway every 50 ms; the CSI of every frame addressed to the hub is
  scored every 500 ms (mean per-subcarrier std dev of the amplitude normalised per frame,
  x10000). It sees movement anywhere along the router–hub path, both ends included
- CSI on the C5, measured: with only `acquire_csi_legacy` + `force_lltf` the driver gave CSI for
  the router's beacons only (format 1, ~6/s). The ping replies (HE SU, format 4) needed the HE
  options too (ht20/ht40/vht/su/mu/dcm/beamformed/stbc all set; which one did it is not isolated).
  The replies' source MAC is the router's LAN MAC, not the BSSID: the filter is "addressed to
  the hub". With `force_lltf` both formats give 106 bytes (53 subcarriers, 8-bit I/Q). The
  score uses one format, the one most frames came in over the last 10 s (format 4 here):
  beacons are sent differently and would mix two channel shapes. 23–33 frames/s scored
- Live test (user at the desk, hub placed by the user): sitting still 160–240 with short jumps
  to 470; walking to the door 1,360–2,960; standing at the door 230–590; walking back
  1,310–2,670. Waving in front of the router 1,270–3,760, in front of the hub 1,570–4,340,
  still in between 150–290
- **RAM**: `CONFIG_ESP_WIFI_CSI_ENABLED` alone took the lowest internal free from 30 KB to
  17.9 KB (sensing off) / 14.7 KB (on): the driver reserves per static RX buffer at boot.
  Lever 2 pulled: static RX buffers 16 → 8 → **69 KB free, lowest 32.9 KB**, sensing on
- Load with sensing on (logging version): 38 downloads of `cm.js` over the tailnet in 30 s
  (4.5 MB, 0 failed), LAN ping every 100 ms 300/300 (avg 21.5 ms, as before), 0 Wi-Fi
  disconnects, Zigbee up
- [x] moving / not moving checked by the user with the default threshold 800 (no calibration
  pressed): "insanely accurate" (2026-11-08)
- [x] both calibration buttons used by the user: learned threshold **798** (geometric mean of
  the two levels; the individual levels aren't exposed), next to the hand-picked 800

### Phase 5c — Where the key is: a Find Hub tracker through Home Assistant (planned 2026-11-22; waits for the Pixel Tag in the EU)
Goal: meet F2's second condition ("the hub guarantees A has the key and it isn't in the house")
and silence F4. A Google Find Hub tracker on the key; Home Assistant knows where it is and where
A's phone is; the hub asks HA one question. Researched 2026-11-22, nothing built.
- **Hardware**: Google Pixel Tag (Find Hub, UWB, $29.99), sold since 2026-11-11 in 8 countries,
  none in the EU (the UK is the only European one); a leak of 2026-11-17 says Europe "pretty
  soon", nothing announced. The user buys one when it is sold here
- **HA side**: `googlefindmy` (HACS, BSkando/GoogleFindMy-HA; 1.9.0 of 2026-11-11; unofficial,
  reverse-engineered). It reads every device of the Google account from Find Hub (phones,
  tablets, Find Hub trackers; no brand list, the Pixel Tag isn't named yet). Login: a
  `secrets.json` made by its Docker helper (Chrome in a container, login through noVNC on port
  7900) or its `main.py` (selenium + undetected-chromedriver), with the account that owns the
  tracker, **from the same public IP as HA** (Google ties the end-to-end keys to the account
  and may revoke them from another IP or region); the contents go into the config flow. The
  bundle carries the `shared_key` that decrypts the locations (without it: `keys_missing`).
  Polls every 300 s (60 s minimum) plus FCM pushes; "Last Seen" sensor; accuracy gates. Known
  issues: for some users it goes disconnected after a while; the login tooling breaks when
  Google changes its login; a full HA restart after every update
- **Freshness** (user, 2026-11-22): the location is old only while the key is *not* with A's
  phone; while together, A's phone itself reports the tag. The dangerous stale case (A comes
  home, leaves the key, goes out again) becomes an alarm: the key's last report is at home, not
  near A's phone. What is left: the poll lag (≤ 5 min) after a very quick in-and-out
- **HA computes one binary**, "key with A, away from home": A's phone confirmed away (a fix
  within N min outside the home zone, not on the home Wi-Fi) and the tracker reported within N
  min within X m of it. Anything else (unknown, unavailable, old, A's phone home) = no
- **Homecomings never change** (user, 2026-11-22: "better no than unreliable"): when A comes
  home, A's phone is home, the answer is no and Phase 5b alone decides, as today. The one
  assumption, to verify before relying on it: A's phone's location is current when the door
  opens (short N; the home Wi-Fi counts as home)
- **Hub**: reads HA states (ESPHome SubscribeHomeAssistantStates, what its `homeassistant`
  sensor platform uses; the hub accepts the subscription today and serves nothing): a Lua call
  for an entity's state and age; no value, an old one, HA or Wi-Fi down = unknown
- **keys-alarm**: Door opens, no tap, key confirmed away with A → silent; otherwise the rules of
  Phase 5b. Unknown never silences
- What it changes (2026-11-22): only F2 and F4, silent once the key is confirmed away (B going
  out or opening shortly after A, while A is still near home, still alarms). Everything else as
  in Phase 5b: F1, F8, F9, F11 (homecomings, above), F3, F5 (the key is in the house), F6, M1
  (the key is at the door), F7 (no HA). No notification after the fact for M1 or F6 (user)
- Open: N, X, and whether a Door opening after the key's last report should void "away"

### Phase 6 — Home Assistant integration (ESPHome native API) (built 2026-11-15; verified with aioesphomeapi and with the user's Home Assistant 2026.11.1)
**One entity set, additive (user decision 2026-11-08; replaces the two modes of
2026-11-07).** With the integration on, Home Assistant always sees every Zigbee device as
its own sub-device of the hub, plus the hub's own entities, plus whatever enabled scripts
publish. Enabling or disabling scripts never hides a device (the earlier two-mode design hid
the devices once a script was enabled, breaking every HA dashboard, automation and history built
on them; clutter is HA's to hide). HA and scripts may command the same device: the last command
wins, as with two people at two switches.

Verified with **aioesphomeapi 46.30.0** (what HA's ESPHome integration uses; `uv run --with
aioesphomeapi==46.30.0`) over the tailnet and with the **user's Home Assistant 2026.11.1**.
Protocol read from ESPHome 2026.10.2 (`api.proto`, Noise) and HA core `esphome/`.

- [x] **Real Home Assistant** (2026-11-15): the user's HAOS VM (2026.11.1, on another LAN) joined
      the tailnet with the Tailscale **app** (community `a0d7b954_tailscale`, defaults: kernel
      networking, no routes); `ha dns options --servers dns://100.100.100.100` (the app's
      documented step) so `*.ts.net` resolves in HA core. ESPHome integration added through HA's
      config flow (host `zigbee-hub.<tailnet>.ts.net`, port 6053, key) → 5 devices (hub, motion
      sensor, Door, Keys, Script keys-alarm), 24 entities, then named per the user's HA rules
  - HA's ESPHome integration hard-depends on `bluetooth` (manifest `dependencies`); the user had
    removed it. Accepted by the user for this case: the VM has no Bluetooth adapter
  - HA copies the hub's manufacturer/model ("Espressif / ESP32-C5 Zigbee hub") onto every
    sub-device; the protocol has no per-sub-device fields. Firmware shown: our build version
    "(ESPHome 2026.10.2)"
  - **bug found by HA, fixed**: `project_name` "esp32c5-zigbee-hub" made HA's connect routine
    raise `IndexError` (`async_get_manufacturer_model` splits it at "."; ESPHome's format is
    `author.project`), silently: no log line, no devices, the connection stayed up answering
    pings. Found by reading the exception stored on aioesphomeapi's connect task inside the
    running HA (Python 3.14 `sys.remote_exec`, read-only). Now "Espressif.ESP32-C5 Zigbee hub"
  - measured through HA (state-change listener inside HA): script saved → HA reloads 3.5 s later,
    reconnects in 0.4 s with the new sub-device and entities; first use of a new event type → a
    second reload (by design); script switch off from HA → `off` 1.4 s later, values unknown; on
    → back; permit-join button from HA → Abbinamento on 0.1 s later; script deleted → HA removes
    the device and its entities by itself (nothing orphaned in the registries)
  - **planned reboots now say goodbye**: before, a restart dropped the TCP connection silently
    and HA showed stale states for 38.8 s (until its keepalive timed out). Now
    `hubsys_reboot_pending()` makes the server send DisconnectRequest (as ESPHome does on
    shutdown), close its clients and stop accepting: HA marks everything unavailable 0.1 s
    after the request. Reconnect took 25 s (hub listening again after 2.5 s): HA's retry
    backoff, with no zeroconf to hear the hub come back
  - [x] **outgoing connection** (2026-11-15; ESPHome `api: outgoing_connection:`, aioesphomeapi
    `outgoing_connection.py`): the device dials the client instead of waiting. HA listens on TCP
    6054; the device connects and sends its server hello (name + MAC) first, HA picks the key by
    MAC and adopts the socket as a normal API session (the device stays Noise responder).
    Target: the last client that declared itself one (HelloRequest field 4
    `outgoing_connection_target`; HA 2026.11 does), kept in NVS "ha"/"dial" (written only on
    change). Dial 3 s after start / 5 s after the target drops, 10 s connect timeout, backoff
    5 s → 5 min ±20 %; tailnet targets wait for Tailscale; DeviceInfo field 27 set. Needs a
    tailnet grant (the user's policy: host `zigbee-hub` → host `homeassistant`, tcp:6054 only)
    - verified: restart → HA unavailable 0.8 s after the request, hub dialed 8.7 s after boot (as
      Tailscale came up), **HA back 10.5 s after the request** (25 s with HA's own retries). The
      very first dial after the update got no answer within 10 s (not reproduced)
    - by design (user: correct as is): Tailscale counts as up for the tailnet-only check only
      once fully connected, so HA's own retries through the tunnel before that are refused; the
      dial covers it
- [x] **Setting** "Home Assistant integration", **off by default**, in the UI
      (Settings → Home Assistant) and as `flash.sh --prov-only --ha` at provisioning (one-shot
      like `--lan-access`: a fresh `ha_nonce` + `ha_key` in `prov`; a nonce not seen before
      turns it on with that key once, then the UI's choice holds). Off → the API server
      never starts, port 6053 closed, nothing advertised. Verified 2026-11-15: off → port
      closed (`nc`), on → listening, off again frees 6.3 KB internal + 279 KB PSRAM
  - `flash.sh --prov-only --ha` built, not run yet (Still to do)
- [x] **Script entities (user decision 2026-11-07)**, in addition to the devices: a switch per
      script and the entities it publishes. A disabled script's entities stay (history kept);
      deleting the script removes them
  - built: each script is its **own sub-device** "Script <name>" (Claude's choice: short
    entity names, the switch next to what it publishes) with switch "Enabled" (config
    category); `ha.sensor(name, value, {unit, device_class, decimals, state_class, icon})`,
    `ha.binary(name, on, {device_class, icon})`, `ha.event(name, type)` (default "fired", up
    to 4 types), `ha.remove(name)`; 8 per script, 32 in all. Definitions persisted in
    `/storage/auto/ha.json` (written by `auto_io`, never by the PSRAM-stack engine task);
    values in RAM, unknown after a restart until published, and when the script stops
  - "unavailable" isn't possible per entity: the ESPHome API only has `missing_state`, which
    HA shows as **unknown** (HA `esphome/sensor.py`: `missing_state` → `None`). Stopped
    scripts and offline devices show unknown
  - an event type (or event entity) used for the first time changes the entity set, so that
    first event doesn't reach HA (it isn't listed yet); documented in `tools/lua/hub.lua`
  - verified with a throwaway script (counter every 2 s, flag, event with two types): sensor,
    binary sensor and event listed with the right types; 7 events in 16 s; switch off → state
    false 0.29 s later and the values unknown; on → back; script deleted → client dropped
    3.3 s later, reconnect lists 24 entities without it
- [x] Entity set changes (a device paired or removed, a script publishing a new entity, a
      script deleted): the API server keeps running; the hub closes its API clients (each
      client task closes its own socket — lesson 8) and HA reconnects and lists the new
      set by itself. Entity keys come from IEEE address + attribute (devices), script name
      + entity name (scripts) and fixed names (hub), so HA entity IDs and history survive
      every change
  - HA's entity identity is `<mac>/<device_id>/<type>/<name>` (aioesphomeapi
    `build_unique_id` v3), not the key. So: sub-device id = FNV-1a of `zb:<ieee>` /
    `script:<name>`, entity names fixed ("Contact", "Battery", …) — renaming a device in our
    UI renames only the HA device. Keys: FNV-1a of type + device id + name, collisions
    resolved in a fixed order
  - one task owns every socket (lesson 8 by construction). The set is compared by a hash of
    everything ListEntities/DeviceInfo carry; it must be unchanged for 3 s before clients are
    dropped (an interview adds clusters one by one: one reload, not five)
  - an IAS sensor's main entity is listed only once its zone type is known, so a contact
    sensor never appears first as "Alarm" and then changes identity
- [x] ESPHome native API on TCP 6053, **Noise encryption mandatory** (no plaintext).
      Key generated by the board the first time the setting is turned on (or by
      `flash.sh --ha`, stored in `.esp/secrets/` and written to `prov`); shown
      in the UI for pasting into HA, regenerable
  - `Noise_NNpsk0_25519_ChaChaPoly_SHA256` written from the spec (`ha_noise.c`, ~150 lines):
    X25519 and ChaCha20-Poly1305 from `components/hubcrypto` — microlink's refc X25519 and
    its PSA AEAD wrappers moved there from `tailscale/`, so both Noise implementations share
    them (user: "there is already chacha in this codebase") — SHA-256/HMAC from PSA
  - API version reported 1.19 (ESPHome 2026.10.2); DeviceCapabilitiesRequest (149, sent by
    clients ≥ 1.15) answered with an empty response; AuthenticationRequest ignored (clients
    don't wait for it); unknown messages ignored; subscriptions to logs / HA states /
    services accepted and not served
  - verified: connect + handshake 0.49 s over the tailnet; wrong key →
    `InvalidEncryptionKeyAPIError` ("Handshake MAC failure"); plaintext client →
    `RequiresEncryptionAPIError` ("Bad indicator byte"). 200 s connected with keepalive 15 s:
    27 state messages (initial set + uptime/signal once a minute)
- [x] mDNS `_esphomelib._tcp` so HA discovers the hub automatically on the LAN.
      Over the tailnet (HA elsewhere) mDNS doesn't cross: add it in HA by
      MagicDNS name, `zigbee-hub.<tailnet>.ts.net:6053`. In tailnet-only access mode
      the API accepts only tailnet connections (same check as the web server) and
      nothing is advertised
  - built: service added when the server starts and on every mDNS (re)start
    (`ha_mdns_announce`), TXT as ESPHome (`mac`, `version`, `api_encryption`, …).
    **Auto discovery cannot be tested yet**: there is no Home Assistant on the LAN, and the
    hub is in tailnet-only mode (mDNS off)
  - [x] tailnet-only: `web_fd_allowed()` (= `access_lan_open() || access_fd_via_tailnet()`)
    right after accept(). Verified: from the LAN IP → reset, logged "refused: tailnet-only
    access"; over the tailnet → connects
- [x] **Sub-devices** (HA/ESPHome 2025.7+): hub = main device, each Zigbee device a sub-device
  - the protocol's `DeviceInfo` has only id, name and area: **no manufacturer or model per
    sub-device**. Name only; no areas (rooms: not doing). Field numbers taken from
    `api.proto` 2026.10.2 (they match the reference's table); state messages carry
    `device_id` too (HA keys states by device id + key)
  - verified: Door, Keys, "Script keys-alarm" listed as sub-devices, entities attached
- [x] Capability → entity mapping (same capabilities as the UI uses):
      sensors → sensor with device_class, IAS zone → binary_sensor,
      battery/LQI/last seen → diagnostic entities. On/Off → a switch (2026-11-17, Phase 3);
      lights get light entities when the first one comes
  - from the server clusters (`zb_snapshot`): IAS → "Contact" (`opening`) / "Motion" /
    "Smoke" / "Water leak" / "Carbon monoxide" / "Vibration" + "Tamper", "Battery low";
    Power Config → "Battery" %, "Battery voltage" (disabled by default); Temperature,
    Humidity, Occupancy, On/Off ("Power", a switch),
    Electrical Measurement ("Power draw" W, "Voltage", "Current"), Metering ("Energy" kWh,
    total_increasing); every device: "Online" (connectivity),
    "Signal" dBm (RSSI: the registry has no LQI; disabled by default, Claude's choice as ZHA
    and Zigbee2MQTT do for signal/LQI: diagnostic, noisy history), "Last seen" (text
    sensor, class `timestamp`, ISO UTC; made once per frame so it doesn't wobble)
  - since 2026-11-18 (Phase 3): a select "Power on behavior" for On/Off devices, and per device
    the user can hide any of these and add own entities from any attribute
  - offline device → its values unknown (Online / Last seen still reported)
  - verified: both contact sensors with 8 entities each, states right (Door closed, Keys
    open, battery 100 % / 3.0 V), with aioesphomeapi and in HA
  - [x] a live door change reaching HA (2026-11-15, the user tapping the key on Keys, a
    state-change listener inside HA): 8 open/close changes in strict alternation, taps
    0.2–0.5 s apart all delivered, in the same second as the hub's log; `keys-alarm` reacted
    to the same taps at the same time. "Last seen" filled on the first frame, then each new
    second (it stays unknown until a device sends a frame after the hub's boot)
- [x] Hub entities: permit-join button (pairing works from HA too),
      Zigbee channel, device count, Wi-Fi RSSI, uptime
  - plus "Pairing" (binary, network open). Wi-Fi signal and uptime refreshed once a minute
    (no ±1 dBm history spam). Verified: button → pairing open (120 s) 0.09 s later, closed
    again from the UI API
- [x] **The hub is a motion sensor itself** (user, 2026-11-08): Wi-Fi motion sensing
      (`components/motion`, Phase 5b) as a `binary_sensor`, device_class `motion` (Moving = on);
      "no signal" (Wi-Fi down, no frames) = `missing_state`, shown as unknown, never as "not
      moving". A sub-device of its own, "Motion sensor" (user, 2026-11-15: it's a device), with
      one unnamed entity so HA shows the device name (in the user's HA
      `binary_sensor.sensore_di_movimento`)
  - [x] moving ↔ not moving seen in HA (2026-11-15, the user walking and stopping): off → on →
    off → on → off → on within a minute, as they moved
- [x] Wire-format safety: every length off the socket bounded before use
      (reference had a pre-auth overflow on the hello frame — lesson 9)
  - frame length checked before buffering (handshake ≤ 128, data ≤ 4096), inner message
    length ≤ decrypted size, protobuf reader bounds every varint/length. Verified pre-auth:
    `01 FF FF` + 300 bytes → "Bad handshake packet len", closed; 200 random bytes → "Bad
    indicator byte", closed; empty hello + 128-byte handshake → server hello, "Handshake MAC
    failure", closed. Hub stayed up
- [x] Entity table in PSRAM (reference: 54 KB, moving it freed half the internal heap)
  - everything of the server (two entity models of 384 (448 since 2026-11-18), states, 3
    clients' buffers, inputs) is one PSRAM block: 279 KB (measured with 384). Internal: the task's stack only (5 KB; it must be internal
    because a switch command saves the script list to flash; high-water 2.5 KB with that
    path and a handshake included)
- [x] The web UI is unchanged by the integration (devices, enrollment, network, status);
      it gains the Settings → Home Assistant card (on/off, key + copy, new key, how to add
      it, connection state). Its API is verified (on/off/new key from curl)
  - [x] the card itself, and the motion sensor card moved to Devices: looked at in a browser by
    the user (2026-11-15)
- [x] When the setting is off, the ESPHome API code costs no runtime RAM (server
      task and entity table only allocated when it's on). Measured: off 70.5 KB internal
      free / on 64.2 KB (6 KB stack + sockets); PSRAM +279 KB on. A tiny event queue
      (8 entries, PSRAM) stays after the first time it's on
- [x] **The hub's UI inside Home Assistant** (2026-11-17, for networks that reach HA but not the
      tailnet): local HA app `local_zigbee_hub` (`ha_app/`, installed in
      `/mnt/data/supervisor/apps/local/zigbee_hub` on the HAOS VM), Alpine 3.24 + nginx 1.30.6
      (1.30.7 since app 1.2.1: Docker's cached `apk add` layer had kept 1.30.6, so `BUILD_VERSION`
      is now part of that step and every version bump reinstalls the packages; the Supervisor rejected `build.yaml`'s `alpine:3.24` and used HA's base image: since app 1.2.3 no
      `build.yaml`, the Dockerfile's `alpine:3.25` applies)
      reverse proxy to the hub's tailnet IP on Ingress port 8099 (`allow 172.30.32.2; deny all`),
      shown as a sidebar panel ("Zigbee Hub", `mdi:zigbee`, `panel_admin: false`).
  - UI (`index.html`, `app.js`) switched to relative paths (`style.css`, `app.js`, `cm.js`,
    `favicon.svg`, `api/…`, and `new URL('ws', location.href)` for the WebSocket) so it works
    both at `/` and under `/api/hassio_ingress/<token>/`; `Content-Security-Policy` in
    `web_server.c` changed from `frame-ancestors 'none'` to `frame-ancestors 'self'` so the
    same-origin HA Ingress iframe can frame it
  - **Header limit**: `esp_http_server`'s `CONFIG_HTTPD_MAX_REQ_HDR_LEN` is 1024 B; browser
    requests through HA Ingress carry Authentik + `ingress_session` cookies, `User-Agent`, `Sec-*`
    and Supervisor's `X-Remote-User-*` / `X-Ingress-Path` headers and hit `431 Header fields are
    too long`. Fixed in `ha_app/run.sh`: `proxy_pass_request_headers off`, forwarding only
    the headers the hub uses (`Host`, `If-None-Match`, `X-Hub`, `hub_session` cookie if present,
    `Content-Type`, `Content-Length`, and WebSocket upgrade headers)
  - verified: direct HTTP + WebSocket over the tailnet (`200` on all assets and APIs, `zb` +
    `status` pushes on `/ws`) and visually in the Home Assistant sidebar panel by the user
    (2026-11-17)

### Phase 7 — Hardening (soak test done; the rest not started)
Heap low-water mark under full load, Zigbee network backup/restore, factory reset: listed under
Still to do.
- [x] **Soak test, full stack: 43.4 h** (2026-11-15 22:08 → 2026-11-17 17:34 UTC, ended by an
      update), the firmware of 2026-11-15 (HA outgoing connection): Zigbee (Door, Keys), Wi-Fi
      on ch 36, Tailscale, Home Assistant connected, the keys-alarm script running. From the
      hub's `sample` lines (every 5 min): 0 disconnects, 0 NO_AP_FOUND, 0 failovers, 0 driver
      restarts; internal heap 65 KB free / lowest 26 KB from the first sample to the last,
      PSRAM 7303 → 7298 KB (no leak). Warnings: 382 Tailscale "DISCO ping / CallMeMaybe from
      unknown peer" (a tailnet peer not in our netmap, in bursts), 37 web send errors + 39
      "ctrl socket queue full" in the 3 min after the boot (a stale browser tab reconnecting),
      one Tailscale control-connection drop (reconnected), one DERP write timeout

## Internal RAM

**Policy (user, 2026-11-04): reclaim only when a phase actually needs it** — the
hardware is there to be used. No pre-emptive audits or cuts. Every phase still
records free and lowest internal heap in its verification notes, so a shortage is
seen coming.

Where it stands (2026-11-18, everything on, HA connected): **58 KB free, lowest 20.9 KB** (the
lowest is early in boot). Each phase's cost is in its notes; the big steps: Zigbee ~40 KB,
Tailscale ~17 KB, Wi-Fi CSI (lowest 30 → 14.7 KB until lever 2), the HA API ~6 KB (its 5 KB
stack is internal only because a switch command saves the script list to flash: handing that
write to `auto_io` would let it move to PSRAM). Pulled so far: lever 2 (static RX buffers
16 → 8), lever 3 (mbedTLS in PSRAM), lever 4 for microlink's four tasks, the Phase 4 watchers,
the Lua engine (160 KB stack) and the OTA download task.

Levers, roughly cheapest first — pull only what's needed:
1. Wi-Fi code out of IRAM (`CONFIG_ESP_WIFI_IRAM_OPT`, `_RX_IRAM_OPT`,
   `_SLP_IRAM_OPT` = n; the boot log shows all three on). On the C5, IRAM code and
   heap share the same 320 KB. Costs Wi-Fi throughput we don't need. Est. tens of KB
2. Fewer static Wi-Fi RX buffers (`CONFIG_ESP_WIFI_STATIC_RX_BUFFER_NUM`, ~1.7 KB each).
   Pulled 2026-11-08: 16 → 8
3. mbedTLS allocations in PSRAM (`CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC`). IDF's warning
   about PSRAM on rev v1.0 only matters with flash encryption, which we don't use —
   anyone with the board can read the flash anyway. Biggest win for Tailscale
4. Task stacks in PSRAM (`CONFIG_FREERTOS_TASK_CREATE_ALLOW_EXT_MEM` +
   `xTaskCreateWithCaps`) — only for tasks that never write flash/NVS (audit each)
5. Measure first when a lever is needed: per-task stack high-water marks,
   `heap_caps_print_heap_info`, `idf.py size-components`

## Lessons carried over from the reference repo

All measured there on the same chip; re-verify, don't assume.

1. **Coex before the first association** (`esp_coex_wifi_i154_enable()`).
2. **Avoid DFS 5 GHz channels**; 36–48 are fine.
3. **authmode threshold is a floor**, and the enum isn't ordered by strength. Use WPA2.
4. **The C5 periodically loses its AP** (reason 201 NO_AP_FOUND at −50 dBm); a
   watchdog that recovers it is a mitigation. Never reset the watchdog from the
   event it watches. (Unlike the reference, our final reboot waits for a safe moment.)
5. **Wi-Fi scan results on the C5 are unreliable** — don't build features on scans.
   (Also: an all-zero `wifi_scan_config_t` is an *empty* scan; pass `NULL` for a full one.)
6. **Internal RAM is the bottleneck, PSRAM sits idle.** Route cJSON to PSRAM
   (`cJSON_InitHooks`), put big tables in PSRAM. Find candidates with
   `riscv32-esp-elf-nm --print-size --size-sort`. Not for ISR or cache-disabled access.
7. **The heap low-water mark happens early in boot**, not at steady state; measure there.
8. **A socket is closed by the task that reads it** — never `close()` from another
   task while one sits in `recv()` (crashed lwIP there).
9. **Bound every length read off the wire** (reference had a pre-auth overflow
   from an unchecked 16-bit length).
10. **`sdkconfig.defaults` changes don't apply** to an existing `sdkconfig`. Delete
    `sdkconfig` + `build/` and check `build/config/sdkconfig.h`.
11. **Zigbee calls from other tasks need the Zigbee lock**; don't do file I/O
    while holding it.
12. **`esp_log_level_set("wifi", ...)` hides the diagnostics** — go VERBOSE when
    Wi-Fi misbehaves.

## Decisions (user; 2026-11-04 unless dated)

An index; the reasons are in the phases.
- **Tailscale = [microlink](https://github.com/CamM2325/microlink)**, our fork, free to modernise (Phase 4)
- **"Scanning" = discovery, not QR**: put the battery in a random cheap reed sensor and the hub
  finds it; no camera, no install codes (Phase 3)
- **HA entities are additive** (2026-11-08): scripts never hide devices (Phase 6)
- **Lua** for automations; editor **CodeMirror 6**, prebuilt and committed (no Node in the
  firmware build), its own styles never overridden (Phase 5)
- **Light/dark** follows the system; a header toggle overrides it (2026-11-08)
- **GPIO pins are claimed only while a script loads**, so conflicts show at Save; Secrets and
  GPIO live on the Automations page (2026-11-07)
- **Commanding Zigbee devices** from scripts, Home Assistant and the UI; last command wins (2026-11-17)
- **No last-known clock in NVS**: cron waits for SNTP after a power-off (2026-11-07)
- **Router**: DFS tested first; it measured fine (Phase 1)
- **Tailnet-only access** without a password (Phase 4, "Access mode")
- **The hub's UI proxied through Home Assistant needs no password** (2026-11-17): whoever can
  open HA may control the hub
- **No Zigbee Green Power** (2026-11-18), documented in README
- **Names in the firmware are English** (2026-11-18), also what Home Assistant shows as is
  (select options); the user renames entities in HA. Italian only for what's built in HA itself
- **Where the key is** comes from Home Assistant (a Find Hub tracker), never guessed by the hub;
  unknown always counts as "not confirmed away" (2026-11-22, Phase 5c)

## Conventions

- C, `snake_case`, statics prefixed `s_`, every `esp_err_t` checked
- One component per concern; components talk through their public headers (calls, and
  callbacks that only copy and return, e.g. `zb_add_event_cb`), not globals. No event bus:
  few fixed consumers, and a bus would cost a queue, a task and internal RAM (2026-11-15)
- Lengths from the network are bounded before use
- Each phase's verification evidence (log excerpt, numbers) goes into this file
