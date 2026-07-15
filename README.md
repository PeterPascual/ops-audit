# Pascual Ops Audit — public site

Two files, no build step, no dependencies:

- `index.html` — the service page (send this link)
- `one-pager.html` — print-optimized one-pager (open → Ctrl+P → Save as PDF → text it to someone)

## Deploy (10 minutes, $0)

Same pattern as your other sites:

```
cd ops-audit-site
git init && git add . && git commit -m "Ops audit site"
gh repo create ops-audit --public --source=. --push
gh api repos/peterpascual/ops-audit/pages -X POST -f "source[branch]=main" -f "source[path]=/"
```

Live at `https://peterpascual.github.io/ops-audit/` a minute later.
(Or drag the folder onto netlify.com/drop if you prefer.)

## Before you deploy — check these

1. **Contact email**: `pascualpeter7@gmail.com` in both files (CTA button in index.html, footer in one-pager.html).
2. **Price**: $500 flat is the anchor in both files and the stamp graphics. If you change it, search for "500" in both files.
3. **Case studies**: both are real (Dave's daycare, Hunter's rentals) but anonymized. The daycare $16,800/yr figure annualizes the ~$1,400/mo unbilled late-pickup estimate; the landlord figure compares Hemlane (~$88/mo) against 10% property management on typical rent. If Dave's real numbers come back different from the demo, update the card.

## Important

This folder is the ONLY thing that gets pushed publicly. `pipeline.md`, `intake.md`, and `outreach.md` up in Peter Dev contain real names — they stay local.
