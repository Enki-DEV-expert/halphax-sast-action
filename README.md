# HALPHAX SAST Action

Run your [HALPHAX](https://halphax.com) source-code scan (SAST) on every push or
pull request. This action calls your own HALPHAX tenant's existing API — it does
not scan anything on its own, and it needs a HALPHAX account with the `sast`
module licensed and an asset already created for this repository.

```yaml
name: HALPHAX SAST
on: [push, pull_request]
jobs:
  sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Enki-DEV-expert/halphax-sast-action@v1
        with:
          api-base: https://app.halphax.com
          api-token: ${{ secrets.HALPHAX_API_TOKEN }}
          asset-id: ${{ vars.HALPHAX_ASSET_ID }}
          fail-on-severity: high   # critical | high | medium | low | never
```

`HALPHAX_API_TOKEN` must be a repository secret, never written into the workflow
file. Get the token and the asset id from your HALPHAX operator contact — there
is no self-service token issuance yet.

## What it does

1. Zips the checked-out repository (excluding `.git`).
2. Uploads it to `POST /v1/assets/{asset-id}/sast` on **your own** HALPHAX API
   base, the same endpoint the HALPHAX console itself calls.
3. Writes a findings table to the job's step summary.
4. Fails the job if any finding is at or above `fail-on-severity` (default
   `high`).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `api-base` | yes | — | Your HALPHAX API base, e.g. `https://app.halphax.com` |
| `api-token` | yes | — | A HALPHAX bearer token with access to the asset below |
| `asset-id` | yes | — | The HALPHAX asset id (UUID) this repository maps to |
| `fail-on-severity` | no | `high` | `critical`, `high`, `medium`, `low` or `never` |

## What it does not do

- It does not create the HALPHAX asset, issue the token, or license the `sast`
  module — a HALPHAX operator does that today.
- It does not run HALPHAX's AI triage feature — that stays a manual,
  analyst-driven action in the console, on purpose (it costs money per call).
- It never sends your code anywhere except the `api-base` you configure, which
  is your own tenant.

## Not running in GitHub Actions?

There is also a standalone `halphax` command-line tool that does the same scan
from any machine or CI system — see
[halphax.com/en/developers/cli/](https://halphax.com/en/developers/cli/).

## Support

This action is maintained by [HALPHAX](https://halphax.com). For account,
token or asset questions, contact your HALPHAX operator.
