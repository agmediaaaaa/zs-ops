# ZS Ops — Deliverability & Operational Monitor

Company brain for outbound deliverability, campaign health, and sending infrastructure.

## Read order

1. [`01-deliverability-destroyers.md`](01-deliverability-destroyers.md) — what tanks inbox placement
2. [`02-reply-rate-diagnostics.md`](02-reply-rate-diagnostics.md) — central performance feedback loop (OOO → closes)
3. [`03-monitor-checklist.md`](03-monitor-checklist.md) — thresholds and weekly watch
4. [`04-esp-matching.md`](04-esp-matching.md) — sender infra by lead ESP
5. [`05-infrastructure-forecasting.md`](05-infrastructure-forecasting.md) — capacity, buys, cost
6. [`06-providers.md`](06-providers.md) — Premium Inboxes, Inbox Kit, Good Inboxes + ZS prices
7. [`07-zs-infra-defaults.md`](07-zs-infra-defaults.md) — locked sends/day, packing, volume floors, ramp, costs
8. [`08-domain-health-rotation.md`](08-domain-health-rotation.md) — domain states, recovery, 2-week rotation

## Non-negotiables

- Fix placement before offer/copy
- Google preferred where the route table allows; **Azure do not buy**
- Per-client floor **1,500–2,000 sends/day**
- Bounce **> 2%/day** → domain recovery ≥ 7 days
- 7-day domain reply **< 2%** → swap
- Keep standby + rotate about every **2 weeks** (current gap: often none)
