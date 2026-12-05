# Infrastructure Forecasting

The planner answers: can we send the required volume safely this month, with the right ESP mix, enough standby, and a clear buy list?

Work the sections in order. ESP matching (`04-esp-matching.md`) drives provider allocation. Destroyers (`01-deliverability-destroyers.md`) cap how hard you push (2-week ramp, warm-up stays on, multi-provider, domain swap under 2% 7-day reply).

## Inputs you must collect

| Input | Meaning |
|---|---|
| Expected monthly sends | Total cold emails planned this month (all clients / campaigns in scope) |
| Lead ESP mix | % of leads on personal Gmail / Google Workspace / Microsoft business / personal Outlook / custom |
| Safe sends per inbox / day | Current ZS cap by inbox type (set in ops; do not invent under pressure) |
| Inboxes per domain | Current packing rule (keep deliverability-safe; do not densify to “save money”) |
| Active inboxes | Connected, warmed, sending (or ready to send) |
| Standby inboxes | Warmed buffer not yet carrying primary volume |
| Domains in ramp | New domains still inside the ~2-week ramp — **not** full usable capacity |
| Unit costs | Domain cost, inbox cost by provider/type (see `06-providers.md`) |
| Replenishment lag | Days from order → usable (setup + ramp). Default: treat fresh domains as **+14 days** before full capacity |

Until ZS publishes hard per-inbox daily caps in this repo, mark every capacity number as **assumption** in the forecast output.

---

## 1. Current usable sending capacity

Usable capacity is only **active, fully ramped** infra — not standby, not mid-ramp.

```
usable_daily_sends =
  sum over active inboxes:
    safe_sends_per_day(inbox_type)

usable_monthly_sends ≈ usable_daily_sends × sending_days_per_month
```

- Exclude domains still in the 2-week ramp (or count them at a reduced ramp schedule if you have one).
- Exclude paused / recovering / replacement-pending inboxes.
- Split capacity by **sender type** (Google / M365 / SMTP / Azure) so ESP matching can consume it.

Output:

- Usable daily + monthly sends (total)
- Usable by sender type
- Headroom vs expected monthly volume

---

## 2. Active vs standby infrastructure

| Bucket | Definition | Role |
|---|---|---|
| **Active** | Live in campaigns (or assigned to go live this week) | Primary volume |
| **Standby** | Warmed, healthy, not carrying primary volume | Swap buffer when a domain’s 7-day reply drops under 2%, or when bounce/reputation forces rotation |
| **Ramp / not ready** | New or recovering | Not usable capacity yet |

Track counts for: domains, inboxes, and sender type (Google / M365 / SMTP / Azure).

Rule of thumb for forecasting: plan standby so a domain swap does not stop sending. If standby is empty, procurement is already late.

---

## 3. Expected monthly sending volume

```
expected_monthly_sends = sum of planned campaign volumes in scope
```

Also compute:

```
required_daily_sends ≈ expected_monthly_sends / sending_days_per_month
```

Compare to usable capacity. If required > usable, you need more infra **or** you cut volume — do not silently over-send.

---

## 4. Required additional inboxes and domains

```
send_gap_daily = max(0, required_daily_sends − usable_daily_sends)

additional_inboxes ≈ ceil(send_gap_daily / safe_sends_per_inbox_day)

additional_domains ≈ ceil(additional_inboxes / inboxes_per_domain)
```

Then add:

- **Standby top-up** — if standby is below your buffer target, buy that too
- **Ramp lag** — if volume is needed before +14 days, you need pre-warmed stock or you slip the send plan
- **ESP-shaped demand** — do not buy only “cheapest” inboxes; buy the sender types the lead mix requires (next section)

---

## 5. Provider allocation (ESP matching)

1. Take expected volume × lead ESP mix → **sends needed per recipient ESP**.
2. Map each recipient ESP to Best / Also works / Avoid (`04-esp-matching.md`).
3. Allocate usable + planned buys so Best capacity covers Best demand first.
4. Flag any planned Azure use that hits an Avoid row — kill it.
5. Prefer Google where the table allows; never concentrate 100% of volume on one provider.

Output a matrix:

| Recipient ESP | Planned sends | Assigned sender type | Coverage | Gap to buy |
|---|---|---|---|---|

---

## 6. Procurement cost

```
procurement_cost =
  (new_domains × domain_unit_cost)
  + (new_inboxes × inbox_unit_cost_by_provider)
  + setup / pre-warm premiums if any
  + first-period renewals if billed up front
```

Break cost by provider (Premium Inboxes / Inbox Kit / Good Inboxes) and by sender type (Google / M365 / SMTP / Azure).

---

## 7. Expected cost per 1,000 delivered emails

Prefer **delivered**, not just sent:

```
cost_per_1k_delivered =
  (period_infra_cost / delivered_emails) × 1000
```

Where:

```
period_infra_cost = inbox renewals + domain renewals + attributed procurement amortized for the period
delivered_emails = sends × (1 − bounce_rate)   # refine with real delivery/placement when you have it
```

If you only have sends, label it **cost per 1k sent** and do not call it delivered.

Also report by sender type when mix differs — Azure “cheap” unit cost often loses once Avoid routes and weak placement are priced in.

---

## 8. Replenishment requirements

Replenishment is continuous, not a one-time buy.

Plan for:

| Trigger | Action |
|---|---|
| Domain 7-day total reply **< 2%** | Swap to standby; order replacement domain/inboxes |
| Bounce rate **> 2%** (investigate); **~4%** serious | Pause/repair; replace bad data or bad infra as classified |
| Inbox suspended / fingerprinting / sender bounce cluster | Pull from standby; reorder |
| Standby below buffer target | Buy before you need it |
| Volume forecast up next month | Order early enough for **2-week ramp** (or pay for pre-warmed) |

```
replenishment_lead_time_days ≈ order_to_setup + ramp_days
```

Default ramp_days = **14**. If lead time > when volume is needed, the forecast is already red.

---

## Forecast output checklist

Every forecast should state:

1. Current usable capacity (total + by sender type)
2. Active vs standby vs ramp counts
3. Expected monthly volume vs capacity (gap)
4. Additional inboxes + domains to buy (ESP-shaped)
5. Provider allocation plan (Best-first routing)
6. Procurement cost
7. Cost per 1k delivered (or explicitly per 1k sent)
8. Replenishment / buffer actions and lead times

If any Avoid-route Azure (or non-Google into personal Gmail) appears in the plan, the forecast fails review.
