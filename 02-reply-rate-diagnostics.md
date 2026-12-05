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

- Bounce vs 2% daily / ~4% serious; **any spam complaint** → recovery
- Hard bounce vs sender bounce
- Domain-level 7-day **total** reply including OOO (**< 2%** → swap domain)
- List quality / negative signals
- Warm-up on; **launch-only** dual ramp followed (`09`) on new inboxes; provider mix (Azure ≠ M365); ESP matching vs live recipient mix

Do **not** rewrite the offer here first.

### High OOO + low human replies

Mail is landing (OOO proves placement). Targeting or clarity is wrong.

Check:

- Can a non-expert understand the ask in one pass?
- Is the list actually the ICP / situation you think it is?
- Score targeting lists; pull better sources if the pool is thin or wrong

### Good replies + low positive replies

People respond, but not positively. Look at **positives ÷ human replies** (share of replies that are positive). Separately track **PCPL** (below) for efficiency.

Check:

- Offer angle and positioning
- ICP fit
- Untapped data sources

### Good positive replies + few meetings

Check CTA clarity, follow-up speed, and friction. No calendar links in email 1 — schedule after they reply.

### Good meetings + poor closes

Outbound did its job. Review client sales process, qualification, and handoff quality.

---

## Definitions

- **OOO** — out-of-office (placement signal when elevated)
- **Human replies** — non-OOO replies
- **Total reply rate** — **all replies including OOO** / sends. The **2%** domain / scale target is this number, **not** human-only. Use **7-day total** for domain swap.
- **Positive replies** — interested / next-step replies
- **PCPL** — **sends ÷ positive replies** (emails needed per positive). **Lower is better.**
  - **< 400–500** = exceptionally good
  - **≤ 1,500–2,000** = max sustainable (aggressive offers may sit higher in this band)
  - **> 2,000** = not sustainable — investigate offer/angle/ICP after placement is clear
