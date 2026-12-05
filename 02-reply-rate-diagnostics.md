# Reply Rate Diagnostics

Use this when a campaign looks weak. Read the signals in this order. Fix the layer the signal points to — do not skip ahead.

## Signal map

| What you see | What it usually is | What to do |
|---|---|---|
| Poor overall reply rates (with OOO in the picture) | Infra issue | Check bounces, domain-level health, lists, placement |
| OOO high, but reply rate low | Copy not clear / targeting off | Make the message so simple a monkey gets it; score targeting lists; find more sources if needed |
| Reply rate good, but PCPL under **15–20%** | Bad angle / bad offer positioning / bad targeting | Fix offer angles; try untapped data sources |

## Fix order (non-negotiable)

When total reply rate collapses:

1. **Inbox placement / infra** — domains, bounce type, lists, warm-up, provider mix
2. **Offer** — angle and positioning
3. **Copy** — clarity and structure (not synonym swaps)

## How to read each branch

### Branch A — Poor overall reply rates

Assume infra until proven otherwise.

Check:

- Bounce rate vs the 2% / 4% thresholds
- Hard bounce vs sender bounce (different fixes)
- Domain-level numbers (not just sender-level)
- 7-day total reply rate under 2% → swap domain
- List quality / negative signals
- Warm-up still on
- Provider concentration

Do **not** rewrite the offer here first.

### Branch B — OOO high, reply rate low

Placement may be fine enough that people are receiving mail (OOO proves inbox hits). The message or list is wrong.

Check:

- Can a non-expert understand the ask in one pass?
- Is the list actually the ICP / situation you think it is?
- Score targeting lists; pull better sources if the pool is thin or wrong

### Branch C — Reply rate good, PCPL < 15–20%

People are reading and responding, but not converting to positive.

Check:

- Offer angle and positioning
- Targeting quality (right people, wrong pitch still kills PCPL)
- Untapped data sources for fresher / better-fit segments

## Definitions used here

- **OOO** — out-of-office replies (inbox placement signal when elevated)
- **Total reply rate** — all replies over sends for the window you’re watching (use 7-day for domain swap decisions)
- **PCPL** — positive conversion of replies (positive / replies). Target floor: **15–20%**
