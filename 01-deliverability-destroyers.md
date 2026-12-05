# Things That Destroy Your Deliverability

Hard rules. If a campaign is dying, check these before touching the offer.

## 1. Only watching sender-level numbers

Sender stats hide domain-level decay that tanks a campaign.

**Do:** watch domain-level health every time. Sender numbers alone are not enough.

## 2. Waiting for a campaign to suffer before swapping domains

The 7-day **total** reply rate (OOO + human replies) already told you to swap the day it dropped under **2%**.

**Do:** swap when the 7-day total reply rate (including OOO) falls under 2%. Do not wait for the whole campaign to collapse.

## 3. Swapping words with synonyms when copy gets fingerprinted

ESPs recognize structure. Synonym swaps do not beat fingerprinting.

**Do:** change the structure of the email when fingerprinting shows up — not just the words.

## 4. Turning warm-up off after launch

Warm-up keeps sending behavior stable for the life of the inbox.

**Do:** leave warm-up on after launch. It is not a pre-launch-only step.

## 5. Ramping a new domain in a few days

Default warm-up before serious sending is **~14 days** (Google / real M365 / Premium subdomain), then a **launch-only dual ramp** in `09` (cut warm-up as cold rises) until cold hits **15/day**. Dual ramp is **not** ongoing — mature inboxes stay at 15/20. Good Inboxes under 14 days = warm only; after that enterprise ramp **+4–5 every other day** from 15–20 toward ~190. **Azure ≠ M365** — ZS Outlook senders today are Azure; do not apply the Google/M365 dual ramp to them.

**Do:** respect the launch ramp. Do not jump to 15 cold/day or stack cold on full warm-up. Do not re-ramp healthy mature inboxes.

## 6. Running every inbox on 1 provider

When that provider changes enforcement, outbound stops instead of shifting volume.

**Do:** split sending across providers so one enforcement change cannot kill volume.

Also apply **ESP matching** (`04-esp-matching.md`): Google is best where allowed; Azure is worst and sits on Avoid for Google Workspace + custom/self-hosted.

## 7. Calendar links and attachments in email 1

More trust friction and worse deliverability.

**Do:** no calendar links or attachments in email 1. Send resources after they reply.

## 8. Treating every bounce the same

- **Hard bounce** → bad data
- **Sender bounce** → reputation, DNS, or fingerprinting

They get fixed differently.

**Do:** classify bounces before you “fix” anything.

## 9. Letting bounce rate creep past 2%

- **> 2% in a day** (or a sharp spike) → domain into **recovery immediately**; **no outreach for at least 7 days**
- **Any spam complaint** → same recovery pull
- **~4%** → treat as a serious issue
- Keep warm-up on while recovering; classify hard vs sender bounce before you “fix”
- After ≥ 7 days healthy → **Standby** first, not straight back to Active

## 10. Trusting spam placement tests

You can land in the inbox in a test and still get spammed in the real world.

**Do:** use placement tests as a signal, not proof. Real reply/bounce behavior wins.

## 11. Bad lists

Bad lists create more bounces, fewer replies, and more negative signals — all of which hit deliverability.

**Do:** treat list quality as a deliverability input, not just a targeting input.

## 12. Rewriting the offer when total reply rate collapses

Fix order:

1. Inbox placement
2. Offer
3. Copy

**Do not** jump to offer/copy while placement is broken.
