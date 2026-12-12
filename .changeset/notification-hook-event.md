---
"@nanocollective/nanocoder": minor
---

Added a `notification` lifecycle hook event that fires whenever Nanocoder would send a desktop notification (tool confirmations, question prompts, finished runs, and daemon CI events). Hooks receive `NANOCODER_NOTIFICATION_TYPE`, `NANOCODER_NOTIFICATION_TITLE`, and `NANOCODER_NOTIFICATION_MESSAGE` (and `NANOCODER_TOOL_NAME` when available), can be filtered by notification type via `matchTools`, run in the background, and fire even if desktop notifications are disabled. Closes #2628.
