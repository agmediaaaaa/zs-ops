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
| Bounce rate | **> 2%** | Start investigating |
| Bounce rate | **~4%+** | Treat as a serious issue |
| PCPL (positive / replies) | **< 15–20%** | Offer/angle/targeting — only after placement is healthy |
| New domain ramp | **~2 weeks** | Default; do not compress into a few days |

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
2. Any domain under 2% 7-day total reply?
3. Bounce rate over 2% anywhere?
4. Warm-up still on for live inboxes?
5. Provider concentration risk?
6. ESP matching — volume aligned to Best sender types? Any Azure on Avoid rows?
7. Standby buffer healthy enough for a domain swap without stopping sends?
8. List quality / bounce mix trending the wrong way?
9. Only then: offer / copy / angle questions via the diagnostics map

Infrastructure sizing and buy lists live in [`05-infrastructure-forecasting.md`](05-infrastructure-forecasting.md).
