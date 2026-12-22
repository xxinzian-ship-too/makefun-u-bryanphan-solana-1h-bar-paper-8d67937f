# Build notes

- Solana 1H Bar Paper Trading (Dec 24) (`u-bryanphan-solana-1h-bar-paper-8d67937f`), $2, deadline 2026-12-25 08:00 Beijing.
- Variant: basket, stop/take-profit only — equal-weight basket held through noise (no trend exit), 8% stop, 7% trailing stop after +5%, +18% take-profit banking gains, trend-confirmed re-entries every 4h.
- vendor/makefun_bars.py copied unchanged from kits22 kit sdk/.
- Local check: py_compile passed; synthetic 72-bar protocol smoke x2: 72 replies, 152 orders, deterministic=True, rc=0. grade-local not run (needs docker, unavailable here).
- Status: NOT submitted; awaiting owner confirmation. BUILD_NOTES.md is not part of the submission.
