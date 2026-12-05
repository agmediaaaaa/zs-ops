# Infrastructure Forecasting

The planner answers: can we hit client daily volume safely, with the right ESP mix, enough standby, and a clear buy list?

Work in order. Defaults live in [`07-zs-infra-defaults.md`](07-zs-infra-defaults.md). ESP matching: [`04-esp-matching.md`](04-esp-matching.md). Domain pull/recovery: [`08-domain-health-rotation.md`](08-domain-health-rotation.md).

## Inputs

| Input | ZS default / source |
|---|---|
| Client daily minimum | **1,500–2,000 sends / day / client** (bare minimum) |
| Lead ESP mix | From that client’s TAM **and live PlusVibe recipient provider mix** (Google vs Outlook vs other) — no guessed global %; Outlook-heavy → buy **real M365**, Google-heavy → more Google |
| Safe sends / inbox / day | Google **15**, real M365 **15**, SMTP **15–20**, Good enterprise ramp to **~190**, Azure avoid (**ZS Outlook senders today = Azure**, not M365) |
| Inboxes / domain | Google regular **3**, M365 **2–3**, Premium subdomain pack **~30**, Good enterprise **1** |
| Domain unit cost | **$14** (.com forecast) |
| Inbox unit cost | Premium **$3.50**, Inbox Kit **~$3**, Good **~$15** |
| Replenishment lag | **~17 days** with no standby; **next day** with standby |
| Standby target | **≥ 50%** of active (ideal **100%**) |
| Fleet model | **Dedicated per client** |
| Sequencer | **PlusVibe** |
| ESP detection | Grokbot / Cursor and/or PlusVibe after upload |

---

## 1. Current usable sending capacity

Only **Active, fully ramped** inboxes count. Exclude Ramp, Recovery, and empty Standby (standby is buffer, not primary capacity).

```
usable_daily_sends =
  sum over active inboxes: safe_sends_per_day(inbox_type)

# Examples with ZS defaults
# regular Google/M365 domain: 3 × 15 = 45/day
# Premium subdomain pack:    ~30 × 15 ≈ 450/day
# Good enterprise (full):    1 × 190 = 190/day
```

Split usable capacity by sender type (Google / M365 / SMTP) for ESP matching.

---

## 2. Active vs standby

| Bucket | Role |
|---|---|
| **Active** | Carrying client volume |
| **Standby** | Warmed swap buffer for rotation + 2% reply / bounce pulls |
| **Ramp** | Inside 14-day (or Good ~6-week) ramp — not full capacity |
| **Recovery** | Bounce/reputation pull — **no cold send for ≥ 7 days** |

**Target:** standby **≥ 50%** of active (ideal **100%**); rotate about every **2 weeks**.  
**Current gap:** often **zero standby** — forecasts must call this out, buy buffer, and price the **~17 day** blind spot.

---

## 3. Expected sending volume

ZS does not use a single company-wide monthly send number. Plan from:

```
required_daily_sends =
  sum over clients: max(client_target_daily, 1500)   # 2000 when that’s the brief
```

Shape by TAM ESP mix before buying. Compare required daily to usable daily. If required > usable, buy or cut — do not over-send.

---

## 4. Required additional inboxes and domains

```
send_gap_daily = max(0, required_daily_sends − usable_daily_sends)

# Pick the inbox type you’re buying
additional_inboxes ≈ ceil(send_gap_daily / safe_sends_per_inbox)

additional_domains ≈ ceil(additional_inboxes / inboxes_per_domain_for_that_setup)
```

Then add:

- Standby top-up to **≥ 50%** of active (ideal **100%**) — buy buffer, not only active
- Ramp lag (Good enterprise needs ~6 weeks to full 190; regular Google/M365 ~14 days before serious volume)
- ESP-shaped demand (Outlook TAM ≠ all-Google buy)

Quick client floors at 15/day:

| Daily target | Inboxes needed | Domains @ 3/inbox |
|---|---|---|
| 1,500 | 100 | ~34 |
| 2,000 | 134 | ~45 |

---

## 5. Provider allocation (ESP matching)

1. Break required sends by recipient ESP from the TAM
2. Assign Best sender type first (`04-esp-matching.md`)
3. Prefer Google where allowed; add M365 when Microsoft recipients are material (ZS wants this tested)
4. Reject Azure
5. Prefer Premium for standard Google/M365; Good Inboxes when the point is high per-inbox Google after ramp

---

## 6. Procurement cost

```
procurement_cost =
  (new_domains × 14)                          # or live quote
  + (premium_inboxes × 3.50 × months_prepaid)
  + (inbox_kit × 3.00 × months_prepaid)
  + (good_inboxes × 15.00 × months_prepaid)
```

Always break out by provider and sender type.

---

## 7. Cost per 1,000 delivered

```
delivered_emails ≈ sends × (1 − bounce_rate)
cost_per_1k_delivered = (period_infra_cost / delivered_emails) × 1000
```

Period infra cost = inbox renewals + domain renewals + amortized new buys.  
If bounce data is missing, label the metric **cost per 1k sent**.

---

## 8. Replenishment

| Trigger | Action |
|---|---|
| New client / volume up | Buy ESP-shaped capacity early enough for ramp |
| 7-day domain **total** reply (OOO + human) **< 2%** | Swap to standby; reorder if buffer thin |
| Bounce **> 2%/day**, spike, or **any spam complaint** | Domain → recovery ≥ 7 days → then **Standby** if healthy |
| Rotation every **2 weeks** | Needs standby or you go dark |
| No standby today | Expect **~17 days** (1–3 day upload + 14 day warm-up) to usable |

```
replenishment_lead_time_days =
  with_standby → ~1
  without_standby → ~17
```

---

## Forecast output checklist

1. Usable capacity (total + by sender type)
2. Active vs standby vs ramp vs recovery counts
3. Required daily volume (per client mins) vs capacity
4. Additional inboxes + domains (ESP-shaped)
5. Provider allocation (Premium / Good / Inbox Kit — no Azure)
6. Procurement cost (use ZS unit costs)
7. Cost per 1k delivered (or sent)
8. Replenishment lead time and standby gap

Fail the forecast if Azure appears, if personal Gmail is routed off Google, or if standby is zero with no buy to fix it.
