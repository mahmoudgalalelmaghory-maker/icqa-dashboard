# ICQA Count Analysis Dashboard

A static, single-page dashboard that summarises ICQA cycle-count results per store:
record accuracy, count volume, repeat counts, zero-quantity share, duplicates and open backlog (SBC / CC),
with weekly, monthly and quarterly views.

**Live site:** https://mahmoudgalalelmaghory-maker.github.io/icqa-dashboard/

## What is published

Only the generated page `index.html`.

- It contains aggregated numbers per week / month / quarter and per store.
- It contains **no employee names or user IDs** (the build runs with `--anon`, which removes the productivity section).
- The Excel source file and the build scripts are **not** stored in this repository.

## How it is updated

1. On the ICQA machine, run the build script on the latest Excel file with the `--anon` option.
2. Take the generated `public/index.html`.
3. In this repository: **Add file → Upload files**, drop `index.html` (same name, it replaces the old one), then **Commit changes**.
4. GitHub Pages republishes the site automatically within 1–2 minutes.

## Rules

- Never upload the Excel file or any file with user data to this repository.
- Always build with `--anon` before publishing.

Maintained by ICQA.
