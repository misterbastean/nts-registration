# Capacity, confirmation, and waitlist mechanics (v1)

The Guest and Volunteer state machines, the cap check at submission, how the waitlist behaves, how
Role assignments consume and release capacity, and the record of who changed a state and when.
Resolved on [Capacity, confirmation, and waitlist mechanics](https://github.com/misterbastean/nts-registration/issues/8).

Scope: states, transitions, and capacity accounting. Answer storage is
[Registration schema and answer storage](https://github.com/misterbastean/nts-registration/issues/13);
notifications, reporting columns, and admin screens are other tickets.

Every state change is a **Staff action** unless marked *automatic*, and every one is recorded (see
*The Staff action log*). Automatic means the portal decides it inside the submission transaction; every
other transition is a person in the admin UI.

## Guest states

A Guest is `confirmed`, `waitlisted`, or `withdrawn`. There is no `submitted` state: the submission and
the cap decision are one transaction, so a Guest is never sitting in a queue waiting for Staff to clear
them.

| From | To | Who | Rule |
| --- | --- | --- | --- |
| — | `confirmed` | *Automatic* | Submission lands while confirmed Guests < Guest cap. |
| — | `waitlisted` | *Automatic* | Submission lands at or past the Guest cap. |
| `waitlisted` | `confirmed` | Staff | **Promotion.** Always manual, and **always allowed past the cap** — the cap gates submission, never promotion. |
| `confirmed` | `withdrawn` | Staff | A caretaker phoned in a cancellation. Frees a seat and a T-shirt count. |
| `waitlisted` | `withdrawn` | Staff | The family gave up while waiting. |

- **No demotion.** Lowering the cap below the confirmed count blocks new confirmations and changes
  nothing about who is coming. If Staff need room, they withdraw a Guest deliberately.
- **Withdrawal is per Guest.** An Agency submission is a paperwork unit, not an indivisible one: one
  Guest from a house can leave without the others. Withdrawing a whole submission means withdrawing
  each Guest.
- A withdrawn Guest is kept, excluded from the confirmed count, and so stops consuming a seat.
- Buddy pairing is specified elsewhere; a withdrawn Guest can hold no pairing, and the pairing rules
  follow the same shape once that ticket settles them.

### The submission transaction

1. **Registration closed?** The public forms reject the submission with the closed notice. Nothing is
   stored.
2. **Cap check, serialized.** The check and the insert take a lock that makes two simultaneous
   submissions at the cap boundary impossible to interleave: exactly `Guest cap − confirmed` submissions
   confirm; the rest are waitlisted.
3. **The loser is waitlisted, never rejected.** A submission that loses a race is stored and waitlisted
   at the next position. The form never turns a family away because their request arrived a moment
   late.
4. **Agency submissions are all-or-nothing.** If a coordinator submits four Guests with two seats left,
   **all four** are waitlisted — the house stays together. The whole submission decided as one unit,
   split never.
5. **Staff-entered Guests take the same gate** — see *Staff-entered submissions*.

### What the Guest is told

The confirmation screen states the outcome: confirmed, or on the waitlist. **No position number is
shown** — position moves as Staff promote and withdraw, and a Guest has no account to see it update.
Detection of that change is the notification ticket's business.

## Volunteer states

A Volunteer is `submitted`, `pending`, `confirmed`, `not cleared`, or `withdrawn`. A Volunteer is never
waitlisted: Red Carpet is uncapped, so there is always somewhere to place one.

| From | To | Who | Rule |
| --- | --- | --- | --- |
| — | `submitted` | *Automatic* | Every submission lands here. It is a queue of submissions Staff have not acted on. |
| `submitted` | `pending` | Staff | Staff accept the submission. `pending` names its holder: a **background check** for an adult, a **guardian signature** for a minor. |
| `pending` | `confirmed` | Staff | The wait is satisfied — the check cleared, or the guardian signed. |
| `pending` | `not cleared` | Staff | The background check came back failed. Kept, excluded from counts. Unreachable for minors. |
| `not cleared` | `pending` | Staff | A **new** check has been requested (identity mismatch, re-run). Not a dead end. |
| `submitted`, `pending`, or `confirmed` | `withdrawn` | Staff | The Volunteer dropped out. Assignments release, so their Role seats come back. |
| `withdrawn` | `submitted`, `pending`, or `confirmed` | Staff | They called back and are available again. Staff choose the state they rejoin at. Assignments are **not** restored; Staff reassign. |

- **`withdrawn` is not terminal.** Plans change back. Reinstatement is a Staff action to whichever state
  is true: a fresh submission they never looked at (`submitted`), a check still outstanding (`pending`),
  or a cleared Volunteer (`confirmed`).
- **No transition from `confirmed` to `not cleared`.** One check gates confirmation; it is not re-run
  against confirmed Volunteers.
- A Volunteer who never returns is left `withdrawn`, excluded from coverage counts.

## Role assignments and slot accounting

A **Role assignment** is Staff pairing a Volunteer with a Role, and it is the only thing that consumes a
Role's capacity. **Role interest** still never reserves anything.

- **Assignments are allowed at `submitted`, `pending`, and `confirmed`.** Staff may claim a seat for a
  Volunteer they have not finished processing, so a promising submission is not blocked by a busy week.
- **An assignment consumes its slot regardless of the Volunteer's state.** The seat is held from the
  moment Staff assign, not from confirmation.
- **Leaving releases.** A Volunteer moving to `not cleared` or `withdrawn` has **every** assignment
  released automatically, so the slots return immediately. A reinstated Volunteer is reassigned by hand.
  Staff may also unassign a standing Volunteer at any time.
- **A Volunteer may hold several Roles.** Each assignment decrements its own Role's cap independently.
  Buddy is a Role like any other; the additional one-to-one pairing to a Guest is separate and does not
  consume a Role seat.
- **Full is computed, never stored.** A Role shows disabled as **Full** when its assignment count
  reaches its cap; it re-enables by itself the moment assignments drop below the cap, and an uncapped
  Role never shows Full. A Role above a Volunteer's age still shows disabled with its minimum age.

## Registration open and close

- `Registration open/close` is the Event's manual Staff flag. While closed, the public forms reject
  submissions with the closed notice and store nothing. Nothing closes on a timer, and there is no
  draft: a half-finished form leaves no record.
- **Reopening resets nothing.** There is no remembered "was full" state to clear — Full is computed from
  live assignment counts, so Roles re-enable on their own if seats came free while registration was
  closed.
- **The waitlist keeps its order** through a close and reopen, because order is submission order. The
  order is guidance for Staff, not a promotion algorithm: promotion is always manual.

## The waitlist

The waitlist is the ordered list of `waitlisted` Guests, oldest submission first, tie-broken by record
id. It exists to tell Staff who has been waiting longest — nothing promotes automatically.

- **Promotion is always a Staff action**, one Guest at a time, and may exceed the cap. The portal never
  picks the next Guest.
- Because Staff choose, a group that no longer fits can simply be passed over: order is the default, not
  a constraint, and the note on the action records why.
- Staff-entered and public submissions share one order; there is no separate line for Staff-entered
  Guests.
- The waitlist applies to Guests only. There is no Volunteer waitlist, by design.

## Staff-entered submissions

Staff may enter a Guest themselves — the phone call, the walk-in, the flat form a caretaker could not
fill in.

- **Provenance is recorded on the submission**: the Staff account that entered it (null for a public
  submission), the entry channel, and the time. Reporting can tell a Staff-entered Guest from a public
  one, and the answer to "who typed this in?" is never a guess.
- **The media release is still captured**, and still append-only. The acceptance record gains a
  **channel** (online, in person, phone, paper) and the Staff member who recorded it, alongside the
  signer name as given. A correction is a new acceptance citing the new channel, exactly as the
  re-signature flow does it.
- **Capacity is unchanged.** A Staff-entered Guest auto-confirms while the cap has room, is waitlisted
  when it is full, and exceeds the cap only through the same Staff override that promotes anyone else.
- **Open/close gates the public forms; it does not gate Staff.** Staff can still enter a Guest while
  registration is closed — the closed flag stops the public, and the Staff who could reopen it are the
  same people entering the record.

## The Staff action log

Every state change is a row, Guests and Volunteers alike:

| Field | Meaning |
| --- | --- |
| Subject | Which Guest or Volunteer, and which kind. |
| From state, to state | The transition, so the machine's history is legible without guessing. |
| Staff member | The account that made the change. Null for automatic transitions. |
| At | Timestamp. |
| Note | Optional free text: why a Guest was confirmed past the cap, why a group was skipped, why a check was re-run. |

- **Automatic transitions are logged too**, with no Staff member — that is what makes "was this a Staff
  decision or the cap?" answerable later.
- **Role assignment churn is not logged.** The log is state; an assignment released *because* a
  Volunteer landed on `not cleared` is explained by the transition row. A per-assignment audit trail is
  a separate decision, and this spec does not take it.
- The log is append-only, like the media release acceptances.

## Settled edge cases

| Edge case | Answer |
| --- | --- |
| Two submissions race at the cap boundary | Serialized check; exactly the free seats confirm, the loser is stored and waitlisted. No rejection, no position number on screen. |
| A confirmed Guest withdraws | Seat frees; **nothing** auto-promotes. Staff promote manually and may exceed the cap. |
| Registration closed, then reopened | Nothing resets. Full Roles re-enable from live counts; waitlist keeps submission order. |
| A confirmed Volunteer's check fails | `not cleared`, kept, excluded from counts; **not terminal** — a new check returns them to `pending`. |
| Assign a Role to a Volunteer still `pending` | Allowed, and allowed from `submitted` too; the slot is consumed from assignment, released if they later reach `not cleared` or `withdrawn`. |
| What a Staff-entered Guest records | The entering Staff account, channel, and time on the submission; the normal media release acceptance with channel and recording Staff member; the same cap gate. |
| An Agency submission at partial capacity | All Guests waitlisted together — never split. |
| One Guest leaving an Agency submission | Per Guest; the rest of the submission stands. |
| A Volunteer drops out | `withdrawn`, assignments released; reversible to `submitted`, `pending`, or `confirmed` if they return. |

## Not decided here

- Notification content and timing — waitlist notice, promotion, background-check follow-up (on the map's
  *Not yet specified*).
- The admin review and assignment screens, and how the waitlist and state log are presented
  ([Admin surfaces, staff permissions, and sign-in](https://github.com/misterbastean/nts-registration/issues/12)).
- Reporting columns and filters, including whether Staff-entered submissions are a cut
  ([Reporting requirements and exports](https://github.com/misterbastean/nts-registration/issues/9)).
- Buddy pairing mechanics, including what happens to a pairing when a Guest withdraws.
- Answer storage and the concurrency mechanism itself — the lock or isolation level behind the cap
  check ([Registration schema and answer storage](https://github.com/misterbastean/nts-registration/issues/13)).
