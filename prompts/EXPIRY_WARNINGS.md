# Banked reset expiry reminders

Use one native one-time task across the owner's authorized Plus or Pro accounts.
Verify each exact identity and read its complete **Available** inventory on
setup, authenticated availability events or an owner request. Save the account,
each displayed expiry and zone, last verification time, and phase receipts in
this task's private instructions. Preserve the other account's records.
Use available grant identifiers. If the inventory does not supply them, group
by account, grant type and exact expiry, with count tracked separately so a
count change does not repeat a warning.

Schedule the earliest pending 72-hour or 24-hour warning on the same task. If
the expiry is shown to the minute, schedule one minute before the corresponding
deadline. At a real wake, check due phases against receipts. Recheck current
inventory when possible. Suppress an absent grant only after a complete
matching-account check. If the check fails, keep saved inventory and make the
notice conditional with its last verification time. For late discovery, send
one notice with the actual expiry and record the phases it covers. Skip expired
grants.

Save and read back a pending phase receipt before using the native completion
message as the only notice. Key each phase by account and grant. Preserve
delivered and uncertain phases on inventory refresh. Do not repeat a phase with
an unresolved outcome. Mark delivery only when supported evidence is available.

Rearm the same one-time task for the earliest future pending phase. Read back
the exact date, time zone and enabled state. A one-time task can become disabled
as it dispatches. Rearm from that occurrence, respecting an explicit owner
pause. When no phases remain, record completion. Never redeem a grant or change
the separate usage-check timer.

## Default messages

Use the applicable phase and an actual expiry time with its time zone.
The owner can edit the wording here.

- 72-hour reminder. Banked reset on {account} expires {expiry} if unused.
- 24-hour reminder. Banked reset on {account} expires {expiry} if unused.

When a check fails, add “Last verified {date and time}.” For a late discovery,
say when it expires and omit a lead time that no longer applies.
