## State file

`<adr-folder>/.distill-state.json` lets the flow resume:

```json
{
  "version": 1,
  "last_scanned_commit": "abc1234",
  "candidates": {
    "<stable-key>": {
      "title": "...",
      "verdict": "accepted | debt | rejected | skipped | pending",
      "adr": "ADR-0003",
      "evidence": ["path:line", "commit sha"],
      "updated": "2026-10-02"
    }
  }
}
```

`stable-key` is a slug from the main file or dependency of the candidate
(`dep:httpx`, `boundary:services/billing`, `data:users-table`). With this key,
a new run recognizes the same candidate when your wording changes. Load the
file at the start. Never ask again about `accepted`, `debt`, or `rejected` keys.
Show `skipped` candidates again only when the user asks ("revisit
skipped") or when their evidence changed after `updated`.
