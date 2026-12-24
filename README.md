# 🎯 PMF Steroid

![PMF Steroid hero](assets/hero.svg)

## Problem
Every founder *feels* close to product-market fit. Feelings don't survive contact with churn. The three classic signals — the Sean Ellis “very disappointed” survey, retention cohorts, and interview evidence — usually live in three different tools and never get combined.

## Result
PMF Steroid scores all three into one verdict (Strong / Emerging / Weak / No PMF yet), shows whether your retention curve actually flattens, flags low-confidence samples, and tells you the next move for whichever signal is weakest.

## Try it
Open `index.html` in any browser — that's it. No build, no sign-up, no server. Sample data is pre-loaded; paste your own survey counts and cohort rows, export JSON to share with your team.

## Features
- Sean Ellis score vs the 40% benchmark, with sample-confidence rating
- Cohort retention table + average curve, flattening detection (the PMF fingerprint)
- Interview evidence score (pain × frequency × willingness, discounted when interviews are few)
- Weighted PMF verdict with concrete next steps per weak signal
- Auto-save to localStorage, JSON import/export, sample data, reset
- Mobile responsive, keyboard accessible, empty/error states, works fully offline

## Run the tests
```bash
node tests/test.js
```

## Honest limits
- The weighted score is a **heuristic, not a certification**. The 40% Sean Ellis benchmark comes from one well-known study of startups; your market may differ.
- Survey answers are self-reported and biased toward happy, active users. Retention data is only as honest as your cohort definitions.
- Interview scores are your judgement entered as numbers — garbage in, verdict out.

## Licence
MIT — free to use, fork and ship. See [LICENSE](LICENSE).
