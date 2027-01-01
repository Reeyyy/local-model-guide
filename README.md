# Local model guide

A single-file, two-page site about running language models locally.

- **Local LLM digest** (`#digest`): six months (July-December 2026) of local-model community findings, distilled into picks by hardware and use case, practical tips, hype checks and release reception. Claims are checked against GitHub, Hugging Face, Hacker News, EQ-Bench, the Hugging Face Local LLM Leaderboard and hands-on testers, and each carries a support level: Strong, Moderate, Single source or Vendor claim.
- **Model rankings** (`#models`): premium, open-weight and local models scored only from independent evaluators. The page also compares local tokens per second against cloud APIs.

## Scores

| Category | Built from |
|---|---|
| Overall | Artificial Analysis Intelligence Index v5.1.1 (highest effort) |
| Coding | Average of Terminal-Bench 4.1 (AA run) and LiveBench coding |
| Knowledge | Average of HLE-Diamond and AA-Omniscience accuracy |
| Agentic | Average of AutomationBench-AA and LiveBench long-agentic |
| Honesty | AA-Omniscience non-hallucination rate |
| Security | Artificial Analysis Cyber Index v1, run by AA itself (defensive security tasks; refusals count as zero) |

These benchmarks were left out on purpose because they are stale, saturated or rated flawed: SWE-bench Verified, SWE-Bench Pro, ARC-AGI-3, Aider Polyglot, BFCL, tau-bench and Cybench. Vendor launch charts are never used. Veracode's Fall 2026 secure-code study was the Security score until the December 2026 refresh, which switched to the Cyber Index that Artificial Analysis runs and publishes itself; Veracode results now appear only in row notes.

## Data

The site is a snapshot gathered on 1 January 2027. All data lives in the arrays at the bottom of `index.html` (`HW`, `USES`, `TIPS`, `M`, `SPEED` and others). To refresh it, edit those arrays.

## Run

Open `index.html` in a browser. There is no build step.
