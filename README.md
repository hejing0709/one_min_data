# Stock minute data and daily price limits

This update covers trading days strictly after 20261016 through 20261208: 37 days.

- Root `YYYYMMDD_YYYYMMDD.parquet`: stock minute bars. Existing 20261009_20261016.parquet is preserved.
- `limits/`: actual daily upper/lower price bounds; read separately from minute bars.
- `data_manifest.json`: dates, row counts, file sizes and SHA256 checksums.
- Do not recursively concatenate minute and limit Parquets into one schema.
- Minute fields and symbol/date index retain the original repository contract. Prices are raw, not forward-adjusted.
- New data files are below 90 MB to respect GitHub ordinary-file limits.
- Rest days are excluded using the cached trading calendar. Per-date coverage is not an independent per-security/session completeness certification.

Updates are uploaded directly without VPN; credentials and raw download archives are not published.
