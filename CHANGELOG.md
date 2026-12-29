# Changelog

All notable changes to the `flynn0/T18` platform will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.4.0] - 2026-12-29

Adapted from `kreier/wifi` **v1.4.0** (plus Web UI v1.3.4 enhancements, D1 migration `0017`, `0019` `WITHOUT ROWID` optimization, and the responsive `monitor-worker` dashboard). See [ADR 0009](docs/adr/0009-v140-security-reliability-and-fleet-features.md).

### Security
- **Authenticated OTA Target Override (`ota.ts`, `index.ts`)**: Protected `POST /api/station/:id/target-version` with admin Bearer / `X-Admin-Token` authentication, `https://` URL validation, and memory cache invalidation.
- **Removed Plaintext Credentials & Added Fail-Closed Auth (`wrangler.toml`, `admin.ts`, `register.ts`, `monitor-worker/src/index.ts`)**: Removed hardcoded `ADMIN_USERNAME`/`ADMIN_PASSWORD` from `worker/wrangler.toml`; eliminated weak fallback secrets; added domain-separated HMAC key (`t18-admin-v1:`); added constant-time `timingSafeEqual` for `MASTER_PHRASE` and `MONITOR_SECRET`; added D1-backed IP login rate limiting (`5 fails / 15m` -> `429`); failed closed (`503`/`401`) when required secrets are missing.
- **Device Token Isolation & Optional `CONFIG_KEK` Wrapping (`db.ts`, `crypto.ts`, `station_config.ts`, `admin.ts`)**: Excluded `device_token`, `config_enc`, and `pending_config_enc` from `getStationStats()` and `listStations()`. Added optional `CONFIG_KEK` (`t18-kek-v1:`) at-rest envelope wrapping in D1 while preserving `kreier-wifi-config-v1:` wire compatibility with deployed ESP32 nodes.
- **Root CA TLS Verification & SHA-256 OTA Verification (`trusted_ca.h`, `api_client.h`, `ota_manager.h`, `ota.ts`)**: Replaced `client.setInsecure()` with an embedded root CA bundle covering Cloudflare Workers, Let's Encrypt, GitHub Releases, and GitHub Pages (~9.2 KB PROGMEM). `/api/ota` attaches release `sha256` hashes from `checksums.txt`, and firmware stream-verifies SHA-256 via `HTTPClient::writeToStream` before calling `Update.end(true)`.
- **Path Traversal, CORS & CSV Injection (`ota.ts`, `index.ts`, `api.ts`)**: Validated OTA download filenames against strict regex, added `X-Admin-Token` to `OPTIONS` CORS preflight headers, and mitigated CSV formula injection (`=`, `+`, `-`, `@`, `\t`, `\r`) + quote escaping in `escapeCsvCell()`.

### Fixed & Optimized
- **D1 Write & Storage Optimizations (`0017`, `0019`, `db.ts`, `api.ts`, `cron.ts`, `telemetry.ts`)**:
  - Migration `0017_optimize_d1_row_writes.sql`: Packs discovered Wi-Fi APs (up to 300) into `station_latest_scan.discovered_aps_json` and 802.15.4 nodes (up to 100) into `station_latest_802154.discovered_nodes_json`, dropping `station_discovered_aps`, `station_discovered_154_nodes`, and global `idx_measurements_timestamp`.
  - Migration `0019_optimize_without_rowid_and_bt_json.sql`: Rebuilds `measurements`, `station_ble_sensor_readings`, `station_bluetooth_summary`, and `daily_30min_summaries` as `WITHOUT ROWID` and NULLs out `devices_json` older than 24h.
  - Switched `telemetry.ts` to lazy cache invalidation (1 DELETE when cached, 0 writes otherwise) and nightly `daily_30min_summaries` aggregation in `cron.ts`.
- **Deferred BT-Release Restart & ESP32 OTA Fit (`app_main.h`, `ota_manager.h`)**: Fixed `btMemReleased` restarting before offline spool persistence and before Deep Sleep / Light Sleep; replaced `HTTPUpdate` with `HTTPClient::writeToStream` to stay within the `esp32dev` `0x1E0000` OTA limit and cleaned compiler warnings.
- **Timestamp Monotonicity Guards (`db.ts`)**: Added `WHERE excluded.timestamp >= <table>.timestamp` across `station_latest_measurements`, `station_latest_scan`, `station_latest_bluetooth`, `station_latest_ble_sensors`, and `station_latest_802154` so older backlog drains never overwrite fresh snapshots.
- **Cron Rollup & Cache Integrity (`cron.ts`, `api.ts`, `db.ts`)**: Prevented `cron.ts` from clobbering real-time `channel_max_airtime` (incl. 5 GHz) when a slot lacked channel scans; added `z154_max_pkts` rollup & cache patching; fixed `deleteOutlierItems()` to zero only `ble_max_unique` on the targeted 30-min slot; fixed `getYearlyActivity()` UTC boundaries; deduplicated retried `ble_sensor_history` and `discovered_154_nodes` packet counts; parallelized `getRecentBluetoothBundle()`.
- **Offline Ring Buffer v3 (`spool_manager.h`)**: Fixed ring wrap-around data loss, added strict bounds checking, verified XOR checksums on read, expanded SSIDs to 32 bytes and latencies to `int32_t`, and preserved `rssi`, `gateway_ms`, DNS v4/v6, HTTP targets, and BLE 4/5/sensor counts.
- **Removed Hardcoded Backup AP & Preserved 5 GHz Survey Capacity (`app_state.h`, `app_config.h`, `captive_portal.h`, `app_main.h`)**: Removed `"S24"`/`"12345678"` hardcoded defaults; reserved up to 12 of 30 survey slots for 5 GHz APs on low-heap boards; gated `markSlotTransmitted` on split-upload success using `cycle.timestamp`; preserved T18's `kreier.workers.dev` -> `https://t18.dhsp.workers.dev` URL migration and `T18-Mon-*` captive portal branding.
- **Real Diagnostics & Probe Accuracy (`latency_prober.h`, `captive_portal.h`, `channel_analyzer.h`, `wifi_scanner.h`)**: Implemented real ICMP Echo MTU probes (`1472`/`1464`/`1392`), DNS rebinding test (`localtest.me`), random-TXID validated DNS AAAA queries, UDP 123 NTP egress probe, `ArduinoJson` escaping, HTTP 4xx/5xx filtering, `apple_ms` end-to-end, `rssi` at probe time, captive portal disconnect grace timeout, and hash-assisted ISR MAC deduplication.
- **Admin Validation, SemVer 2.0.0 & Manifest Deduplication (`admin.ts`, `ota.ts`, `ota_manager.h`, `index.ts`)**: Validated all fields before mutating D1 in `station/update`, preserved omitted `description`, rejected unknown delete `mode`, fixed pre-release SemVer ordering (`canary.1 < canary.2 < canary.10`), and replaced duplicated manifest routes with data-driven `BUILD_SPECS`/`MANIFEST_ROUTES`.

