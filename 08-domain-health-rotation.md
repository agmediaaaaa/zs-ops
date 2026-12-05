# Domain Health, Recovery & Rotation

Domain-level tracking beats sender-level numbers. Build and run decisions on **domains**, not vanity per-inbox charts.

## Goal

Know, continuously:

- Which domains are **in use**
- Which domains to **remove / swap out**
- Which domains to put into **recovery**
- Which domains sit in **standby** for next rotation

ZS does not fully run this tracker yet — this SOP is the operating model to implement and follow.

---

## Domain states

| State | Meaning | Can send cold? |
|---|---|---|
| **Ramp** | Inside warm-up / early ramp | Only per ramp schedule |
| **Active** | Healthy, carrying volume | Yes |
| **Standby** | Warmed buffer, not primary | Hold for swap / rotation |
| **Recovery** | Pulled for bounce or reputation | **No** cold outreach |
| **Retired** | Done — replace | No |

---

## Pull / recovery triggers

| Signal | Action |
|---|---|
| **7-day total reply rate < 2%** (OOO + human) | Pull domain from active → standby replacement if available → order replenishment if not |
| **Bounce > 2% in a day** | Domain → **recovery immediately** |
| **Sharp bounce spike** (even before a full-day close) | Same — recovery now |
| **Any spam complaint** | Same — recovery now |
| Bounce ~**4%+** | Serious — treat as infra/list emergency, not a soft watch |

Recovery rule:

- Stay out of outreach for **at least 7 days**
- Keep warm-up on
- Investigate bounce type (hard = data; sender = reputation / DNS / fingerprinting) and complaints
- After ≥ 7 days, if signals look good → move to **Standby** (not straight back to Active)
- Promote Standby → Active only when rotation / capacity needs it

---

## Rotation cadence

**Target:** rotate inboxes / domains **every 2 weeks** (every other week).

**Standby buffer:** **≥ 50% of active**; **ideal = 100%** so rotation can keep running and extend inbox life.

Why: continuous same-domain pressure burns placement; without standby you go dark ~**17 days** on replacement.

Current gap: ZS often has **no standby** and does not rotate. Closing that gap is part of infra forecasting, not optional hygiene.

---

## Domain reply tracker (build this)

Minimum fields per domain:

- Domain + sender type (Google / real M365 / SMTP / Azure — **do not label Azure as M365**)
- Provider (Premium / Inbox Kit / Good Inboxes / other)
- State (Ramp / Active / Standby / Recovery / Retired)
- Inboxes on domain
- Sends (1d / 7d)
- Replies (1d / 7d) + **7-day total reply rate (OOO included — this is the 2% metric)**
- Bounces (1d / 7d) + bounce % + hard vs sender split
- Last rotation date
- Notes (fingerprint, DNS, list issues)

Daily ops glance:

1. Any domain bounce **> 2% today**? → Recovery
2. Any Active domain **7-day total reply (w/ OOO) < 2%**? → Swap
3. Standby count enough for next rotation?
4. Any Recovery domain hitting day 7+ with stable signals (and no fresh complaints)? → **Standby**
5. Standby ≥ **50%** of Active (ideal **100%**)?

---

## Swap playbook (when 7-day total reply incl. OOO < 2%)

1. Stop assigning new volume to that domain
2. Move volume to **Standby** domains matched by ESP (Google→Google, etc.)
3. Mark pulled domain Recovery or Retired based on bounce/reputation picture
4. If Standby empty → expect **~17 days** to usable replacement; cut volume rather than overloading remaining domains
5. Do **not** “fix” a collapsing reply rate by rewriting the offer first — placement/domain health first
