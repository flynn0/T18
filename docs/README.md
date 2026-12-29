# T18 board from TTGO with ESP32

This folder contains the technical documentation, power modeling, and hardware references for `flynn0/T18`.

## Documentation Index

- ⚡ **[Power Consumption & Battery Modeling](power-consumption.md)** — Empirical current measurements, 18650 field runs (`C616`, `C617`), keep-alive pulse derivations, and runtime math.
- ⚙️ **[Firmware Specification](firmware-specification.md)** — Hardware lifecycle, captive setup portal, promiscuous scanning, and OTA architecture.
- 🏗️ **[System Architecture](architecture.md)** — Edge-to-cloud data flow, dual dashboards, and isolate caching layers.
- 🗄️ **[Data Schema & Telemetry](data-schema.md)** — Cloudflare D1 SQLite tables, JSON payloads, and automated 30-day retention.
- ☁️ **[Cloudflare Worker Backend](cloudflare-worker.md)** — Zero-trust bearer authentication, D1 queries, and daily cron maintenance.
- 📊 **[Telemetry Dashboard](dashboard.md)** — 48-slot reliability bars, 24-hour RF heatmaps, and admin console.
- 📐 **[Architecture Decision Records (ADRs)](adr/)** — Design rationale for system architecture, sleep strategy, storage partitioning, cadence, and v1.4.0 security/fleet features.

## Hardware Reference

![Buttons and LED](buttons_led.jpg)

![TP5400](TP5400.jpg)
