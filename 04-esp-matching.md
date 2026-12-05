# ESP Matching — Route Sender Infra to Lead ESP

ESP matching works. Match sending infrastructure to where the lead’s mailbox runs. Do not treat all inboxes as interchangeable.

## ZS stance

- **Google is best in every case** where it is allowed by the route table.
- **Microsoft 365 ≠ Azure.** Real M365 is the preferred Microsoft sender stack. **Azure** (Inbox Kit Outlook MX) is worst in every case ZS has run.
- **Live ZS fact:** current “Outlook” **sending** accounts in PlusVibe are **Azure**, not M365. Do not call them M365, do not dual-ramp them as Google/M365, and prefer **0 cold** on them.
- Split volume across providers so one enforcement change cannot kill outbound (see destroyer #6).

## Route table (source of truth)

![ESP matching route table](assets/esp-matching-routing.png)

| Lead’s email runs on | Best | Also works | Avoid |
|---|---|---|---|
| **Personal Gmail** (`@gmail.com`) | Google | Nothing else | Everything else |
| **Google Workspace** (business) | Google, SMTP | Microsoft 365 | Azure |
| **Microsoft business** (Outlook) | Microsoft 365 | Google, SMTP, Azure *on a budget* | — |
| **Personal Outlook** (`outlook.com`, `hotmail.com`) | Microsoft 365 | — | — |
| **Custom or self-hosted** mail servers | Google, SMTP | Microsoft 365 | Azure |

## How to use this for allocation

1. Segment the lead list by recipient ESP (personal Gmail vs Google Workspace vs Microsoft business vs personal Outlook vs custom/other).
2. Assign **Best** sender stack first.
3. Use **Also works** only when Best capacity is short — never as the default for personal Gmail.
4. Never allocate Azure into Avoid rows.
5. For Microsoft business only: Azure is a last-resort budget filler, not primary capacity.

## Quick rules of thumb

- Personal Gmail → **Google only**
- Google Workspace → Google / SMTP preferred; M365 ok; **no Azure**
- Microsoft business → M365 preferred; Google / SMTP ok; Azure only if budget-forced
- Personal Outlook → **M365**
- Custom / self-hosted → Google / SMTP preferred; M365 ok; **no Azure**
