# `d1-monitor` — Standalone D1 Daily Utilization Monitor

A separate, lightweight Cloudflare Worker that records daily `rows_read`, `rows_written`, `read_queries`, `write_queries`, and `database_size_bytes` for `t18-mon-db` into the `d1_usage_daily` table via Cloudflare's GraphQL Analytics API (`d1AnalyticsAdaptiveGroups`).

## One-Time Setup

1. Create a minimal **read-only** Cloudflare API Token at **Cloudflare Dashboard → My Profile → API Tokens → Create Token → Custom Token**:
   - Permission: **Account → Account Analytics → Read**
   - Account Resources: Include `dhsp`
2. Store the token as a Worker secret:
   ```bash
   cd monitor-worker
   wrangler secret put CF_API_TOKEN
   ```
   *(Optional: also set `MONITOR_SECRET` via `wrangler secret put MONITOR_SECRET` if you want to require `Authorization: Bearer <secret>` for `POST /api/collect` and `POST /api/note`.)*
3. Backfill the past 30 days of historic daily reads & writes:
   ```bash
   curl -X POST "https://d1-monitor.dhsp.workers.dev/api/collect?days=30"
   ```
4. Tag a release/change date to measure before/after impact:
   ```bash
   curl -X POST "https://d1-monitor.dhsp.workers.dev/api/note" \
     -H "Content-Type: application/json" \
     -d '{"date":"2026-11-29","note":"Deployed D1 optimization (#1-#6)"}'
   ```

## Viewing Usage

- Web dashboard: `https://d1-monitor.dhsp.workers.dev/`
- JSON API: `https://d1-monitor.dhsp.workers.dev/api/history?days=90`

## Pausing or Stopping Later

- **Quick pause (no redeploy):** In Cloudflare Dashboard → Workers & Pages → `d1-monitor` → Settings → Variables, change `PAUSED` to `"true"`.
- **Disable cron completely:** Comment out `[triggers]` in `wrangler.toml` and run `npm run deploy`.
- **Remove completely:** `wrangler delete` (historical rows in `d1_usage_daily` remain preserved in D1).
