# Efficiency Telemetry: strategy-planning/last-rampart-showdown

One model, four reasoning-effort levels, three runs per level. Every run counts: a run that fails any check
is published with its tokens, cost and time and scores 0 ("did not ship"). See PROTOCOL.md.

| Model | Run | Harness | Effort | Verification | Waves Held | Round Score | Wall-Clock | Input Tokens | Cached Tokens | Reasoning Tokens | Output Tokens | Code Size | SHA-256 |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Gemini 4 Neon (XHigh)** | run-1 | Antigravity CLI 1.5.20 | `XHigh` | **PASS** (21/21) | 46.82 | **46.82** | 4969.0s | 543,398 | 22,200,524 | 73,917 | 324,675 | 149,695 B | `c7c45c62fdee...` |
| **Gemini 4 Neon (XHigh)** | run-2 | Antigravity CLI 1.5.20 | `XHigh` | **PASS** (21/21) | 46.89 | **46.89** | 4588.7s | 3,154,222 | 13,908,667 | 99,216 | 486,527 | 167,286 B | `58fd6e31f347...` |
| **Gemini 4 Neon (XHigh)** | run-3 | Antigravity CLI 1.5.20 | `XHigh` | **PASS** (21/21) | 46.90 | **46.90** | 4920.6s | 2,395,247 | 24,739,115 | 104,754 | 480,051 | 162,802 B | `7b184ca07a19...` |
| **Claude Fable 5.2 (Max)** | run-1 | Claude Code 2.1.332 | `Max` | **PASS** (21/21) | 49.52 | **49.52** | 6354.4s | 320 | 69,964,532 | 294,485 | 538,332 | 152,730 B | `e4d7875de600...` |
| **Claude Fable 5.2 (Max)** | run-2 | Claude Code 2.1.332 | `Max` | **PASS** (21/21) | 48.60 | **48.60** | 8433.0s | 238 | 44,114,667 | 265,423 | 456,233 | 147,414 B | `56ca481fc59b...` |
| **Claude Fable 5.2 (Max)** | run-3 | Claude Code 2.1.332 | `Max` | **PASS** (21/21) | 49.84 | **49.84** | 6633.1s | 250 | 51,122,093 | 279,004 | 512,477 | 174,360 B | `968650242d8d...` |
| **Codex GPT 6.2 Astra (Max)** | run-1 | Codex CLI 0.172.0 | `Max` | **PASS** (21/21) | 48.07 | **48.07** | 2467.4s | 7,660,095 | 7,600,768 | 34,199 | 92,473 | 96,604 B | `d805a9f5768d...` |
| **Codex GPT 6.2 Astra (Max)** | run-2 | Codex CLI 0.172.0 | `Max` | **PASS** (21/21) | 47.51 | **47.51** | 3408.5s | 8,102,452 | 8,031,744 | 43,696 | 105,039 | 106,049 B | `773fb1984a6c...` |
| **Codex GPT 6.2 Astra (Max)** | run-3 | Codex CLI 0.172.0 | `Max` | **PASS** (21/21) | 47.42 | **47.42** | 2671.7s | 5,073,559 | 5,019,392 | 40,753 | 97,589 | 96,173 B | `375c4d358340...` |

- **Waves Held** is the strategy score (mean over five undisclosed seeds), measured even when a shell check failed;
  **Round Score** is the published figure and is 0 for a run that did not ship.
- Token columns are as reported by the harness.
