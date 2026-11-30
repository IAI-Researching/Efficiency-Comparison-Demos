# Efficiency Telemetry: strategy-planning/last-rampart-showdown

One model, four reasoning-effort levels, three runs per level. Every run counts: a run that fails any check
is published with its tokens, cost and time and scores 0 ("did not ship"). See PROTOCOL.md.

| Model | Run | Harness | Effort | Verification | Waves Held | Round Score | Wall-Clock | Input Tokens | Cached Tokens | Reasoning Tokens | Output Tokens | Code Size | SHA-256 |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Claude Fable 5.2 (Max)** | run-1 | Claude Code 2.1.332 | `Max` | **PASS** (21/21) | 49.52 | **49.52** | 6354.4s | 320 | 69,964,532 | 294,485 | 538,332 | 152,730 B | `e4d7875de600...` |
| **Codex GPT 6.2 Astra (Max)** | run-1 | Codex CLI 0.172.0 | `Max` | **PASS** (21/21) | 48.07 | **48.07** | 2467.4s | 7,660,095 | 7,600,768 | 34,199 | 92,473 | 96,604 B | `d805a9f5768d...` |

- **Waves Held** is the strategy score (mean over five undisclosed seeds), measured even when a shell check failed;
  **Round Score** is the published figure and is 0 for a run that did not ship.
- Token columns are as reported by the harness.
