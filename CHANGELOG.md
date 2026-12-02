# Changelog

## 0.1.2

- A **Run** node shows its operation under its name on the canvas (`google_maps/reviews/list`).

## 0.1.1

- Published from GitHub Actions with an npm provenance statement.
- The package no longer ships the TypeScript build cache.

## 0.1.0

- First version, for lobstr.io's API v2: run any operation of the catalog (one page or every page, following `next`), get an operation's options and record fields, search the catalog, get the balance, send feedback.
- Options as fields generated from each operation's contract, or as JSON.
- Waits on `429 concurrency_limit` for `retry_after` (60 seconds at most), with one `Idempotency-Key` per call.
- Usable as a tool by n8n's AI Agent.
