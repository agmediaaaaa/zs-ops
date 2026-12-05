# Central Performance Feedback Loop

Decision framework for weak campaigns. Match the **observed result** → run that **investigation** only. Do not skip upstream layers.

![Performance feedback loop](assets/performance-feedback-loop.png)

## Framework

| Observed result | Investigation |
|---|---|
| **Low replies + high OOO** | Check deliverability, bounce rates, and list quality |
| **High OOO + low human replies** | Review targeting and copy clarity |
| **Good replies + low positive replies** | Review offer, angle, and ICP |
| **Good positive replies + few meetings** | Review CTA and follow-up |
| **Good meetings + poor closes** | Review client sales process and lead qualification |

## Fix order (non-negotiable)

Work top → bottom of the funnel. Placement before offer before copy before CTA before blaming the client’s close rate.

When **total reply rate** collapses specifically:

1. Inbox placement / infra / lists
2. Offer / angle / ICP
3. Copy structure (not synonym swaps)

---

## Row detail

### Low replies + high OOO

Infra / list until proven otherwise.

Check:

- Bounce vs 2% daily / ~4% serious (`01` / `03` / `08`)
- Hard bounce vs sender bounce
- Domain-level 7-day reply (**< 2%** → swap domain)
- List quality / negative signals
- Warm-up on, provider mix, ESP matching

Do **not** rewrite the offer here first.

### High OOO + low human replies

Mail is landing (OOO proves placement). Targeting or clarity is wrong.

Check:

- Can a non-expert understand the ask in one pass?
- Is the list actually the ICP / situation you think it is?
- Score targeting lists; pull better sources if the pool is thin or wrong

### Good replies + low positive replies

People respond, but not positively. ZS floor: **PCPL (positive / replies) ≥ 15–20%**.

Check:

- Offer angle and positioning
- ICP fit (right people, wrong pitch still kills positives)
- Untapped data sources for better-fit segments

### Good positive replies + few meetings

Interest exists; conversion to booked time fails.

Check:

- CTA clarity and ask size
- Follow-up speed and sequence after a positive
- Friction (calendar in email 1 is banned for deliverability — send scheduling **after** they reply)

### Good meetings + poor closes

Outbound did its job. Downstream is the bottleneck.

Check:

- Client sales process / show rate handling
- Lead qualification vs what was promised in the email
- Handoff quality (notes, ICP match, urgency)

---

## Definitions

- **OOO** — out-of-office (placement signal when elevated)
- **Human replies** — non-OOO replies
- **Total reply rate** — all replies / sends (use **7-day** for domain swap)
- **Positive replies** — interested / next-step replies
- **PCPL** — positive / replies (floor **15–20%** until redefined)
