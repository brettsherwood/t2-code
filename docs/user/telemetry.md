# Product usage data and diagnostics

T2 Code sends **no** product usage data, crash reports, or diagnostics to anyone you did not configure. The upstream T3 Code telemetry was removed from the code, not switched off with a flag, so there is nothing to opt out of. See [TELEMETRY-REMOVAL.md](../../TELEMETRY-REMOVAL.md) for the full list of what was removed.

## What was removed

- **Product usage events** (server, CLI, desktop): the upstream sender to `ingest.t3.codes`, its ingest key, the hashed install id file, and the hashed account/device ids clients attached to every connection.
- **Relay connection traces** (server, CLI, web, desktop, mobile): the OTLP exporter that shipped T3 Connect spans to Axiom. A T2 server also tells upstream clients (such as the hosted web app) that relay tracing is not allowed for its connections.
- **Mobile crash and error reports**: the `expo-observe` SDK and its relay endpoint, plus the **Send crash reports** and **Send connection traces** switches.
- **Agent feedback**: reports sent to the T3 team. The setting, MCP tool, and `t3 feedback` CLI command are gone; a value carried over from an existing T3 Code install is ignored.

`T3CODE_TELEMETRY_ENABLED`, `DO_NOT_TRACK`, and the managed-policy `telemetry` limit no longer have anything to turn off. Setting them is harmless.

## Agent activity for mobile notifications

**Settings → Sharing & access → Publish agent activity** sends project/thread titles, model names, and turn status to the T3 Connect relay for [mobile notifications and live activities](./mobile-notifications.md). This is a feature, not telemetry: it is off until you turn it on or link the host with `t3 connect` for notifications, and you can turn it off on the host at any time.

## Export diagnostics to your own OpenTelemetry receiver

Open **Settings → Maintenance → Diagnostics** (per environment) and enter OTLP HTTP endpoints (e.g. `http://localhost:4318/v1/traces`), save, and restart the server. Use **Test** to verify connectivity. Nothing is exported until you do.

`T3CODE_OTLP_*_URL` and standard `OTEL_EXPORTER_OTLP_*` env vars override saved settings (use `T3CODE_OTLP_HEADERS` / `T3CODE_OTLP_PROTOCOL=http/protobuf` or the standard `OTEL_EXPORTER_OTLP_*` equivalents for auth and protobuf). Saved endpoints are sent without headers (neither `T3CODE_OTLP_HEADERS` nor `OTEL_EXPORTER_OTLP_*HEADERS`). For a collector that needs auth headers, set its endpoint with `T3CODE_OTLP_*_URL` plus `T3CODE_OTLP_HEADERS`, or with `OTEL_EXPORTER_OTLP_ENDPOINT` / `OTEL_EXPORTER_OTLP_<SIGNAL>_ENDPOINT` plus the matching `OTEL_EXPORTER_OTLP_[<SIGNAL>_]HEADERS`.
