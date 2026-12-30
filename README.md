# CE-Net Million-Scale Index (Pure Blood 0.0.26) (`ce-million-index-blood`)

- **Canonical URI:** `ce://market`
- **License:** Dual-licensed under `MIT OR Apache-2.0`

## Overview

Pure Blood 0.0.26 million-scale sharded catalog index (`src/million_index.blood`, 14/14 VM tests PASS) and 1,000,000-service benchmark proof (`bench/million-scale-bench.json`: 0.255 ms p50 cursor, 5.386 ms FTS5).

## Security Guarantees

- **CE-SCOPE-20 Default-Deny:** Pure `ce://` addressing, zero loopback router leaks, fail-closed 10-family secret scrubbing.
- **4 Hardware Personal-Signature Passkey Locks:** `Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend` strictly route to `ce://approve`.
