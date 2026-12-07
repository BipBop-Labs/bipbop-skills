# Known debt

Accidents, workarounds, and unreviewed departures from ADR adoption. An entry
does not authorize a departure. When you fix it or record an approved
exception, delete its debt entry.

Format: one entry per item. Keep each entry short.
For adoption debt, mark it **unreviewed debt** and record the site and baseline
revision.

<!-- KNOWN-DEBT:START -->
<!-- KNOWN-DEBT:END -->

<!--
Example entry:

## Duplicate HTTP client in `services/billing/http.py`

- **What:** a second HTTP client with its own retry logic.
- **Why it exists:** copied during a rush; nobody chose it.
- **Fix when:** touching billing networking. Reuse `lib/http/client.py`.
- **Added:** 2026-10-02 by distill run.
-->
