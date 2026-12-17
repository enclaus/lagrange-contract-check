---
name: kestrel-scan
description: Run the free Enclaus (Kestrel) exploit check on one verified Robinhood Chain contract address and return the raw JSON.
---

# kestrel-scan

Run exactly one request per address. Replace `<address>` with the checked `0x` address:

```bash
curl -sS --max-time 150 -w '\nHTTP %{http_code}\n' "https://kestrel.enclaus.dev/v1/scan-address/<address>"
```

- The body is JSON. The last line is the HTTP status.
- A 200 holds the result: `found`, `summary`, `tried`, `conditionsChecked`, `contractName`.
- Any other status holds an error message (for example 422 for a contract with no verified source, or 429 for the daily limit). Report it as it is.
- The scan can take up to 2 minutes. Do not start a second request while one is running.
