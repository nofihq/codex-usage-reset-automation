# Codex usage windows with Dot

One native Dot cloud task checks ChatGPT Plus and Pro usage, then optionally
sends one tiny Default / Instant text-only health check when eligible. It
archives the completed check chat and schedules the next check. Your computer
can be off. An Instant `OK` confirms the chat path works, not that a metered
window started. It uses the unified ChatGPT composer, not a separate Work tab
or Work model controls. The Codex app remains separate. See [OpenAI’s unified composer guide](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt).

| What your account shows in Usage | What Dot checks |
| --- | --- |
| Plus with a five-hour limit and a weekly cap | Read both rows and use verified boundaries; skip active windows and limiting caps. |
| Pro with a weekly limit only | Read the weekly allowance and verify the actual weekly boundary. |

Dot reads the live plan and allowances each time, so a plan change takes effect
on the next check. With two Plus accounts, each follows the same five-hour
rules on its own window. One task schedules the next check from the earliest
verified boundary, with a five-hour fallback.
See [OpenAI's Work and Codex usage guide](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex).

## Set up

1. Sign in to ChatGPT in Dot's cloud browser. For two accounts, add both through
   the normal account switcher. Give Dot the exact account emails and optional
   labels privately. One account is enough.
2. Give Dot the [controller prompt](prompts/CONTROLLER.md) and ask it to update
   your existing activation task or create one native cloud task. Schedule the
   first check for a verified eligible reset plus two minutes, or within five
   hours if sooner. If Usage shows an eligible idle window, you can run the
   first check now. Keep a five-hour repeating fallback.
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
A forecast and its later confirmation each get one update. A global report
triggers a Usage check. A banked grant is reported as available only after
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
| Health check | Default Instant check passed. Next run {time and zone}. |
| Forecast | Possible global reset. |
| Confirmation | Tibo confirmed a global reset. Checking your Usage. |
| Banked grant | Banked reset available on {account}. Expires {date, time and zone}. |
| Expiry reminders | 72-hour reminder. Banked reset expires {date, time and zone} if unused. The 24-hour reminder uses the same format. |

## Verify

- Watch a real scheduled wake. With an active window, check that Dot reads the
  correct allowance and keeps or updates the next run without sending.
- With an eligible idle window, verify the exact completed `OK`, the exact
  archived chat, the saved next run and the account’s actual Usage readback.
  Do not claim the check started a new metered window.
- Check that a forecast and its confirmation each get one notice, redelivery is
  quiet, a banked grant only appears as available after an account check, and an
  expiry warning rearms the same task. Test the branches with examples and
  verify dispatch and delivery separately on genuine events.

### Historical live verification (previous metered workflow)

- **Plus and account switching.** Repeated unattended cloud runs switched
  between saved Pro and Plus sessions and restored the starting account on
  successful round trips. The Plus runs started idle five-hour windows,
  received the exact `OK` from GPT-6 Luna, confirmed the reset on two reads
  more than a minute apart, archived the chat, and scheduled the next run.
  After a switch failed verification, the following scheduled run recovered
  without manual intervention.
- **Pro.** Scheduled checks verified the weekly allowance. A live smoke
  test within an active Pro week sent one included Luna request, verified
  the exact `OK`, archived the chat, and confirmed the weekly reset time on
  two reads.
- **Pro to Plus.** A scheduled check detected the plan change and read
  both accounts' live Plus five-hour and weekly limits. It skipped prompts
  while the two five-hour windows were active.
- **Reset alerts and reminders.** Dot's chat history records confirmed global
  reset notices, banked announcements matched to their source emails, and
  real 72-hour and 24-hour expiry warnings. Live Usage reads verified
  account-specific banked inventory and expiry dates. A scheduled expiry test
  verified that the same task rearms for its next reminder.

Dot stays on the plain Default / Instant path. It never buys credits,
redeems banked resets or retries an uncertain send.
