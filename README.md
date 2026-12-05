# ZS Ops — Deliverability & Operational Monitor

Company brain for outbound deliverability, campaign health, and sending infrastructure.

## Read order

1. [`01-deliverability-destroyers.md`](01-deliverability-destroyers.md) — what tanks inbox placement
2. [`02-reply-rate-diagnostics.md`](02-reply-rate-diagnostics.md) — central performance feedback loop (OOO → closes)
3. [`03-monitor-checklist.md`](03-monitor-checklist.md) — thresholds and weekly watch
4. [`04-esp-matching.md`](04-esp-matching.md) — sender infra by lead ESP
5. [`05-infrastructure-forecasting.md`](05-infrastructure-forecasting.md) — capacity, buys, cost
6. [`06-providers.md`](06-providers.md) — Premium Inboxes, Inbox Kit, Good Inboxes + ZS prices
7. [`07-zs-infra-defaults.md`](07-zs-infra-defaults.md) — locked sends/day, packing, volume floors, costs, PCPL
8. [`08-domain-health-rotation.md`](08-domain-health-rotation.md) — domain states, recovery, rotation
9. [`09-warmup-sending-ramp.md`](09-warmup-sending-ramp.md) — dual warm-up ↔ cold ramp after day 14

## Non-negotiables

- Fix placement before offer/copy
- Google preferred where the route table allows; **Azure do not buy**
- Per-client **dedicated** fleet; floor **1,500–2,000 sends/day**
- Bounce **> 2%/day** or **any spam complaint** → recovery ≥ 7 days → then Standby
- 7-day domain **total** reply including OOO **< 2%** → swap (2% is not human-only)
- Standby **≥ 50%** of active (ideal **100%**); rotate every **2 weeks**
- After warm-up: **launch-only** dual ramp — don’t slam 15 cold or stack cold on full warm-up; do not re-ramp mature inboxes
- **Azure ≠ M365** — ZS Outlook senders today are Azure (prefer 0 cold); real M365 is a separate stack to test
- **PCPL** = sends ÷ positives (**lower is better**): under 400–500 exceptional; up to 1,500–2,000 max sustainable; above 2,000 not sustainable

## Research method (every performance ask)

When researching ZS performance or recommending volume / offer / infra moves, pull **PlusVibe live data** — do not answer from SOP text alone:

1. Active campaigns + ICP / angle under test (campaign names, sequences)
2. Recipient ESP mix (% Google vs Outlook/Microsoft vs SMTP/other) on the lists being worked
3. Sender stack mix (Google / Premium / Good / **Azure vs real M365**)
4. Compare **all-time / historical**, **last 30 days**, and **last 7 days** (sends, total RR incl OOO, bounce, positives, PCPL)
5. Form opinions from those windows + ESP/ICP context, then map to SOP thresholds
