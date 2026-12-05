# Warm-up ↔ Sending Ramp (Launch only)

**Dual ramp applies only at inbox launch** (first cold after ~14 days warm-up). Once an inbox has finished the step-up to **15 cold / 20 warm-up**, it stays there — do **not** re-run dual ramp on mature Google / Premium / M365 inboxes.

After ~14 days of warm-up, do **not** slam full cold volume. Preserve the volume the inbox already earned by **trading warm-up down as cold sending comes up**.

## Target practice (Google / Premium subdomain / real M365 → 15/day cold)

Launch-only temporary ramp. Fully ramped healthy Google/PI (and real M365 when tested) send **15 cold/day**.

**Not Azure.** Current Outlook/MX “Outlook” sending accounts in ZS PlusVibe are **Azure** (Inbox Kit), not Microsoft 365 — treat them under Azure rules, not this dual ramp.

Assume warm-up has already been at **15–20/day** for ~14 days.

1. **Cut warm-up and start cold together** so combined volume stays at or under what you already warmed to.
2. Example start:
   - Cold sending: **5/day**
   - Warm-up: **10/day**
   - Combined: **15/day** (under the ~20 you already proved)
3. **Every other day**, raise **both** by **+2**:
   - Sending: 5 → 7 → 9 → 11 → 13 → **15**
   - Warm-up: 10 → 12 → 14 → 16 → 18 → **20**
4. End state: cold at **15/day**, warm-up still on at **20/day** (warm-up never turns off — see destroyer #4).

**5–8/day** is only the mid-ramp band (roughly days while stepping from 5 toward 15). Do not leave mature PI stuck at 5–8.

### Anti-patterns (what we often do wrong)

- Jumping straight to **15 cold/day** after warm-up
- Starting **5 cold/day** but **leaving warm-up untouched** at 15–20 (combined spike above proven volume)
- Re-running dual ramp on **already launched** mature inboxes
- Applying this ramp to **Azure** Outlook senders

If you fail the dual ramp at launch, you are overloading a young inbox even when “only” sending 5 cold on top of full warm-up.

---

## Good Inboxes enterprise (provider settings — lightly tested)

- **Under 14 days old:** warm-up only — **no cold send**
- After ~14 days: start cold-capable volume around **15–20/day**
- Ramp about **+4 to +5 every other day** toward **~190/day**
- Settings currently come from the provider upload; ZS has **not** fully validated outcomes yet — treat as starting schedule, watch domain health while ramping

---

## Quick checklist before raising cold volume

- [ ] Combined (cold + warm-up) ≤ volume already sustained in warm-up
- [ ] Warm-up reduced when cold increased (regular Google/M365 path)
- [ ] Next step is **+2 / +2 every other day** until cold = 15 and warm-up = 20
- [ ] Bounce and 7-day **total** reply (OOO included) still healthy before the next step-up
