---
title: "API reference"
description: "API reference of the astro-mmdc Python SDK: every public method of client.sed, client.modeling, client.observations, client.madam and client.catalogs, in tables."
---

# API reference

Every public method of the five resource namespaces on an `MMDC` client. The [guides](guides/sed.md) show them in use, and [Advanced](guides/advanced.md#batchresult-object-reference) lists the fields of a `BatchResult`.

## `client.sed`

| Method | Description |
|---|---|
| `get(ra, dec, name=None, ...)` | The SED at a position (waits for a new job) |
| `submit(ra, dec, name=None, ...)` | Create or reuse the job; returns an `SEDJob` |
| `get_many(sources, max_concurrency=2, ...)` | `get` for many positions |
| `source(ra, dec, ...)` | Source info only (redshift, synchrotron peak) |
| `job(id)` / `fetch(id, ...)` / `csv(id, dest=None, ...)` | A job, its SED, its CSV by id |
| `prepare(ra, dec, database_name, ...)` | Submit SED preparation job (older API) |
| `get_status(uuid)` | Check job status |
| `wait_for_completion(uuid, ...)` | Poll until job finishes |
| `prepare_and_wait(ra, dec, database_name, ...)` | Submit and wait |
| `get_data(uuid, ...)` | Get frequency/flux data |
| `get_info(uuid)` | Get source metadata |
| `download_csv(uuid, dest, ...)` | Download data as CSV file |

## `client.modeling`

| Method | Description |
|---|---|
| `validate_csv(file)` | Validate CSV before submission |
| `submit_batch(file, z, ebl, model_type, ...)` | Submit batch inference job |
| `get_batch_result(batch_result_id)` | Get current job result |
| `wait_for_batch(batch_result_id, poll_interval=5, max_minutes=8)` | Wait until the job completes; the server holds each request up to 25 s, so the result arrives about a second after the fit ends |
| `batch_infer(file, z, ebl, model_type, ...)` | Submit and wait; `model_type` as for `infer` |
| `infer(z, ebl, model_type, parameters)` | Synchronous model inference; `model_type` is `SSC`, `EIC`, `hadronic` or `hadronic_ec` |
| `csv_to_json(file)` | Convert CSV to JSON format |

## `client.observations`

| Method | Description |
|---|---|
| `query(catalog, filter_band, is_lightcurve, ...)` | Filtered query of the observations table |
| `cone_search(ra, dec, radius_arcsec, ...)` | HEALPix-indexed spatial search with optional filters |

## `client.madam`

| Method | Description |
|---|---|
| `submit(ra, dec, mjd_start=, mjd_end=, obsids=, instrument=, ...)` | Request a Swift analysis; cached answers come back with rows |
| `get(uuid, include_results=True, limit=None)` | Fetch a job, optionally without its rows |
| `wait_for_completion(uuid, poll_interval=60, max_minutes=240, limit=None)` | Poll until done / no_data; raises `AnalysisJobError` on error |
| `analyze(ra, dec, ..., limit=None, poll_interval=60, max_minutes=240)` | Submit and wait |

## `client.catalogs`

| Method | Description |
|---|---|
| `autocomplete(query, timeout=None)` | Look up a source name, `"RA DEC"` or an RA in MMDC's source catalogue; returns up to 40 `CatalogEntry` (`name`, `ra`, `dec`, `refcatalog`), unordered, so check `name`. Unknown names go to NED/SIMBAD while your IP is under 100 unresolved names per hour, then return `[]`. `timeout` caps the whole call, retries included, at about `timeout` s; `None` keeps 75 s per request and 150 s in all ([details](agents.md#resolve-a-name-to-a-position)) |
