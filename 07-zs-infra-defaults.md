# ZS Infrastructure Defaults (Locked)

Canonical numbers from ops. Use these in every forecast unless a client brief explicitly overrides.

Sequencer of record: **PlusVibe**. No hard max on domains or inboxes per workspace.

Fleet model: **dedicated per client** (not a shared ZS pool).

Ops ownership: founder/ops owns pulls, buys, and health calls. **Slack** holds winner scripts/campaigns; **Airtable** holds positive leads, status, and follow-ups.

ESP detection: **Grokbot / Cursor** before send, and/or check ESP in **PlusVibe** after upload.

---

## Safe sends per day

| Inbox type | Safe daily send | Notes |
|---|---|---|
| Google (regular / Premium subdomain) | **15 / inbox** cold (**after launch dual ramp**) | Dual ramp is **launch-only** (`09`). Mature healthy Google/PI = **15**, not permanently 5–8 |
| Microsoft 365 (real M365) | **15 / inbox** cold | Same as Google for planning when we actually buy M365. **Not what ZS Outlook senders are today** |
| SMTP | **15–20 / inbox** | Not in use today; if used, prefer **ND Media / ND Inboxes** (past decent experience). Plan **15** unless vendor says otherwise |
| Azure (Inbox Kit Outlook MX) | **≤ 200 / domain / day** total; prefer **0 cold** | Cap is domain-level. **Do not buy Azure.** ZS “Outlook” sending accounts in PlusVibe today are **Azure**, not M365 — never label or ramp them as M365 |
| Good Inboxes Google enterprise | **< 14 days = warm only** (no cold). After 14d: start **15–20**, then **+4–5 every other day** toward **~190** | 1 inbox/domain; provider settings — lightly tested |

Cold ramp detail: [`09-warmup-sending-ramp.md`](09-warmup-sending-ramp.md).

---

## Inboxes per domain

| Setup | Inboxes / domain | Source |
|---|---|---|
| Regular Google | **3** | When not using subdomain packs |
| Microsoft 365 | **2–3** (plan **3**) | Not fully tested yet |
| Premium Inboxes subdomain pack | **~30 inboxes** across subdomains on one root setup | Still **15 cold/day per inbox** after dual ramp |
| Good Inboxes enterprise Google | **1** | High send-per-inbox product; under 14 days = warm only |

---

## Volume planning

- No fixed company-wide monthly send target. Size from:
  1. Client daily minimums
  2. That client’s TAM ESP mix (Outlook-heavy → more M365; Google-heavy → more Google)
- **Per-client bare minimum:** **1,500–2,000 emails / day**
- Capacity:

```
inboxes_needed_for_client ≈ ceil(target_daily_sends / safe_sends_per_inbox)
```

At 15/day: **1,500 → 100 inboxes**; **2,000 → ~134 inboxes**.

---

## Active / standby / rotation

**Current state (honest):** often **zero standby**; everything goes live immediately.

**Target practice:**

| Rule | Default |
|---|---|
| Standby buffer | **≥ 50% of active** inboxes; **ideal = 100%** (full rotate pair) |
| Rotation | Every **2 weeks** — doubles effective inbox life when buffer exists |
| New inventory | Park a share as standby; do not dump 100% into Active |

Empty standby ⇒ **~17 day** replacement lag. Forecast as red.

---

## Ramp schedules

| Stack | Schedule |
|---|---|
| Google / real M365 | **~14 days** warm-up, then **launch-only dual ramp**: cut warm-up as cold rises (+2 / +2 every other day) until cold **15** and warm-up **20** — see `09`. After that, hold 15/20 |
| Azure | No Google-style dual ramp. Prefer **0 cold**; if ever used, domain cap **≤ 200/day**. Not interchangeable with M365 |
| Good Inboxes enterprise | **< 14 days = warm only**. After 14d: start **15–20/day**, **+4–5 every other day** toward **~190** (provider settings) |

Anti-pattern: jump to 15 cold, add cold without reducing warm-up at launch, re-dual-ramp mature inboxes, or call Azure “M365/Outlook.”

---

## Costs (ZS actual)

| Item | Cost |
|---|---|
| Premium Inboxes — Google or M365 (incl. subdomain) | **$3.50 / inbox / mo** |
| Inbox Kit | **~$3.00 / inbox / mo** |
| Good Inboxes (enterprise Google) | **~$15.00 / inbox / mo** |
| Domain (.com) | **$13–14** (forecast **$14**) |

**Buy posture:** Premium Google subdomain = main; Good enterprise = under test; M365 = next test; Azure = never.

---

## Replenishment lead times

| Situation | Time to usable |
|---|---|
| No standby | **~17 days** (1–3 day upload + 14 day warm-up) |
| Standby ready | **Next day** |

Pull / buy triggers: 7-day **total** reply including OOO **< 2%**, bounce **> 2%/day** or spike, **any spam complaint**, new client 1.5k–2k/day, standby below **50%**.

---

## Metrics

| Metric | Definition | Notes |
|---|---|---|
| **PCPL** | **Sends ÷ positive replies** | Lower is better. Example: 5,000 sends / 5 positives = **PCPL 1,000** |
| Positive rate among replies | Positives ÷ human replies | Used in the feedback loop row “good replies + low positives” — **not** the same as PCPL |

### PCPL bands (locked)

| PCPL | Meaning |
|---|---|
| **< 400–500** | Exceptionally good |
| **≤ 1,500–2,000** | Max sustainable (some offers need more volume / are more aggressive) |
| **> 2,000** | Not sustainable — fix offer/angle/ICP/targeting (after placement is healthy) |

Aim under the sustainable ceiling. Celebrate sub-500. Do not keep pouring volume when PCPL is above 2,000.

---

## Quick capacity formulas

```
# Regular Google / M365 at 15 cold/day, 3 inboxes/domain
daily_per_domain ≈ 3 × 15 = 45

# Premium Inboxes subdomain pack
daily_per_subdomain_setup ≈ 30 × 15 = 450

# Good enterprise at full ramp
daily_per_enterprise_domain ≈ 1 × 190 = 190

# Client floors
inboxes_for_1500_day ≈ 100
inboxes_for_2000_day ≈ 134

# Standby buy (50% target)
standby_inboxes_needed ≈ ceil(0.5 × active_inboxes)
# Ideal rotate pair
ideal_standby_inboxes ≈ active_inboxes
```
