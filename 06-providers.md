# Inbox Providers (ZS)

Primary suppliers. Pair with ESP matching (`04-esp-matching.md`) and defaults (`07-zs-infra-defaults.md`).

## Ranking by mailbox type

| Sender type | Stance |
|---|---|
| **Google Workspace** | Best default wherever the route table allows |
| **Microsoft 365** | Best for Microsoft recipients; ZS wants to buy/test **real M365** next (not fully tested yet) |
| **SMTP** | Not in production today. If needed: **ND Media / ND Inboxes** had decent past results; plan **15–20/day** |
| **Azure** | Worst in every case ZS has run — **do not buy**. ZS Inbox Kit “Outlook” senders today **are Azure**, not M365 |

## What we actually pay

| Provider | ZS cost | What we use it for |
|---|---|---|
| **Premium Inboxes** | **$3.50 / inbox / mo** (Google + M365, including subdomain setup) | **Main fleet today** — mostly Google subdomain packs |
| **Inbox Kit** | **~$3.00 / inbox / mo** | Secondary / available Google + M365 path (skip their Azure) |
| **Good Inboxes** | **~$15.00 / inbox / mo** | Enterprise Google — 1 inbox/domain, ramp toward **~190/day**; ordered for testing |
| **Domains (.com)** | **$13–14** (forecast at **$14**) | Always include in procurement math |

## Premium Inboxes

- Site: [premiuminboxes.com](https://premiuminboxes.com/)
- Current ZS pattern: Google **subdomain setup** (~**30 inboxes** / root setup across subdomains), **15 sends/day per inbox** after dual ramp
- Also sells M365 at the same **$3.50** — use when we stand up Microsoft-heavy capacity
- Regular (non-subdomain) Google packing at ZS: **3 inboxes / domain**

## Inbox Kit

- Site: [inboxkit.com](https://www.inboxkit.com/)
- Cheaper per-inbox path (~$3)
- Offers Azure — **ignore Azure SKUs** for ZS buys

## Good Inboxes

- Site: [goodinboxes.com](https://www.goodinboxes.com/)
- Enterprise Google: start **15–20/day**, then **+4–5 every other day** toward **~190/day**, **1 inbox per domain** (provider upload settings; lightly tested)
- Use when you need high per-inbox Google capacity after ramp — not as a reason to skip ESP matching

## Buy decision order

1. Segment TAM by recipient ESP → required sender types
2. Prefer Google where allowed; add M365 when Outlook/Microsoft is material (ZS priority test)
3. Default replenishment vendor: **Premium Inboxes** unless Good Inboxes enterprise capacity is the point
4. Never fill gaps with Azure
5. Always price domains at **~$14** in the forecast unless you have a live quote

## Sequencer

Upload / send through **PlusVibe**. No hard cap on domains or inboxes per workspace — capacity is limited by health, ESP mix, and ramp, not by an arbitrary workspace ceiling.
