# Inbox Providers (ZS)

Primary suppliers for sending infrastructure. Use with ESP matching (`04-esp-matching.md`) and forecasting (`05-infrastructure-forecasting.md`).

Public pricing moves — treat numbers below as **starting references**, then overwrite with the live quote before you buy.

## Ranking by mailbox type (ZS)

| Sender type | Stance |
|---|---|
| **Google Workspace** | Best default wherever the route table allows |
| **Microsoft 365** | Best for Microsoft recipients; also-works elsewhere when table says so |
| **SMTP** | Best/also-works per route table (with Google on Workspace/custom) |
| **Azure** | Worst overall — Avoid on Google Workspace + custom; only a budget fallback for Microsoft business |

## Premium Inboxes

- Site: [premiuminboxes.com](https://premiuminboxes.com/)
- What they sell: official **Google Workspace** and **Microsoft 365** inboxes; done-for-you DNS / sequencer upload / warm-up handoff; replacement inboxes
- Fit: primary for Google + M365 when you want managed setup
- Watch: bring-your-own domains on their standard flow; confirm current per-inbox price on the live pricing page before forecasting

Reference ballpark (public list, subject to change): roughly **~$2.80–$3.50 / inbox / mo** by volume tier.

## Inbox Kit (Inboxkit)

- Site: [inboxkit.com](https://www.inboxkit.com/)
- What they sell: **Google Workspace**, **Microsoft 365**, and **Azure** mailboxes; DNS automation; warmup; monitoring; sequencer export
- Fit: Google + M365 capacity; Azure SKUs exist but ZS should almost never buy them (ESP table + Azure-worst rule)
- Watch: Azure is billed per tenant — cheap unit math is not a reason to violate Avoid rows

Reference ballpark (public list, subject to change): Google/M365 about **~$2.50–$3.00 / mailbox / mo**; Azure about **~$30 / tenant / mo**.

## Good Inboxes

- Site: [goodinboxes.com](https://www.goodinboxes.com/)
- What they sell: **pre-warmed Google Workspace** inboxes (domains + auth + warmup handled); ready-to-send / pre-order flows into sequencers
- Fit: Google capacity with less ramp wait — useful when forecasting shows volume before a fresh 2-week ramp would finish
- Watch: Google-oriented inventory; still apply personal-Gmail → Google-only routing when allocating

## How to pick for a buy

1. Segment demand by recipient ESP → required sender types.
2. Prefer **Google** for every row where Best/Also-works includes it.
3. Buy **M365** to cover Microsoft business + personal Outlook Best routes.
4. Use **Good Inboxes** when you need Google that is already warmed.
5. Use **Premium Inboxes** / **Inbox Kit** for ongoing Google + M365 fleet.
6. Do **not** buy Azure to “fill volume” against personal Gmail, Google Workspace, or custom/self-hosted leads.

Update this file when ZS locks preferred SKUs, real unit costs, or a default inboxes-per-domain / sends-per-day table.
