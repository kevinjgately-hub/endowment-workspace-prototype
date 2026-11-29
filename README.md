# Wrenfield Investment Office (prototype)

A clickable prototype for a small in-house investment office at a mid-size college endowment ($1B–$3B). It shows how AI can reduce the overhead of managing external data (manager statements, capital notices, custodian files) while a person reviews and approves everything before it reaches the analytics.

**All data is fictional.** Wrenfield College, the funds, managers, and figures are made up. Document extraction is simulated on sample documents.

## Run it

Open `index.html` in any browser, or use the GitHub Pages link for this repository. There is no build step and nothing to install.

## What's in it

- **Dashboard**: total fund vs. policy benchmark, allocation vs. policy ranges, fund tracking and manager performance vs. benchmarks. Private funds show IRR, TVPI, PME spread, and the as-of date of their latest approved NAV.
- **Statements outstanding**: a dashboard count of Q3 private fund statements not yet approved. Click it for each fund's expected date, status (received, in review, overdue, not yet due) and notes.
- **Spending policy and liquidity**: the payout calculation (4.5% of the trailing 12 quarter-end values), the effective rate, and six-month cash needs from spending draws and capital calls against cash and expected distributions.
- **Add data**: connected sources (GP portals, statements inbox, custodian) collect new documents into a holding list. A person chooses which to extract, with the suggested fund and destination shown. Files from GPs that aren't connected can be dropped in.
- **Review**: source document side by side with extracted values. Flagged values come first, with confidence scores and automatic checks against the custodian, the prior quarter and LPA terms. Edit a value or accept it with a written reason. Documents that pass every check can be approved together. Changes to wire or bank instructions need a second approver.
- **Auto-accept rules**: per source and layout, for formats with a clean approval history. A document is auto-accepted only when every check passes, every value reads at 95% confidence or higher, any amount is under the rule's limit, and no wire or bank details changed. Anything else goes to Review with the reason shown. Auto-accepted documents are labeled in Review, the audit trail and the IC report appendix.
- **Time saved**: documents processed this quarter, share that passed every check, and estimated staff hours saved.
- **IC report**: quarterly investment committee report built only from approved data, with AI-drafted commentary tied to its sources and a data provenance appendix.
- **Audit trail**: every approval, edit and override, plus the approval rules and data controls.

## Suggested walkthrough

1. Dashboard: open **Q3 statements outstanding** to see what's missing.
2. Add data → turn on the auto-accept rules for Meridian, Westfall and Harbor Point. **Check now** to collect two new documents, then select all four and **Extract selected**. Meridian and Westfall are auto-accepted. Harbor Point is held for review because its wire instructions changed.
3. Review → open an auto-accepted document to spot-check it. (With the rules off, **Approve all clean** approves documents that passed every check in one click.)
4. Open Ridgeline. Ending NAV was misread (92,945,400 vs. 92,495,400 on the source), and the roll-forward check flags it. Correct it. Accept the distributions difference with a note citing footnote 3. Approve.
5. Open Harbor Point. The wire instructions changed. Accept with a note and send for second approval, then switch to M. Chen (top right) and approve as the second person.
6. Back on the dashboard, see the updated rows, the outstanding count, and the liquidity effect of the new call. Then open the IC report and the audit trail.

State is held in the page and resets on reload.
