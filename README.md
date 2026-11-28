# Wrenfield Investment Office (prototype)

A clickable prototype for a small in-house investment office at a mid-size college endowment ($1B–$3B). It shows how AI can reduce the overhead of managing external data (manager statements, capital notices, custodian files) while a person reviews and approves everything before it reaches the analytics.

**All data is fictional.** Wrenfield College, the funds, managers, and figures are made up. Document extraction is simulated on two sample documents.

## Run it

Open `index.html` in any browser, or use the GitHub Pages link for this repository. There is no build step and nothing to install.

## What's in it

- **Dashboard**: total fund vs. policy benchmark, allocation vs. policy ranges, fund tracking and manager performance vs. benchmarks. Private funds show IRR, TVPI, PME spread, and the as-of date of their latest approved NAV.
- **Add data**: pick a received file or drop your own, confirm the fund, and choose which analytics it should update.
- **Review**: source document side by side with extracted values. Flagged values come first, with confidence scores and automatic checks against the custodian, the prior quarter, and LPA terms. Edit a value or accept it with a written reason. Approval is blocked until every flag is resolved.
- **IC report**: quarterly investment committee report built only from approved data, with AI-drafted commentary tied to its sources and a data provenance appendix.
- **Audit trail**: every approval, edit, and override.

## Suggested walkthrough

1. Add data → choose the Ridgeline Capital Partners IV Q3 statement → Extract data.
2. Ending NAV was misread (92,945,400 vs. 92,495,400 on the source). The roll-forward check flags it. Click the value to see it highlighted in the source, then correct it.
3. Distributions don't match custodian cash. Accept with a note citing footnote 3 (withholding tax).
4. Approve and post. The dashboard row updates, and the IC report and audit trail reflect the change.
5. Optional: add the Harbor Point capital call, which flags changed wire instructions.

State is held in the page and resets on reload.
