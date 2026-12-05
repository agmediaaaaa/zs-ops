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
| 7-day total reply rate (OOO + human) | **< 2%** | Swap domain — do not wait for the campaign to die. **2% means including OOO**, not human-only |
| Bounce rate (daily) | **> 2%** | Domain → **recovery immediately**; no outreach ≥ **7 days** |
| Bounce spike (intra-day) | Sharp jump | Same recovery rule — don’t wait for day close |
| Spam complaint | **Any** | Domain → recovery (same as bounce pull) |
| Bounce rate | **~4%+** | Treat as a serious issue |
| PCPL (sends ÷ positives) | **< 400–500** exceptional; **≤ 1,500–2,000** max sustainable; **> 2,000** not sustainable | Offer/angle/ICP — only after placement is healthy. Lower is better |
| New domain ramp | **~14 days** warm-up, then **launch-only** dual ramp (`09`) | Do not jump to 15 cold, stack cold on full warm-up, or re-ramp mature inboxes |
| Good enterprise ramp | **+4–5 every other day** from 15–20 toward ~190 | Provider settings; watch health |
| Rotation | **Every 2 weeks** | Standby **≥ 50%** of active (ideal **100%**) |
| Client volume floor | **1,500–2,000 / day** | Dedicated fleet per client |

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
2. Any domain under 2% 7-day total reply (OOO included)? → swap
3. Any domain bounce > 2% today (or spike)? → recovery ≥ 7 days
4. Warm-up still on for live inboxes?
5. Provider concentration / Azure creeping in? (Azure ≠ M365 — Outlook MX senders are Azure)
6. ESP matching — volume aligned to Best sender types? Recipient mix Google vs Outlook vs other?
7. Standby ≥ **50%** of active (ideal 100%) for swap + **2-week rotation**?
8. Dual ramp followed on new inboxes (`09`)?
9. Each client dedicated fleet at ≥ 1.5k–2k/day capacity?
10. List quality / bounce / complaint mix trending the wrong way?
11. Only then: offer / copy / angle / PCPL questions via the diagnostics map

Defaults: [`07-zs-infra-defaults.md`](07-zs-infra-defaults.md). Ramp: [`09-warmup-sending-ramp.md`](09-warmup-sending-ramp.md). Domain states: [`08-domain-health-rotation.md`](08-domain-health-rotation.md).
