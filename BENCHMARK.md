# BENCHMARK — `tidyfactor-html`

> **Single Source of Truth** for evaluation and security evidence. Unrun live evaluation dimensions are marked **`Pending`** — no estimated or fabricated numbers are published.

| Field | Value |
| :--- | :--- |
| **Skill Version** | `v1.3.0` |
| **Repository** | `https://github.com/TidyFactor/HTML` |
| **Scanner** | `SkillSpector v2.14.0` (`--no-llm`, clean copy excluding `dist/`) |
| **Measured Date** | `2026-12-22` |
| **Baseline Policy** | [`.skillspector-baseline.json`](.skillspector-baseline.json) |

## Five Evaluation Dimensions (`baseline → with skill`)

| Dimension | Status | Evidence / Notes |
| :--- | :---: | :--- |
| **Security (Tier 1)** | `PASS (baselined)` | Clean scan: `0 CRIT`, `3 HIGH` (`3` from `README.fa.md` Persian `U+200C` ZWNJ), `18 MED`, `0 LOW`. Static outputs only; verify deployed headers/CSP on target hosting. |
| **Correctness (Tier 3)** | `Pending` | Live agent eval dataset (`evals/evals.json`) not yet executed. |
| **Discoverability (Tier 3)** | `Pending` | Positive + negative trigger (`anti-triggers`) evals pending. |
| **Effectiveness (Tier 3)** | `Pending` | Sandbox `baseline → with skill` run pending. |
| **Efficiency (Tier 3)** | `Pending` | Token delta measurement pending. |

## Related Artifacts
- [Skill Card](skill-card.md)
- [CHANGELOG](CHANGELOG.md)
- [Baseline Suppressions](.skillspector-baseline.json)
