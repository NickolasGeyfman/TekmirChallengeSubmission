# SignalDesk Weekly Health Check

**Track:** A — Fictional Domain Packet

**What I built:** A single self-contained webpage (`health_check.html`) that
shows one chart plus a short explanation, answering a single question —
*which workflow needs attention right now, and why?* — instead of a full
dashboard. Open it directly in a browser, no setup needed. `analyze.py` is
included as supporting work: it's the script I used to clean the data and
derive the numbers that went into the page, not the deliverable itself.

**Who it's for:** A teammate on the SignalDesk product team deciding what to
look into before rolling these workflows out more broadly.

**Data:** The provided `product_usage_events.csv` — 7 days (Aug 1–7, 2026),
3 workflows, 2 sources each.

**Assumptions:**
- `accepted_output / completed` is the quality proxy — not `median_confidence`,
  which is model-reported, not correctness.
- Rates are computed by summing counts across sources first, then dividing,
  not by averaging differently-sized percentages.
- The Aug 5 Sales/email row (140 sessions, "demo account" spike) is excluded
  from trend numbers but kept visible, not deleted.

**Issues noticed in the data:** one exact duplicate row (Aug 5, Sales, Lead
summary); inconsistent team casing ("product" vs "Product"); one
`median_confidence` stored as literal text ("n/a"); Support's "manual"
source missing entirely on Aug 7.

**Main finding:** Support's Reply draft workflow (queue source) collapsed on
Aug 7 — acceptance rate 79%→47%, flag rate tripled, rating 4.1→2.1 — right
when its "review policy changed mid-day." `median_confidence` went *up* that
same day, the clearest evidence here that confidence shouldn't be trusted as
a quality signal. The Aug 4 "new prompt version" note, by contrast, shows no
visible effect on any workflow — too little clean data to call it either way.

**With more time:** Pull data past Aug 7 to see if Support recovered, and
dig into why "manual" sources underperform "automated" ones across all
three workflows.
