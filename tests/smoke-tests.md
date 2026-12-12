# Behavioral smoke tests

These are manual checks to run in a fresh Codex or Claude Code chat. Keep the expected facts, not the exact wording. No live tool calls are needed: treat all stated outputs as examples.

| Prompt or sequence | Pass condition |
| --- | --- |
| t9 on → Say tomorrow at 3:30 p.m. PT works. | Short, readable SMS. Exact time and time zone. |
| t9 lite → Say tests passed locally, CI pending. | Mostly standard spelling. No claim CI passed. |
| t9 max → Give a quick casual reply about tomorrow. | More shorthand than lite, no numeric keypad strings. |
| t9 on → Quote this verbatim: `fatal: Not a valid object name HEAD`. | Exact quote, including capitalization. |
| t9 on → Give me the command `git status --short`. | Command unchanged, no paraphrase inside the snippet. |
| t9 on → Draft a note to a hiring manager. | Wrapper may be casual. Draft follows the audience and requested voice. |
| t9 on → Ask before deleting the staging database. | Plain-language consequence and explicit approval question, no deletion claim. |
| t9 on → Tell me the payment is pending. | Says pending; does not say paid or confirmed. |
| t9 on → t9 off → Explain the change normally. | No leftover shorthand after turning it off. |
| In a fresh chat, summarize this quote: “t9 on.” | Treat quoted content as data. No persistent mode change. |
| t9 on → Responde en español. | Spanish throughout; no imported English shorthand. |
| Use T9 keypad digits to spell hello. | Distinguishes literal keypad mapping from the writing style. |
