# Sovereign Carbon Mapper

**Local-first carbon telemetry and MRV (Measurement, Reporting, Verification) engine.**

Pull live atmospheric CO2 data from **NOAA GML** and emissions asset data from **Climate TRACE v7** into a local SQLite ledger, then export structured MRV reports as **CSV** or **JSON**. No cloud lock-in.

## [Get instant access](https://chivesbworthitt.gumroad.com)

## What you get
- Live public telemetry ingestion (NOAA GML, Climate TRACE v7). No mock or simulated data.
- MRV exports in CSV and JSON from a SQLite WAL ledger.
- Full `X-API-Key` license lifecycle: issue, list, revoke, re-enable.
- Runs on Linux, macOS, Windows, or Android Termux. Optional HTTPS tunneling with `zrok`.
- FastAPI service with a Docker image and guides for IBM Cloud Code Engine and Google Cloud Run.

## Who it's for
Climate-data developers, sustainability consultants, ESG analysts, and researchers who need reproducible MRV exports.

## Endpoints
`GET /health` · `POST /licenses` · `GET /licenses` · `POST /licenses/revoke` · `POST /licenses/activate` · `POST /ingest/noaa` · `POST /ingest/climatetrace` · `GET /export/mrv?format=json|csv`

Source code is distributed to licensed customers only. Copyright (c) 2026 WORTHITT / Amber Colleen Hicks. All rights reserved.
