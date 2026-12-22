# Codex usage windows with Dot

One native Dot cloud task checks ChatGPT Plus and Pro usage, then optionally
sends one tiny included request to start an eligible idle usage window. It
archives the completed check chat and schedules the next check. Your computer
can be off. Use Default with Medium reasoning and ordinary speed in the
unified composer. If Medium isn't available or included, skip the send. Don't
substitute another reasoning level or pin a model. No separate Work controls are required. The Codex app remains separate. See [OpenAI’s unified composer guide](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt).

| What your account shows in Usage | What Dot checks |
| --- | --- |
| Plus with a five-hour limit and a weekly cap | Read both rows and use verified boundaries. Skip active windows; at 0% weekly, defer routine checks for that account until its verified weekly reset + two minutes. |
| Pro with a weekly limit only | Read the weekly allowance and verify the actual weekly boundary. |

Dot reads the live plan and allowances whenever an account is due for a check,
so a plan change takes effect on that check. With two Plus accounts, each follows the same five-hour
rules on its own window. One task schedules the next check from the earliest
verified boundary, with five-hour recovery for accounts that still need it.
If every configured account is verified weekly-capped on Plus, the same task
waits until the earliest weekly reset + two minutes; it does not poll capped
accounts every five hours. Other accounts continue independently. A confirmed
global reset or independently verified refill can prompt an immediate live
check before the weekly boundary. No banked reset is redeemed.

## Set up

1. Sign in to ChatGPT in Dot's cloud browser. For two accounts, add both through
   the normal account switcher. Give Dot the exact account emails and optional
   labels privately. One account is enough.
2. Give Dot the [controller prompt](prompts/CONTROLLER.md) and ask it to update
   your existing usage-check task or create one native cloud task. Schedule the
   first check for a verified eligible reset plus two minutes, or within five
   hours if sooner. If Usage shows an eligible idle window, you can run the
   first check now. Keep a five-hour fallback for accounts that need recovery;
   defer verified weekly-capped Plus accounts as described above.
3. Verify the saved task is enabled. Confirm its account list, next run, time
   zone, and that it can open Usage through the saved session. For two accounts,
   verify a round trip that leaves the original account active.

Use a saved sign-in session. If a session expires and OpenAI offers email
verification, Dot can use the matching connected Gmail mailbox when the
supported secure handoff is available. Authenticator and SMS challenges require
private user verification. Keep credentials, account identities and run
records out of this public repository.

## Reset alerts

For Tibo updates, set up one native Gmail New emails task using
[the email prompt](prompts/RESET_EMAILS.md). Use the exact sender
`alerts@notify.codex-reset.com` from the [Codex Reset tracker](https://codex-reset.com/).
A forecast and its later confirmation each get one update. A confirmed global report
triggers an immediate Usage check, including deferred weekly-capped accounts. A banked grant is reported as available only after
Dot verifies it in the matching account.

Use [the expiry prompt](prompts/EXPIRY_WARNINGS.md) for one native one-time task
that rearms itself for the next 72-hour or 24-hour reminder across your accounts.
Dot reads the actual expiry and checks whether the grant is still available.
See [OpenAI's reset guide](https://help.openai.com/en/articles/20001498-how-resets-work-in-codex).

When upgrading, edit the existing tasks and keep their saved attempts,
delivery receipts and inventory.

## Messages

Dot uses one short update per result. Edit **Default messages** in the task
prompts whenever you want to change the wording. Dot fills in the actual times,
time zones and account labels.

| Event | Example |
| --- | --- |
| Activation | Included usage window verified. Next run {time and zone}. |
| Forecast | Possible global reset. |
| Confirmation | Tibo confirmed a global reset. Checking your Usage. |
| Banked grant | Banked reset available on {account}. Expires {date, time and zone}. |
| Expiry reminders | 72-hour reminder. Banked reset expires {date, time and zone} if unused. The 24-hour reminder uses the same format. |

## Verify

- Watch a real scheduled wake. With an active window, check that Dot reads the
  correct allowance and keeps or updates the next run without sending.
- With 0% weekly on Plus, verify that a five-hour reset causes no Send or
  routine check for that account. Verify the saved weekly-boundary deferral,
  independent checks of other accounts, and immediate live recheck on an
  authenticated confirmed-global event. If all accounts are verified capped,
  verify the next ordinary wake is the earliest weekly reset + two minutes.
- With an eligible idle window, verify the exact completed `OK`, the exact
  archived chat and the saved next run. Count activation only when two live
  Usage reads at least 60 seconds apart agree on a new fixed reset consistent
  with the request. An Instant `OK` without a new fixed reset is not a pass.
- Check that a forecast and its confirmation each get one notice, redelivery is
  quiet, a banked grant only appears as available after an account check, and an
  expiry warning rearms the same task. Test the branches with examples and
  verify dispatch and delivery separately on genuine events.

### Previously verified

Earlier live runs verified saved-account switching and restoration, Plus and
Pro Usage reads, a plan transition, and fixed reset readbacks. They also
verified reset notices, banked inventory checks, expiry warnings, and expiry
task rearming.

In a manual Plus test on December 18, 2026, Default with Medium returned one
exact `OK` and started a new fixed five-hour window, confirmed by two Usage
reads 73 seconds apart. A prior Instant `OK` did not start a window. The
Medium test verifies manual activation only, not a scheduled run.

Dot stays on Default and uses included allowance only. It never buys credits,
redeems banked resets or retries an uncertain send.
