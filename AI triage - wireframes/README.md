# AI triage panel, model 3 (clean)

User testing build of the ThirdEye AI triage panel. Single self-contained page: `index.html`.

## Publish on GitHub Pages
1. Add `index.html` and this README to the repo root (or a `/docs` folder).
2. In Settings > Pages, choose the branch and folder, then save.

## Latest changes (7 Dec 2026)
- Statuses match the platform: Pending review (about 95% of open alerts) or Suspicion formed (about 5%). Closed is read-only and set only by closing an alert.
- Queue shows system rule names (for example SegAcct_Loan_CloseOff).
- Evidence source lists the customer's other alerts as past rule alerts, all Closed. Evidence wording updated to match.
- Evidence card actions have text labels: Source and Add.
- Closing notes starts minimised when Evidence source opens or returns to the page.
- Popped-out Closing notes stays inside the window, moving up as it grows.
- Evidence source: evidence banner and Cases tab removed.
- Page-style scroll: outside Evidence source, the top bars scroll away and the panel headers stick.
