# Operational Monitor Checklist

Watch these on a schedule. Numbers beat vibes. Placement tests are secondary.

## Always watch (domain-level)

- Domain-level reply, bounce, and complaint trends — not just per-sender
- 7-day total reply rate per domain
- Bounce rate and bounce type mix (hard vs sender)
- Warm-up status (must stay on after launch)
- Provider mix (no single-provider dependency)

## Hard thresholds

| Metric | Threshold | Action |
|---|---|---|
| 7-day total reply rate | **< 2%** | Swap domain — do not wait for the campaign to die |
| Bounce rate (daily) | **> 2%** | Domain → **recovery immediately**; no outreach ≥ **7 days** |
| Bounce spike (intra-day) | Sharp jump | Same recovery rule — don’t wait for day close |
| Bounce rate | **~4%+** | Treat as a serious issue |
| PCPL (positive / replies) | **< 15–20%** | Offer/angle/targeting — only after placement is healthy |
| New domain ramp | **~14 days** warm-up (Good enterprise continues ~**6 weeks** to full) | Do not compress |
| Rotation | **Every 2 weeks** | Needs standby buffer |
| Client volume floor | **1,500–2,000 / day** | Size infra to this minimum |

## Bounce routing

| Bounce type | Means | Fix direction |
|---|---|---|
| Hard bounce | Bad data | Clean / replace list data |
| Sender bounce | Reputation, DNS, or fingerprinting | Infra / DNS / structure — not “more synonyms” |

## Email 1 rules

- No calendar links
- No attachments
- Resources go out **after** they reply

## Fingerprinting

If copy is getting fingerprinted:

- Change **structure**
- Do not rely on synonym swaps

## Spam placement tests

Useful as a weak signal only.

Passing a placement test does **not** prove real-world inboxing. Trust live reply/bounce/complaint behavior more.

## Weekly pass (minimum)

1. Domain health vs sender health — any hidden decay?
2. Any domain under 2% 7-day total reply? → swap
3. Any domain bounce > 2% today (or spike)? → recovery ≥ 7 days
4. Warm-up still on for live inboxes?
5. Provider concentration / Azure creeping in?
6. ESP matching — volume aligned to Best sender types?
7. Standby buffer ready for swap + **2-week rotation**? (zero standby = red)
8. Each client at ≥ 1.5k–2k/day capacity?
9. List quality / bounce mix trending the wrong way?
10. Only then: offer / copy / angle questions via the diagnostics map

Defaults: [`07-zs-infra-defaults.md`](07-zs-infra-defaults.md). Domain states: [`08-domain-health-rotation.md`](08-domain-health-rotation.md). Buys: [`05-infrastructure-forecasting.md`](05-infrastructure-forecasting.md).
