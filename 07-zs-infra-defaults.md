# ZS Infrastructure Defaults (Locked)

Canonical numbers from ops. Use these in every forecast unless a client brief explicitly overrides.

Sequencer of record: **PlusVibe**. No hard max on domains or inboxes per workspace.

---

## Safe sends per day

| Inbox type | Safe daily send | Notes |
|---|---|---|
| Google (regular / subdomain setup) | **15 / inbox** | Same cap whether 3-inbox domain or 13-subdomain pack |
| Microsoft 365 | **15 / inbox** | Same as Google for planning |
| SMTP | **15–20 / inbox** | Provider-dependent; plan **15** unless the SMTP vendor says otherwise |
| Azure | **≤ 200 / domain / day** total | Cap is domain-level, not per inbox. **Do not buy Azure** — worst experience in every case |
| Good Inboxes Google enterprise | Start **15–20**, ramp to **~190 / inbox** | 1 inbox per domain; ~6-week ramp to full |

---

## Inboxes per domain

| Setup | Inboxes / domain | Source |
|---|---|---|
| Regular Google | **3** | Premium Inboxes (current main fleet) |
| Microsoft 365 | **2–3** (plan **3**) | Not fully tested yet — treat as target when we stand up M365 |
| Google subdomain pack | **13** inboxes on one root domain, each on its own subdomain | Still **15 sends/day per inbox** |
| Good Inboxes enterprise Google | **1** | High send-per-inbox product |

---

## Volume planning

- There is **no fixed monthly send target**. Size infra from:
  1. Client daily minimums
  2. TAM / lead ESP mix (Outlook-heavy → more M365; Google-heavy → more Google / SMTP)
- **Per-client bare minimum:** **1,500–2,000 emails / day**
- Capacity math:

```
inboxes_needed_for_client ≈ ceil(target_daily_sends / safe_sends_per_inbox)
```

Example at 15/day: **1,500/day → 100 inboxes**; **2,000/day → ~134 inboxes**.

Shape the buy by ESP mix — do not blindly buy only Google if the TAM is Outlook-heavy.

---

## Active / standby / rotation (target practice)

**Current state (honest):** ZS and clients often run with **zero standby** and send on everything as soon as it is ready. That is bad practice.

**Target practice (SOP going forward):**

| Rule | Default |
|---|---|
| Standby buffer | Keep warmed backup domains/inboxes so a pull does not stop sending |
| Rotation | Rotate inboxes **every 2 weeks** (every other week) |
| New inventory | Do **not** dump every new domain straight into full volume — park some as standby |

If standby is empty, replacement lead time is **~17 days** (see replenishment). Forecast that as red.

---

## Ramp schedules

| Stack | Warm-up / ramp |
|---|---|
| Google (regular), M365, Azure | **~14 days** warm-up, then start sending slowly |
| Good Inboxes enterprise Google | After **~14 days** can start higher; continue ramp **~6 weeks** until ~190/day |

Do not compress fresh Google/M365 into a few days. Goal is stable placement, not fast scaling.

---

## Costs (ZS actual)

| Item | Cost |
|---|---|
| Premium Inboxes — Google or M365 (incl. subdomain setup) | **$3.50 / inbox / mo** |
| Inbox Kit | **~$3.00 / inbox / mo** |
| Good Inboxes (enterprise Google) | **~$15.00 / inbox / mo** |
| Domain (.com) for forecasting | **$13–14** (use **$14** when exact quote unknown) |
| Domain (.co / .pro) | Usually a few dollars less — still quote live when buying |

**Current buy posture**

- Main fleet: **Premium Inboxes**, mostly **Google subdomain** setup
- Ordered: **Good Inboxes** enterprise Google (test path toward ~190–200/day per inbox)
- Next test: **Microsoft 365** (never fully tested at ZS yet)
- Azure: do not buy

---

## Replenishment lead times

| Situation | Time to usable |
|---|---|
| **No standby** (order → upload to PlusVibe → warm-up) | **~1–3 days** setup/upload + **14 days** warm-up ≈ **~17 days** |
| **Standby ready** | Swap **next day** |

Triggers to buy / pull (beyond volume growth):

- Domain **7-day total reply < 2%** → pull domain (see domain health SOP)
- **Bounce > 2% in a day**, or a sharp bounce spike → domain into **recovery immediately**; **no outreach for at least the next 7 days**
- New client needing **1.5k–2k/day** minimum
- Standby empty before a rotation window

---

## Quick capacity formulas (with ZS defaults)

```
# Regular Google / M365 at 15/day, 3 inboxes/domain
daily_per_domain ≈ 3 × 15 = 45

# Google subdomain pack at 15/day, 13 inboxes
daily_per_subdomain_domain ≈ 13 × 15 = 195

# Good Inboxes enterprise at full ramp
daily_per_enterprise_domain ≈ 1 × 190 = 190

# Client minimum fleet (regular 15/day inboxes)
inboxes_for_1500_day ≈ ceil(1500 / 15) = 100
inboxes_for_2000_day ≈ ceil(2000 / 15) = 134
domains_at_3_inbox   ≈ ceil(inboxes / 3)
```

Always split the result by ESP matching before you place the order.
