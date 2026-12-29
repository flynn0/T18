# ADR 0009: v1.4.0 Security Hardening, D1 Optimizations, and Fleet Operations

- **Status**: Accepted
- **Date**: 2026-12-29
- **Context**: Ported from upstream `kreier/wifi` **v1.4.0** (along with Web UI `v1.3.4`, D1 migration `0017`, `0019` `WITHOUT ROWID` rebuilds, and the responsive `d1-monitor` dashboard) to bring `flynn0/T18` to parity while preserving all T18 endpoints, branding, and deployed-node wire compatibility.

## Decision

1. **Fail-Closed Security & Verified Firmware Updates**
   - Protected `POST /api/station/:id/target-version` behind admin authentication (`verifyAdminToken()`), `https://` URL validation, and memory cache invalidation.
   - Removed plaintext `ADMIN_USERNAME`/`ADMIN_PASSWORD` from `worker/wrangler.toml`, eliminated weak fallback secrets, enforced fail-closed checks (`503`/`401`) across `admin.ts`, `register.ts`, and `monitor-worker`, and used domain-separated HMAC keys (`t18-admin-v1:`).
   - Isolated `device_token`, `config_enc`, and `pending_config_enc` from admin overview queries, and added optional `CONFIG_KEK` (`t18-kek-v1:`) at-rest wrapping while preserving `kreier-wifi-config-v1:` wire compatibility with deployed ESP32 devices.
   - Added D1-backed login rate limiting (`admin_login_attempts`, 5 fails / 15m -> `429`) and constant-time comparisons (`timingSafeEqual`).
   - Embedded root CA bundle (`firmware/include/trusted_ca.h`, ~9.2 KB PROGMEM) covering Cloudflare Workers, Let's Encrypt, GitHub Releases, and GitHub Pages, plus streaming SHA-256 verification via `HTTPClient::writeToStream` before activating an OTA slot (`ota_manager.h`, fitting within `esp32dev`'s `0x1E0000` partition limit).

2. **D1 Row-Write Reduction, Monotonicity & Offline Ring Buffer Integrity**
   - Applied migrations `0017_optimize_d1_row_writes.sql` (JSON-packed discovered APs and 802.15.4 nodes; dropped global `idx_measurements_timestamp`) and `0019_optimize_without_rowid_and_bt_json.sql` (`WITHOUT ROWID` rebuilds for `measurements`, `station_ble_sensor_readings`, `station_bluetooth_summary`, `daily_30min_summaries`; NULLs BT `devices_json` older than 24h).
   - Switched `telemetry.ts` to lazy cache invalidation (1 DELETE when cached, 0 writes otherwise) and moved `daily_30min_summaries` aggregation to nightly `cron.ts` with conditional `channel_max_airtime` merge and `z154_max_pkts` rollups.
   - Guarded all `station_latest_*` upserts with `WHERE excluded.timestamp >= <table>.timestamp`.
   - Upgraded `SpoolManager` to circular binary schema `v3` with wrap-around safety, bounds checking, XOR checksum validation, 32-byte SSIDs, and `int32_t` latencies.
   - Fixed `btMemReleased` restart ordering in `app_main.h` so offline persistence runs before any restart and Deep Sleep skips rebooting.

3. **Fleet Observability, Alerting, Rollups & Responsive D1 Monitor**
   - Applied migration `0018_v140_health_alerts_and_rollups.sql` adding station health columns, `measurements.rssi`, `daily_sensor_summaries`, `alert_config`, `alert_state`, and `admin_login_attempts`.
   - Uses a single `*/15 * * * *` cron trigger (staying within the Workers Free 5-trigger per-account limit) to run lightweight offline/recovery alert checks (`worker/src/alerts.ts`: Discord, Telegram, Generic JSON) every 15m and daily rollups/pruning on the `00:15 UTC` tick.
   - Added `GET /api/fleet`, Settings -> Alerts, Channel Recommendations + 2.4 GHz <-> 802.15.4 overlap warnings, BSSID/channel roaming markers, `30d`/`90d` BLE sensor rollups, Auto-Floor heatmaps, BLE sensor Compare mode, full remote config parity, and CSV-injection-safe multi-dataset exports.
   - Upgraded `monitor-worker` (`d1-monitor.dhsp.workers.dev`) with fail-closed `MONITOR_SECRET`, KPI summary strip, zero-scroll auto-bucketed Option A chart, stacked table sublabels, wrapped note badges, and `LIMIT 365` history while preserving T18's blue read-row color and 50% orange threshold.

4. **CI & Automated Web Flasher Sync**
   - Added `.github/workflows/ci.yml` and `worker/tests/v140.test.mjs`.
   - Updated `build-release.yml` to include `esp32c6` checksums, upload all 5 architectures + `checksums.txt` to R2 (`t18-ota`), and auto-sync `docs/firmware/*`, `docs/manifest*.json`, and `docs/version.json` on release tags.

## Consequences

- Existing deployed `v1.1.12`–`v1.3.3` nodes continue functioning unchanged because wire formats (`kreier-wifi-config-v1:`) remain backward-compatible.
- Before deploying production `t18` and `d1-monitor`, operators must apply D1 migrations `0017`–`0019`, set `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `MASTER_PHRASE`, and `MONITOR_SECRET` via `wrangler secret put` (plus optional `CONFIG_KEK`, `ALERT_WEBHOOK_URL`, `TELEGRAM_BOT_TOKEN`), and deploy with `--keep-vars`.
- Pushing git tag `v1.4.0` triggers GitHub Actions to rebuild all 5 T18 firmware targets and auto-sync `docs/firmware/*.bin` + `checksums.txt`.