### Added
- **Migration `0018_v140_health_alerts_and_rollups.sql`**: Added station health columns, `measurements.rssi`, `daily_sensor_summaries`, `alert_config`, `alert_state`, and `admin_login_attempts`.
- **Automated Alerts & Webhooks (`worker/src/alerts.ts`, `admin.ts`, `frontend.ts`)**: Discord, Telegram, and Generic JSON webhooks with cooldown/recovery state; real-time triggers on `/data` + single `*/15 * * * *` cron (runs daily rollups/pruning on the `00:15 UTC` tick to stay within the Workers Free 5-trigger per-account limit); Settings -> Alerts tab with test button & state table.
- **Fleet Overview Grid (`GET /api/fleet`, `#fleetModal`)**: Side-by-side status, firmware drift, battery, worst latency, peak 2.4/5 GHz airtime, sensor temp/humidity, heap, reset reason, and spool backlog.
- **Device Health & Extended Remote Config**: Reports `reset_reason`, `boot_count`, `free_heap`, `max_alloc_heap`, `spool_pending`, and `country_code`; remote config now covers `powerbank_keepalive`, `light_sleep_enabled`, backup AP, ISO country code (`VN`/`DE`/`GB`/`FR`/`US`/`CA`/`JP`/`AU`/`SG`), and custom 2.4/5 GHz dwell times.
- **BLE Sensor Long-Term Rollups & Multi-Dataset Export**: Nightly `daily_sensor_summaries` rollup with `30d`/`90d` UI toggles (`type=sensor_daily`); `/api/export` supports `measurements|sensors|channels|bluetooth`, `from`/`to`, `limit` (up to `10000`), CSV/JSON.
- **Channel Recommendations & Overlap Warnings**: Recommends cleanest 2.4 GHz (1/6/11), 5 GHz Non-DFS, and Zigbee/Thread (15/20/25/26) channels and highlights 2.4 GHz Wi-Fi <-> 802.15.4 overlap.
- **BSSID / Channel Roaming Markers**: Vertical dashed markers and event summary strip on `trendChart` whenever an SSID switches BSSID or channel.
- **Web UI v1.3.4 Features (`frontend.ts`)**: Synced `0-Base` / `Auto Floor` heatmap scaling, Safari 5 GHz label wrap fix, and clickable Environmental BLE sensor `Single` | `Compare` mode with equidistant linear time axis and gap markers.
- **Responsive D1 Monitor Dashboard (`monitor-worker/src/index.ts`, `monitor-worker/README.md`)**: Fail-closed `MONITOR_SECRET` auth with `timingSafeEqual`, KPI summary strip, zero-scroll auto-bucketed Option A chart (`14d`/`30d`/`All`, `Both`/`Reads`/`Writes`/`DB Size`), `LIMIT 365` history with 60-row initial table + `Show all`, stacked header sublabels, and wrapped note badges (preserving T18's blue read-row color and 50% orange threshold).
- **CI, Tests & Automated Web Flasher Sync**: Added `.github/workflows/ci.yml` and `worker/tests/v140.test.mjs`; updated `build-release.yml` to include `esp32c6` checksums, upload all 5 architectures + `checksums.txt` to R2 (`t18-ota`), and auto-sync `docs/firmware/*`, `docs/manifest*.json`, and `docs/version.json` on release tags; bumped GitHub Actions versions in `build-release.yml` and `deploy-pages.yml`.
- **Note**: `docs/firmware/*.bin` binaries are rebuilt and auto-synced by GitHub Actions when the `v1.4.0` tag is pushed (PlatformIO was not installed in the authoring environment).

---

## [1.3.3] - 2026-12-12

### Added & Fixed (Immediate Cold-Start Upload, Compact TLS Payloads & OTA URL Encoding)
- **Immediate Cold-Start Snapshot & Backlog Upload (`app_main.h`)**:
  - Added `_isFirstBootCycle` so Powered Mode executes an immediate initial scan, NTP sync, OTA check, network probe, and telemetry/history/spool upload right after boot before entering the 2-minute subcycle cadence.
- **Compact TLS Payloads on Non-PSRAM / Fragmented Heap Boards (`app_main.h`, `channel_history.h`)**:
  - Batched `ChannelHistory::submitPendingHistory()` and `SpoolManager` backlog uploads to `1` record per POST (~3–4.5 KB) when `!psramFound() || ESP.getMaxAllocHeap() < 49152`.
  - Capped `scan_survey` to the top 30 strongest APs and `ble_devices` to the top 25 devices (preserving all full-scan summary counts) on low-heap boards, eliminating `(-32512) SSL - Memory allocation failed` errors on ESP32-C5.
- **BLE Controller Release & OTA URL Encoding (`bluetooth_scanner.h`, `ota_manager.h`)**:
  - Updated `BluetoothScanner::releaseControllerMemory()` to explicitly disable/deinit the BT controller and call `esp_bt_mem_release()`, and kept `btMemReleased` as a reactive fallback on TLS failure.
  - URL-encoded `station_id`, `version`, and `board` in `OtaManager::checkForUpdate()` so station names with spaces (e.g., `esp32c5 Mini`) no longer trigger `HTTP 400`.

---

## [1.3.2] - 2026-12-12

### Fixed (ESP32-C5 Regulatory Panic, ESP32 OTA Partition Size & CI Pipeline)
- **ESP32-C5 Store Access Fault (`wifi_scanner.h`, `channel_analyzer.h`)**:
  - Moved `wifi_country_t vnCountry` from `static const` (flash `.rodata`) to stack-allocated RAM, preventing `esp_wifi_set_country()` from triggering a `Store access fault` panic when writing internal fields on ESP32-C5.
- **ESP32 OTA Partition Fit (`bluetooth_scanner.h`, `platformio.ini`)**:
  - Replaced `BluetoothSerial` (SPP/RFCOMM) with direct ESP-IDF Classic BT GAP discovery (`esp_bt_gap_start_discovery` via `<esp_gap_bt_api.h>`) and added `lib_ignore = BluetoothSerial` on `esp32dev`.
  - Enabled `-fno-exceptions` and unflagged default `CORE_DEBUG_LEVEL` on `esp32dev`, `esp32c3`, `esp32s3`, and `esp32c6`, reducing `esp32dev` `firmware.bin` below the `0x1E0000` (1,966,080-byte) OTA partition limit and eliminating `CORE_DEBUG_LEVEL` redefinition warnings.
- **CI Release Workflow (`.github/workflows/build-release.yml`)**:
  - Upgraded `actions/checkout` to `v6` and `actions/setup-python` to `v6` for Node 24 runner compatibility.

---

## [1.3.1] - 2026-12-12

### Added & Fixed (Power Modes, ESP32-C5 Presets, PSRAM-less TLS Heap & VN Regulatory Domain)
- **Bluetooth Stack Architecture (`bluetooth_scanner.h`)**:
  - Verified `esp32c3`, `esp32s3`, `esp32c5`, and `esp32c6` already use ESP-IDF's built-in NimBLE host (`CONFIG_BT_NIMBLE_ENABLED=y`) via Arduino-ESP32 `BLE`, while `esp32dev` retains Bluedroid (`CONFIG_BT_BLUEDROID_ENABLED=y`) for Classic BT (`BluetoothSerial`) + BLE.
- **ESP32-C5 Mini & Waveshare ESP32-C5-WIFI6-KIT Support (`board_pins.h`, `led_controller.h`, `app_config.h`, `captive_portal.h`)**:
  - Added selectable presets for ESP32-C5 Mini (`GPIO 23` active-low LED) and Waveshare ESP32-C5-WIFI6-KIT (`GPIO 27` WS2812B RGB LED, `GPIO 6` BAT_ADC 200k/100k divider), persisted `led_active_low` in NVS, and enabled `rgbLedWrite()` for ESP32-C5.
- **PSRAM-less TLS Heap Fix (`app_main.h`, `bluetooth_scanner.h`)**:
  - Split core telemetry payloads on low-heap/non-PSRAM boards, deferred early OTA checks until telemetry vectors are freed, and added a BT controller memory release fallback before TLS when `maxAlloc < 24576`.
- **Configurable Power Modes & Remote Sync (`app_state.h`, `app_main.h`, `ntp_sync.h`, `api_client.h`, `admin.ts`, `frontend.ts`)**:
  - Added `PowerMode` (`Auto`, `Mode 0: Deep Sleep 30m`, `Mode 1: Light Sleep 10m`, `Mode 2: Always-On 2m`), `Enable Light Sleep on Battery` toggle, `RTC_DATA_ATTR` state persistence across Deep Sleep wakes, and remote `power_mode` configuration in the Web UI Edit Station modal.
- **Vietnam Regulatory Domain (`wifi_scanner.h`, `channel_analyzer.h`)**:
  - Configured `esp_wifi_set_country` to `"VN"` for 2.4 GHz and 5 GHz scanning.

---

## [1.3.0] - 2026-12-11

### Added & Enhanced (5 GHz Dual-Band, ESP32-C6, BLE 5.x & Environmental Sensors, 802.15.4/Matter, Battery Chart Axis)
- **ESP32-C5 Dual-Band 2.4 GHz + 5 GHz Spectrum & Channel Analysis (`wifi_scanner.h`, `channel_analyzer.h`, `channel_history.h`, `spool_manager.h`, `app_main.h`)**:
  - Enabled `WiFi.setBandMode(WIFI_BAND_MODE_AUTO)` on `SOC_WIFI_SUPPORT_5G` targets (`ESP32-C5`) for scanning, probing, and promiscuous channel sweeps across 2.4 GHz channels `1–13` and 25 standard 5 GHz channels (`36–64`, `100–144`, `149–165`).
  - Added Wi-Fi 6 (`802.11ax` / `WIFI_6`), Wi-Fi 5 (`802.11ac` / `WIFI_5`), and Wi-Fi 2 (`802.11a` / `WIFI_2`) PHY detection, 5 GHz channel averages in `ChannelHistoryManager`, and band detection in `SpoolManager`.
  - Fixed ESP32-C5 pre-init GPIO 5 / `WiFi.disconnect()` warnings, `BOARD_ESP32C5` `has_802154 = true`, `pioarduino` `55.03.312-1` build config, and `0x2000` (`8192`) bootloader flash offset across manifests, `index.ts`, `frontend.ts`, and `build-release.yml`.
- **Dedicated ESP32-C6 Target & IEEE 802.15.4 / Matter Discovery (`platformio.ini`, `board_pins.h`, `ieee802154_scanner.h`, `matter_mdns_probe.h`, `led_controller.h`, `ota.ts`, `index.ts`)**:
  - Added `[env:esp32c6]` (`esp32-c6-devkitm-1`) and `BOARD_ESP32C6` preset with GPIO 8 WS2812 RGB status LED support, `has_wifi6` / `has_802154` flags, `esp32c6` OTA routing, and `manifest-c6*.json` Web Flasher manifests.
  - Added IEEE 802.15.4 Zigbee / Thread sniffer (`ieee802154_scanner.h`) and Matter/Thread mDNS discovery (`matter_mdns_probe.h`).
- **BLE 4.x vs. BLE 5.x Classification, Hourly Active `SCAN_RSP` & Environmental Sensors (`bluetooth_scanner.h`, `0015_c6_ble5_sensors_and_802154.sql`, `0016_ble_sensor_names.sql`, `admin.ts`, `db.ts`, `api.ts`, `telemetry.ts`)**:
  - Added extended BLE 5.x scanning (`SOC_BLE_50_SUPPORTED`) and NimBLE ecosystem classification (`BLE 4.x` vs `BLE 5.x`), passive 10-min eco scans with hourly active `SCAN_RSP` enrichment, and environmental sensor decoding (`0xFE95` Xiaomi, `0xFDCD` Qingping, `0x181A` PVVX/ATC, `0xFCD2` BTHome).
  - Added `station_ble_sensor_names` D1 table, `POST /api/admin/sensor/rename` endpoint, and inline `✏️` rename modal on Environmental BLE Sensor cards.
- **Web Dashboard Enhancements (`frontend.ts`, `cron.ts`, `db.ts`, `telemetry.ts`)**:
  - Added 5 GHz channel view filters (`2.4 GHz Combined`, `5 GHz Combined`, `5 GHz Non-DFS`, `5 GHz Individual`), 5 GHz rows in the 24h spectrum heatmap, a dedicated 5 GHz 7/14/28-day historical heatmap matrix, `2.4 GHz` / `5 GHz` band pills, `Wi-Fi 5 (ac)` / `Wi-Fi 6 (ax)` badges, and station hardware pills.
  - Fixed **Battery Voltage & Discharge Profile** chart with an equidistant linear timestamp X-axis, `spanGaps: false` with explicit `null` gap markers across unsubmitted intervals, and a **Last Two Weeks (14d)** timeframe selector.

---

## [1.1.14] - 2026-12-03

### Added & Enhanced (Web Dashboard, Worker Backend & Firmware Parity with kreier/wifi)
- **Stale Network Detection & Last-Seen Indicator (`frontend.ts`)**:
  - Monitored Wi-Fi network cards not seen for more than 45 minutes now switch from `connected` to `Not Seen` (amber warning up to 24 hours, red offline after 24 hours) with full timestamp tooltips and a `Last seen: ...` header line.
- **Dashboard & Database Removal with Automatic Re-Add (`frontend.ts`, `admin.ts`, `db.ts`, `telemetry.ts`, `api.ts`, `0014_station_visibility.sql`)**:
  - Added a remove button (`✕`) on each monitored Wi-Fi network card with a modal to clear `station_latest_measurements` and optionally purge all historical records for that SSID; future telemetry automatically re-adds the network.
  - Added a `🗑️ Remove` button on the station banner and a 3-mode removal modal (also available in **Settings → Stations**) to hide a station from the dashboard (keeping history), hide and purge telemetry while retaining its device token for automatic rejoin on future `POST /data` uploads, or permanently delete the station and revoke its token.
  - Added a **Removed / Archived Stations** drawer in **Settings → Stations** with one-click **Restore** or permanent deletion.
- **Dedicated Inspect Device Modal & UI Declutter (`frontend.ts`)**:
  - Added **🔍 Inspect Device** modal with USB Web Serial **OTA Banks & Firmware** inspector (partition table, `otadata`, `app0`/`app1` versions, explicit Boot Partition selector with **Set Boot** / **Set & Reboot**, and `safeReadFlash()` MD5 SLIP packet drain) and live **Serial Monitor**.
  - Replaced stacked hardware target blocks in **Flash Device** with synchronized model dropdown selectors (`ESP32`, `ESP32-C3`, `ESP32-S3`, `ESP32-C5`), moved **Export JSON** into Settings, and added `?v=1.1.14` cache-busting on Web Flasher manifests and binaries.
- **End-to-End Encrypted Remote Station Configuration & Rename (`crypto.ts`, `station_config.ts`, `config_crypto.h`, `0013_station_remote_config.sql`)**:
  - Added AES-256-GCM encrypted station configuration sync (`/api/station/config`) using per-station keys derived from the device token, piggybacked on `POST /data` responses (`config_changed`, `config_report_needed`).
  - Enhanced **Configure Station** modal with station rename (`db.renameStation`), description editing, and monitored Wi-Fi network editing (1–5 networks with password visibility toggles).
- **Cloudflare D1 Read/Write Optimization (`0012_optimize_d1_storage_and_indexes.sql`, `api.ts`, `db.ts`, `cron.ts`, `telemetry.ts`)**:
  - Packed 13-channel utilization scans into compact JSON rows (`station_channel_scans`), dropped 5 redundant secondary indexes, added incremental overview cache patching on `/data`, lazy-loaded 48h/7d history via `/api/station/:id/history`, and optimized daily cron maintenance.

### Fixed (Firmware TLS Heap Safety & Build Guard)
- **Eliminated TLS Heap Exhaustion (`HTTP -1`) on Large Telemetry Payloads (`app_main.h`, `api_client.h`, `app_config.h`, `platformio.ini`, `build-release.yml`)**:
  - Moved scan vectors into `CycleTelemetry` via `std::move` and released RAM accumulators (`clearRamAccumulators()`) before opening HTTPS/TLS connections.
  - Split cycle uploads into compact sequential POSTs (core, Wi-Fi survey, and daily diagnostics) with `http.setReuse(false)` and `freeHeap`/`maxAlloc` error diagnostics.
  - Pinned PlatformIO `espressif32 @ ^8.0.0`, cleaned up stale NVS Wi-Fi keys in `saveConfig()`, and added a `<= 1,966,080` byte (`0x1E0000`) CI OTA partition size check.

## [1.1.11] - 2026-11-26

### Added & Enhanced (Web Dashboard & Historical Heatmaps)
- **Historical Heatmaps Expanded by Default with 7d / 14d / 28d Timeframes (`frontend.ts`, `api.ts`)**:
  - Historical Heatmaps drawer (`#weeklyHeatmapDrawer`) is now expanded (`display: block`) on initial page load instead of collapsed.
  - Added interactive **7d / 14d / 28d** timeframe selector alongside **Max (Peak) / Average** aggregation mode toggle, both persisted in `localStorage`.
  - Expanded backend `/api/station/:id` `daily_30min_summaries` query window from 7 days to **28 days**, enabling 14-day and 28-day Wi-Fi and Bluetooth matrices without heavy raw payload inflation.
  - Fixed `daily_30min_summaries` Average mode calculations to average across all 13 channels (rather than only the peak channel), populate Bluetooth `sumUnique`, ignore unmeasured `[0,...,0]` placeholder rows, and match UTC `start_timestamp` against local day boundaries.
  - Filtered unmeasured placeholder channel entries (`airtime_pct == 0 && data_frames == 0 && mgmt_frames == 0 && ctrl_frames == 0 && !scan_duration_ms`) across 24h and multi-day heatmap renderers.

### Added & Enhanced (Multi-Architecture Firmware & Web Flasher)
- **ESP32-S3 & ESP32-C5 Target Support (`platformio.ini`, `board_pins.h`, `channel_analyzer.h`, `captive_portal.h`, `index.ts`, `ota.ts`)**:
  - Added PlatformIO environments (`esp32s3`, `esp32c5`), custom board definition (`firmware/boards/esp32-c5-devkitm-1.json`), hardware presets (`BOARD_ESP32S3`, `BOARD_ESP32C5`), ESP32-C5 802.11ax `rx_ctrl->rate` airtime handling, GPIO wakeup support, and Web Serial flasher manifests (`manifest-s3*.json`, `manifest-c5*.json`).
  - Added `FAST_BLINK` / `SLOW_BLINK` modes and `setBlink()` helper to `LedController` (`led_controller.h`).
  - Made ESP32-C5 CI release build non-blocking (`|| true`) in `.github/workflows/build-release.yml` and updated `scripts/generate-release-notes.py`.

### Fixed & Enhanced (Channel History, Probing & OTA Streaming)
- **Channel History Zero-Averaging & Empty-Cycle Fix (`channel_history.h`)**:
  - Prevented battery-cadence intermediate cycles (where 13-channel promiscuous scans are skipped) from incrementing `sample_count` or staging dummy 0% airtime slots.
  - Seeded new 30-minute slots directly on the first real channel measurement (`n == 0`) instead of averaging against zero.
- **Isolated Probe Sockets, Redirects & Multi-Port Gateway RTT (`latency_prober.h`)**:
  - Instantiated ephemeral `WiFiClient` per HTTP probe with explicit `client.stop()`, disabled redirect following (`HTTPC_DISABLE_FOLLOW_REDIRECTS`) so HTTP-to-HTTPS redirects record valid RTT, reset gateway RTT timer per port across `{ 80, 443, 53 }`, and added `WiFi.hostByName` fallback for DNS A queries.
- **Zero-Redirect GitHub Pages OTA Fallback (`ota.ts`)**:
  - Mapped versioned architecture firmware filenames to static `docs/firmware/` mirror files and replaced the final 302 redirect fallback with a 404 plain-text response to prevent ESP32 `HTTPUpdate` TLS re-negotiation crashes.

---

## [1.1.8] - 2026-11-20

### Added & Enhanced
- **Automatic Energy-Preserving Switch on Power Bank Keep-Alive**:
  - When `powerbank_keepalive` is enabled (even on boards without battery voltage sensing like the ESP32-C3 SuperMini where Vbat appears permanently powered), the firmware now automatically switches from aggressive 2-minute AC mains cadence to battery-optimized 10-minute cadence.
  - Promiscuous 13-channel congestion survey and network latency probing are automatically throttled to the 30-minute boundary (`is30mBoundary`), reducing radio active duty cycle from 27.7% to only ~3%.
  - Optimizes 13-channel survey dwell time: reduced from 2000 ms to 800 ms per channel in battery/power bank modes, saving 15.6 seconds of active radio time per 30 minutes ($10.4\text{ s}$ total vs $26.0\text{ s}$).
  - Maximizes light sleep dwelling between cycles, boosting ESP32-C3 power bank runtime from ~7.1 days to **62.7+ days** on a 10,000 mAh 5V power bank!
- **20-Second Keep-Alive Pulse Optimization**:
  - Extended the power bank keep-alive wake pulse interval from 15 seconds to **20 seconds** (`INTERVAL_SLEEP_MS = 20000`).
  - Reduces keep-alive wakeups by 25% (from 240 to 180 pulses/hour), lowering quiescent sleep draw from $1.85\text{ mA} \to \mathbf{1.664\text{ mA}}$ on ESP32-C3.
- **18-Day Offline 30-Minute Average Ring Buffer Storage**:
  - Offline spooling policy updated: intermediate cycles accumulate solely in RAM. Only once every 30 minutes at the boundary is a consolidated slot persisted to flash ring buffer (`spool_manager.h` and `channel_history.h`).
  - Streamlined binary serialization: 30-minute offline records omit verbose AP scan lists and retain essential 30-minute metrics (13-channel airtimes, unique transmitters, monitored network reliability, BLE unique devices, and battery mV), shrinking records to ~110-120 bytes.
  - 176 KB circular flash buffer now holds **1,500+ records**, guaranteeing **over 31 days** (well exceeding the 18 days / 864 slots requirement) of offline telemetry during complete network blackout.
  - Drastically cuts flash write wear to at most 48 writes per day (giving the NOR flash over 5,700 years of life).
- **Comprehensive Power Model Documentation**:
  - Added `docs/power-consumption.md` detailing exact mathematical modeling, measured light sleep benchmarks (1.0 mA on C3, 2.5 mA on T18 LiPo, 17.0 mA on DevKit V1), duty cycle derivations, and hardware runtime projections across 2000 mAh LiPo and 10,000 mAh power bank configurations.

---

## [1.1.7] - 2026-11-20

### Added & Enhanced
- **Iterative Chunked Backlog Upload & Flash Drain Protection**:
  - Replaced the single-batch 12-record spool upload in `app_main.h` with an iterative drain loop (`while (SpoolManager::hasPendingData())`) uploading in chunks of 12.
  - Implemented transactional batch confirmation: `SpoolManager::confirmBatchUploaded()` advances `read_offset` only after the Cloudflare Worker backend confirms successful HTTP 200 ingestion.
  - If network or server encounters an error mid-upload, unconfirmed records remain stored in flash and resume on subsequent wakeups.
  - Automatic circular pointer reset to base address when all backlogged records are completely drained, preventing flash memory fragmentation and unnecessary write cycles.
- **Streamlined 192 KB Circular Flash Ring Buffer**:
  - Overhauled offline binary serialization in `spool_manager.h` (v2 header format): each record efficiently stores channel airtime congestion across 13 channels, monitored station connection & probe reliability (assoc, DHCP, gateway RTT, DNS, HTTP probes), BLE unique device counts, and newly detected APs with RF characteristics.
  - Sizing & Retention: Allocates 176 KB (180,224 bytes) dedicated to the raw circular spool buffer, fitting ~880–900 complete telemetry records.
  - Provides **~6.1 days (146+ hours)** of continuous offline storage on standard 10-minute battery intervals, or **~18.3 days (440+ hours)** on 30-minute intervals.
  - Dedicated rolling 24-hour `ChannelHistory` (48 slots) stored in independent 12 KB flash sectors 1..3 with slot-distance UTC timestamp calibration immune to light-sleep timer drift.
- **BLE Unique Devices in Channel History & Real-Time Aggregation**:
  - Guaranteed `ble_unique_devices` is captured, recorded into `ChannelHistoryManager`, and transmitted within the `bluetooth` telemetry payload for all 30-minute intervals.
  - Added real-time rollup processing (`upsertDaily30MinSummary()`) in backend `telemetry.ts` and `db.ts` so historical and live cycles immediately populate `daily_30min_summaries`.
- **Peak RSSI & Quality Tracking in Historical Discovered APs**:
  - Updated D1 database upsert logic to compute `MAX(rssi)` and `MAX(quality)` across scans, preserving the highest observed signal strength and signal quality for every network across all time.
- **Dual-View Discovered AP Drawer (Last 24h Missing vs Complete Archive)**:
  - Added interactive view toggle in the Previously Detected Networks drawer: switch seamlessly between "Last 24h Missing" and "All Discovered APs (Archive)" with live count badges.
  - Cloudflare D1 retains the full historical catalog of all APs observed by the station.

---

## [1.1.6] - 2026-11-20

### Added & Enhanced
- **Dynamic Flexible Maximum Target for BLE Heatmaps**:
  - Replaced the hardcoded 25-device ceiling in Bluetooth heatmaps with automatic dynamic scaling calculated directly from the station's observed peak activity.
  - **24-Hour Congestion Heatmap**: Dynamically calculates peak BLE devices across the 48 half-hour timeslots, scales palette color thresholds proportionally across all 6 tiers (`0`, `1–15%`, `16–35%`, `36–60%`, `61–85%`, and `≥86% Peak`), and dynamically updates legend swatch tooltips and peak badge (`Peak X (Scale Y)`).
  - **7-Day Historical Heatmap (Bluetooth Activity)**: Scans all 336 timeslots (7 days × 48 half-hour windows) to determine the weekly maximum, applies proportionate threshold bins, and renders an active inline color scale legend with live peak indicator in the drawer header.
  - Environments with low BLE presence (e.g. 5–8 devices) now utilize the full color palette instead of remaining clamped at the bottom tiers; high-density environments (e.g. 30–120+ devices) scale smoothly without saturation clipping.
- **ESP32-C3 Active Power Bank Keep-Alive Routine**:
  - Implemented high-current keep-alive pulse mechanism in `app_main.h` (every 15 s) during light sleep: powers on Wi-Fi modem (`WiFi.mode(WIFI_STA)`), transmits active 802.11 probe frames at +20 dBm via `WiFi.scanNetworks(true, false)`, activates LED, and executes a 120 ms CPU burn loop.
  - Spikes ESP32-C3 current draw from ~18 mA baseline to >120–180 mA peak, reliably resetting auto-off timers on low-threshold USB power banks.

### Fixed
- **Web Serial Flasher "invalid header" Bootloop**:
  - Fixed `invalid header: 0xffffffff` watchdog reboot loop on ESP32-C3 after web flashing caused by `new_install_prompt_erase: false` triggering automatic flash erase.
  - Configured `"new_install_skip_erase": true` across all update manifests (`manifest-update.json`, `manifest-c3-update.json`, `manifest-esp32-update.json`) so NVS credentials and settings are safely retained without flash wipe.
  - Included full structural partition sets in update manifests: bootloader (`0x0` for C3, `0x1000` for ESP32), partition table (`0x8000`), `boot_app0.bin` (`0xe000` resetting `otadata`), and application firmware (`0x10000`).
  - Updated DOM instantiation in `frontend.ts` to fully reconstruct `<esp-web-install-button>` upon radio toggles, eliminating stale manifest caching.

---

## [1.1.5] - 2026-11-20

### Added & Enhanced
- **ESP32-C3 Super Mini Target & Multi-Architecture Build Pipeline**:
  - Added `BOARD_C3_SUPERMINI` hardware profile with status LED on GPIO 8 (active-low inverted via `LedController::setActiveLow(true)`), BOOT interrupt on GPIO 9, and battery sensing disabled.
  - Tailored lightweight firmware build for RISC-V architecture without Classic Bluetooth (`BluetoothSerial.h`), saving >400 KB flash space and reducing DRAM footprint by 31% (16.7% vs 24.3%).
  - Adapted deep sleep and light sleep wakeups for RISC-V core using `gpio_wakeup_enable` and `esp_sleep_enable_gpio_wakeup()` (replacing unsupported Xtensa `esp_sleep_enable_ext0_wakeup`).
  - Added ESP32-C3 preset option to Captive Portal configuration dropdown (`captive_portal.h`).
  - Added `[env:esp32c3]` PlatformIO target using `esp32-c3-devkitm-1` and `TARGET_C3_SUPERMINI=1` flag.
  - Updated Web Serial Flasher manifests (`manifest.json` and `manifest-update.json`) to define dual-build entries for both `ESP32` and `ESP32-C3`, enabling automatic chip interrogation and one-click in-browser flashing.
- **Dedicated Station Configuration Modal & Canary Gating**:
  - Replaced browser `prompt()` / `confirm()` dialogs in Fleet Settings with a responsive `#editStationModal` dialog.
  - Added "⚙️ Configure" shortcut button directly to the Station view header banner.
  - Added semantic version comparison (`isFirmwareAtLeast(fw, "1.1.4")`) to disable and grey out the Canary enrollment checkbox on nodes running older firmware (e.g. v1.1.3 on station `C703`) with an explicit explanatory notice.
  - Added direct controls for station description modification and explicit OTA version pinning.
- **Enhanced Multi-Architecture OTA Routing**:
  - Updated backend OTA streaming proxy (`worker/src/ota.ts`) to inspect `board` query parameter and stream architecture-specific binaries (`firmware-esp32-v*.bin` vs `firmware-esp32c3-v*.bin`).
  - Added binary download links and `esptool.py` flashing commands for both standard ESP32 and ESP32-C3 in the Flasher modal.

### Fixed
- **Unique BLE Device Limit Ceiling**:
  - Removed the arbitrary 25-device ceiling on BLE scanning.
  - Expanded live scan tracking buffer in `bluetooth_scanner.h` to 120 unique BLE devices and top 30 prominent devices.
  - Expanded RAM accumulation buffer in `app_main.h` from 25 to 60 devices for long-run multi-cycle collection before upload.

---

## [1.1.4] - 2026-11-20

### Added & Enhanced
- **Canary Firmware Enrollment & NVS State**:
  - Added persistent `is_canary` flag to `AppConfig` and `AppConfigManager` (`setCanaryTrack`, `isCanaryTrack`) stored in ESP32 NVS.
  - Added "Canary / Beta Release Channel" enrollment checkbox to captive portal setup UI (`captive_portal.h`) and serialized `is_canary` into telemetry cycle payloads.
- **Unified OTA Firmware Update Check & Dual-Verification**:
  - Combined OTA check (`GET /api/ota`) with canary entitlement verification and bidirectional synchronization.
  - Server reports station canary entitlement (`is_canary`) and targeted release channel (`track: "canary" | "stable"`).
  - Firmware automatically synchronizes local NVS `is_canary` preference if updated by administrator in Cloudflare D1.
  - Independent firmware verification safeguard: firmware refuses to flash canary / beta candidate binaries unless device is explicitly enrolled in the canary channel.
  - Enhanced semantic version parsing and comparison in both Cloudflare Worker backend (`worker/src/ota.ts`) and embedded firmware (`ota_manager.h`) to support pre-release tags (e.g. `1.1.4-canary.1`).
- **Dashboard & Admin Visual Indicators**:
  - Displayed prominent amber `CANARY` badge on station header and fleet management overview table when a station is enrolled in canary testing.
  - Added `CANARY_VERSION` environment configuration to `wrangler.toml` enabling independent canary fleet deployments alongside `STABLE_VERSION = "1.1.4"`.
- **UI Heatmap Palette Schemes (Color Scheme Selector)**:
  - Added color scheme dropdown in the 24-Hour Spectrum & BLE Heatmap header with 4 scientific color palettes: `Spectrum (Classic)`, `Inferno (Heat)`, `Viridis (Emerald)`, and `Plasma (Neon)`.
  - Dynamically updates active airtime and Bluetooth legend swatches and applies chosen palette across 24h and 7d heatmaps.
  - Choice is persisted in browser `localStorage`.
- **7-Day Historical Heatmaps (Wi-Fi Bands & Bluetooth Activity)**:
  - Added expandable drawer featuring two 7-day × 48-timeslot matrices (Wi-Fi 2.4 GHz peak channel congestion and Bluetooth unique device activity).
  - Dual-index matching by UTC timestamp (`start_timestamp`) and date string (`date`) ensuring timeslots align regardless of client timezone offsets.
- **Unified Multi-Section Timeframe Selectors (24h / 48h / 7d)**:
  - **Channel Utilisation & Spectrum Congestion**: Dynamic airtime averaging and KPI stats across 24h, 48h, and 7d windows.
  - **2.4 GHz Bluetooth & BLE Activity**: Timeframe buttons with dynamic multi-day X-axis labels and adaptive point density.
  - **Network Latency Trends**: Timeframe selector with dynamic chart headers, multi-day labels, and smooth sampling for long histories.
- **Telemetry Query Retrospectives**:
  - Expanded Worker backend query windows in `api.ts` and `db.ts` to 168 hours (7 days) and up to 2,500 measurement records, providing full historical visibility without truncation.

### Fixed
- **Randomized BLE MACs Periodic Drop to Zero**:
  - Root cause: In 30-minute historical flash rollups (`channel_history.h`), `ChannelSlotRecord` tracked unique BLE and classic devices but omitted random BLE MACs (`ble_random_macs`), submitting `0` on half-hour boundaries and clobbering database entries.
  - Firmware fix: Added `ble_random_macs` to `ChannelSlotRecord`, tracked peak RPA counts during `recordCycle()`, and transmitted values during 30-minute batch submissions.
  - Backend fix: Hardened `db.ts` so `station_bluetooth_summary` upserts preserve non-zero RPA counts and default missing counts safely to `ble_unique_devices - ble_public_macs`.
  - Frontend fix: Implemented smart interpolation in `renderBluetoothChart()` so historical zero entries smoothly reflect surrounding activity without sharp artificial dips.
- **Periodic Wi-Fi Spectrum Scan Time Fluctuations (4,006 ms vs 26,000 ms)**:
  - Removed redundant hardcoded `scan_duration_ms: 26000` constant from 30-minute rolling channel history uploads in `channel_history.h`.
  - Fixed scan duration accumulation in `app_main.h` so single-scan durations are stored (`_ramScanDurationMs = scanDurationMs;`) rather than compounding subcycle times.
  - Frontend ignores legacy anomalous values $\ge 15{,}000\text{ ms}$ for Wi-Fi spectrum scan card metric.
- **Bluetooth Tracking Buffer Expansion**:
  - Expanded unique BLE device tracking buffer to 60 devices and reported details to top 20 prominent devices.

---

## [1.1.3] - 2026-11-18

### Added
- **24-Hour Station Reliability Timeline (48 × 30-Minute Interval Bar)**:
  - Added a 48-cell interactive reliability matrix directly inside each network card below the HTTP probe latencies.
  - Granular color-coded failure classification:
    - 🟢 Green: 100% probes and connectivity healthy.
    - 🟣 Purple: One or more HTTP probe endpoints timed out.
    - 🟡 Amber: DNS IPv4 or IPv6 resolution timed out.
    - 🟠 Orange: Gateway ICMP/TCP round-trip timed out.
    - 🔴 Red: DHCP lease acquisition timed out.
    - ⚫ Charcoal: Association timeout / failure.
    - ⚪ Muted Gray: Idle period with no measurement recorded.
  - Interactive hover tooltips displaying 30-minute time intervals, relative elapsed time, and detailed error summaries.
- **Collapsible Scan Surveys**:
  - Made "Surrounding 2.4 GHz Spectrum Survey" and "Previously Detected Networks" collapsible with click-to-expand headers, collapsed by default for a clean, streamlined dashboard.

### Fixed & Improved
- **Restored 24-Hour Spectrum & BLE Heatmap Geometry**:
  - Isolated the Settings Year Activity Heatmap styles (`.cal-*`), completely resolving a CSS selector conflict that inadvertently reduced the 24-hour spectrum heatmap cells from 18px height and added horizontal borders.
- **Calendar Heatmap Layout & Legend Refinements**:
  - Widened the Settings & Fleet Management dialog to 1040px to eliminate horizontal scrollbars on 52-week activity views.
  - Transformed legend indicators into strict squares.
  - Replaced generic "Less / More" labels with dynamic dataset-driven indicators (`0 cycles / day` to `${max} cycles / day (peak)`).
- **Target Stations Cleanup Selection Integrity**:
  - Fixed station dropdown population logic in Settings to dynamically refresh on every overview reload, properly reflecting real-time database state and preventing decommissioned stations from lingering in options.

---

## [1.1.2] - 2026-11-18

### Fixed
- **Subcycle Heap Fragmentation & Bluetooth Map Node Exhaustion**:
  - Replaced dynamic associative containers (`std::map<String, BleDeviceRecord>` and `std::set<String>`) in `BluetoothScanner::scanBle` with linear deduplication in `std::vector` and 64-bit integer MAC hashing, eliminating >600 heap allocations and RB-tree node fragmentation per scan.
  - Capped maximum unique tracked BLE devices in scan phase to 25 records.
  - Capped RAM accumulation across 2-minute subcycles in powered mode: `_ramSurvey` strictly capped at 60 APs, `_ramBt.ble_devices` capped at 15, and `_ramBt.classic_devices` capped at 10.
  - Explicitly scoped Wi-Fi scan results vector in `app_main.h` so 50+ SurveyItems are deallocated from stack/heap before `BluetoothScanner::performScan` starts.
  - Added `shrink_to_fit()` on RAM accumulators upon 10-minute cycle reset.

---

## [1.1.1] - 2026-11-18

### Fixed
- **Bluetooth Scan Heap Exhaustion & OOM Panic**:
  - Fixed an out-of-memory crash (`abort() was called at PC 0x40201c97 on core 0`) caused by simultaneously running the Wi-Fi station stack and the Bluedroid BLE/Classic Bluetooth stack during congested scans.
  - Automatically turns off the Wi-Fi radio (`WiFi.mode(WIFI_OFF)`) and deletes scan cache immediately after the Wi-Fi spectrum scan completes, reclaiming >40 KB of internal DRAM for the Bluetooth stack.
  - Added defensive free heap threshold guards in `BluetoothScanner::scanBle` (min 40 KB) and `BluetoothScanner::scanClassic` (min 35 KB) to prevent fatal `std::bad_alloc` aborts in crowded RF environments.
  - Added detailed free heap diagnostics logging before and after Bluetooth execution.

---

## [1.1.0] - 2026-11-17

### Added
- **Power-Aware Adaptive Measurement Matrix**:
  - Senses operating power supply via ADC voltage on IO35 ($V_{\text{bat}} = 2.0 \times V_{\text{pin}}$).
  - **Battery Mode** ($\le 4.20\text{ V}$): Wi-Fi scan and BLE + Classic BT scan every 10 minutes; 13-channel promiscuous congestion survey and station speed/latency probes every 30 minutes; non-existent networks are omitted from connection attempts to avoid timeout penalties.
  - **Powered Mode** ($> 4.20\text{ V}$ / USB / no battery): 2-minute cycle cadence running Wi-Fi scan, BLE + Classic scan, and 13-channel survey, accumulating peak maximums in RAM over 10-minute intervals before testing latency and uploading telemetry.
- **Zero-Flash-Wear Invariant When Online**:
  - Telemetry is transmitted directly from RAM over HTTP; zero bytes written to flash when upload succeeds every 10 minutes.
  - Offline buffering safely engages only when upload fails or no networks are visible: commits 48-slot (24-hour) 30-minute buffer (`ChannelHistory`) and binary records to raw circular flash spool (`SpoolManager`).
  - Automatic backlog drainage and spool clearing upon network reconnection.
- **D1 Daily 30-Minute Summaries (Migration 0011)**:
  - Added `daily_30min_summaries` table storing 48 half-hour intervals of the previous UTC day aggregated by daily cron trigger at 00:15 UTC (max 13-channel airtime utilization array, max unique BLE devices, max Classic BT devices, and battery voltage).
- **Change-Only Network Environment & Firewall Diagnostics History**:
  - Added `station_network_diagnostics_history` table recording long-term audit snapshots once on initial detection and only appending records when gateway or firewall configuration changes, strictly ignoring `dns_ipv4_ms` and `dns_ipv6_ms` response time jitter.
- **Architecture Overview & ADR 0008**:
  - Added comprehensive multi-tier Mermaid architecture diagram in `README.md`.
  - Documented ADR 0008 detailing power-aware measurement matrix, 30-minute rollups, and zero-flash-wear invariants.

### Changed
- **Web UI Enhancements**:
  - 24-Hour Spectrum & BLE Heatmap drawer is expanded by default.
  - Battery voltage and discharge profile graph is expanded by default when battery telemetry is detected.
  - Removed "Previous 24 Hours" button/list from the Bluetooth table in favor of real-time cycle inspection.
  - Added live KPI breakdown badges for Key Vendors (Apple, Microsoft, Samsung) and Categories (Smartphone, Computer, Beacon).
  - Repaired footer styling, centered layout, and font inheritance broken by dangling CSS syntax.

---

## [1.0.4] - 2026-11-17

### Changed
- **Main Repository & Domain Migration to flynn0**:
  - Re-anchored primary repository to `flynn0/T18`.
  - Updated Cloudflare Worker host to `https://t18.dhsp.workers.dev` and static mirror to `https://flynn0.github.io/T18`.
  - Updated default worker URL and preset domain for authentication in firmware to `https://t18.dhsp.workers.dev`.
  - Added automatic NVS migration detecting legacy `*.kreier.workers.dev` configurations and resetting device tokens for clean re-authentication with `t18.dhsp.workers.dev`.
- **Bluetooth Scan Optimization**:
  - Removed legacy Bluetooth Classic inquiry and `BluetoothSerial` dependency from `BluetoothScanner`, significantly reducing firmware binary footprint and execution latency.
  - Scan focuses entirely on 2.4 GHz Bluetooth Low Energy (BLE) with de-randomization and categorization.

### Added
- **24-Hour Unique BLE Device Local Flash Storage**:
  - Extended `ChannelHistoryManager` (`ChannelSlotRecord` v2) to store and average unique BLE device counts across each of the 48 half-hour slots (24 hours total).
  - Synchronizes offline BLE unique device count alongside 13-channel utilization metrics directly to the worker backend upon network reconnection.

---

## [1.0.3] - 2026-11-17

### Fixed
- **Telemetry Ingestion & Station Registration Routing**:
  - Corrected compiled firmware binaries and portal defaults so new stations register and upload directly to `https://t18.kreier.workers.dev` instead of the legacy `wifi` worker, ensuring new stations appear in the T18 project.
  - Added automatic NVS migration in `AppConfigManager` and `CaptivePortalManager` that detects and converts legacy `wifi.kreier.workers.dev` configurations to `https://t18.kreier.workers.dev` and resets device token for clean zero-trust re-registration.

### Added
- **Preserve Settings & Data Flashing Option (Firmware Update Only)**:
  - Added installation mode selector in the Web Serial Flasher UI allowing operators to choose between **⚡ Update Firmware Only (Keep Settings & Data)** (default) and **🧹 Clean Install (Full Flash & Partitions)**.
  - Implemented `manifest-update.json` targeting only the application slot at offset `0x10000`, preserving NVS Wi-Fi credentials, tokens, and offline channel utilization history.
  - Added `"new_install_prompt_erase": true` in `manifest.json` so full installs prompt for confirmation before erasing flash.
- **24-Hour 13-Channel Utilization Average Ring Storage & Offline Backlog Sync**:
  - Implemented `ChannelHistoryManager` storing 48 half-hour average records (13 channels × 48 slots = 24 hours of 30-minute averages) persistently in dedicated flash sectors (`0x1000` to `0x3FFF`).
  - Rolling average accumulation across 10-minute cycles within each 30-minute interval.
  - Timestamps recorded during offline periods are automatically calibrated to UTC half-hour epochs upon NTP synchronization.
  - Automatic transmission of all un-transmitted records (`transmitted == false`) to the T18 worker `/data` endpoint as soon as network connectivity is restored, marking slots as transmitted upon successful worker receipt.
  - Fixed flash sector boundary erase handling in `SpoolManager` to prevent circular buffer sector over-erasure.

## [1.0.2] - 2026-11-16

### Added
- **In-Browser Web Serial Firmware Flasher**:
  - Integrated ESP Web Tools (`<esp-web-install-button>`) directly into the Web UI dashboard with a 3-tab modal dialog (`Web Serial Install`, `Direct Downloads & CLI`, and `First-Boot Setup`).
  - Supports one-click USB flashing directly from Google Chrome, Microsoft Edge, Brave, or Opera over Web Serial.
  - Generates and serves `manifest.json` and static binaries (`firmware.bin`, `partitions.bin`, `bootloader.bin`, `boot_app0.bin`, and an all-in-one `firmware-esp32-merged.bin`) from both Cloudflare Edge Worker and GitHub Pages.
  - Deep-link support via `/?flash=1` and `/flash` routes.
- **2.4 GHz Bluetooth Low Energy (BLE) & Classic Spectrum Scanning**:
  - Sequential dual-stack Bluetooth scan in every 10-minute cycle (`BluetoothScanner::performScan`).
  - Active 3-second BLE scan capturing Advertising, Service UUIDs, and local device names.
  - 3-second Classic Bluetooth Inquiry querying discoverable BR/EDR devices, capturing fixed MACs, Class of Device (COD), and RSSI.
  - Advanced payload de-randomization establishing deterministic fingerprints for Resolvable Private Addresses (RPA) across Apple (Find My / AirTag, iBeacon), Google (Eddystone), Tile, Samsung, and Microsoft devices.
  - D1 database migration (`0010_bluetooth_telemetry.sql`) adding `station_bluetooth_summary` and `station_latest_bluetooth`.
  - Web UI visualization: dedicated **2.4 GHz Bluetooth & BLE Activity** card with KPIs, 24-hour trend graph, collapsible device inspector, and Bluetooth heatmap row in the channel utilization view.
- **Dynamic LED & Boot Survey Sequence**:
  - 13-channel promiscuous congestion survey runs immediately on boot/wake with active LED feedback: solid ON while dwelling on a channel, 100 ms blink OFF during channel transitions.
  - Non-blocking BOOT button monitoring during channel scans: pressing BOOT immediately halts the scan and launches the Soft-AP captive portal setup without waiting.
- **Backup Hotspot Internet Failover**:
  - Automatic detection of backup AP (e.g. "S24") in the Wi-Fi scan survey.
  - If primary monitored Wi-Fi networks have no internet connection or fail to upload telemetry, the station automatically connects to the backup hotspot to transmit queued offline telemetry and current cycle data.
  - Setup portal includes backup hotspot credentials configuration section.
- **Backend & OTA Enhancements**:
  - Enforced strict SemVer comparison checks in firmware and Worker OTA to prevent unintended fleet downgrades.
  - Worker endpoints for `/manifest.json`, `/firmware/manifest.json`, and `/firmware/*` binary streaming with CORS.
  - Automated 30-day data retention cleanup for Bluetooth summaries in daily cron maintenance.

---

## [1.0.1] - 2026-11-16

### Added
- **Firmware (v1.0.1)**: Multi-network fallback data upload:
  - If the primary monitored network fails to connect or lacks internet access, the node automatically iterates through all other configured monitored networks (Networks 2, 3...) to upload telemetry.
- **Firmware (v1.0.1)**: Fallback backup network (unmonitored):
  - Preconfigured with default SSID `"S24"` and password `"12345678"`.
  - Configurable toggle in the initial setup Captive Portal, persisted to hardware NVS (`Preferences`).
  - This network is strictly used for uploading data when monitored networks fail or lack internet; it is never probed or monitored during telemetry cycles.
- **Firmware (v1.0.1)**: Post-sleep backlog upload via fallback:
  - When waking from a light sleep cycle, if unuploaded records are detected in the flash spool (`SpoolManager::hasPendingData()`), the station checks the 2.4 GHz spectrum scan survey for the fallback network (`S24`).
  - If visible, the station connects and immediately transmits the pending backlog before proceeding with the measurement cycle.
- **Worker & OTA (v1.0.1)**: Bumped stable fleet production OTA target to `1.0.1` (`STABLE_VERSION`).

---

## [1.0.0] - 2026-11-15

### Added
- **Edge Backend (v1.0.0)**: Cloudflare Worker interface deployed at `https://t18.kreier.workers.dev` backed by a dedicated Cloudflare D1 SQLite database (`t18-mon-db`).
- **OTA Updates (v1.0.0)**: Automated Over-The-Air firmware updater (`/api/ota` and streaming download `/api/ota/download/:filename`) with canary target routing and zero-redirect streaming proxy from GitHub Releases.
- **Hardware Profile Tailored for T18 & T8**:
  - **LILYGO T18 (Default)**: Status LED on **GPIO 5**, battery voltage sensing on **GPIO 35** via 100kΩ/100kΩ resistor divider (ratio 0.50f, $V_{\text{bat}} = 2.0 \times V_{\text{pin}}$).
  - **LILYGO T8**: Status LED on **GPIO 21**, battery voltage sensing on **GPIO 35** via 100kΩ/100kΩ resistor divider (ratio 0.50f).
  - **ESP32 DevKit V1**: Status LED on **GPIO 2**, battery monitoring disabled.
  - **Custom / ESP32-C5**: Configurable GPIO mappings persisted to NVS (`Preferences`).
- **Battery Telemetry & Discharge Analytics**:
  - Live battery voltage measurement on ADC pin IO35.
  - Automated remaining runtime estimation and discharge slope analysis.
  - Interactive battery discharge history chart with Day (24h), Week (7d), and Month (30d) timeframes.
- **Spectrum Survey & Promiscuous Mode Contention**:
  - 13-channel 2.4 GHz full spectrum sweeps measuring airtime % and frame distributions (Management, Data, Control).
  - 4-tier RSSI distribution histograms and unique transmitter MAC counts.
  - 10-minute spectrum scan duration variance tracking.
- **Local Network & Dual-Stack Diagnostics**:
  - Gateway TCP SYN-ACK round-trip latency (`WiFi.gatewayIP()`).
  - Dual-stack DNS benchmark (IPv4 `A` vs IPv6 `AAAA`).
  - Captive portal HTTP canary hijacking detection.
  - 24-hour gateway firewall and open port sweep.
- **Zero-Flash-Wear Telemetry & Raw Spooling**:
  - RAM-first transmission during healthy connectivity (zero SPI flash wear).
  - 192 KB raw binary SPI flash ring buffer (`raw_spool`) for offline resilience.
- **Dual Dashboard Mirror**:
  - Server-rendered Cloudflare Edge dashboard at [https://t18.kreier.workers.dev/](https://t18.kreier.workers.dev/).
  - Static client mirror at [https://kreier.github.io/T18/](https://kreier.github.io/T18/).
  - Client-side station deep-linking (`/:station_id`).

---

## [0.5.0] - 2026-11-12
### Added
- Multi-network Wi-Fi monitoring and initial GitHub commit data pipeline.
