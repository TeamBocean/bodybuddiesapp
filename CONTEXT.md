# BodyBuddies domain glossary

## Session

A 45-minute appointment between one client and one trainer. A Session has one
canonical identifier, owner, trainer identifier, London-local start, UTC start
instant, and lifecycle status.

## Booking command

The authenticated server operation that creates, cancels, or renames a Session
and manages availability blocks. It owns the credit, overlap, schedule,
projection, and idempotency invariants. Mobile apps are adapters and never
mutate booking state directly.

## Trainer schedule

The recurring weekly availability for a trainer, plus dated overrides. It is
interpreted in the `Europe/London` business timezone.

## Availability block

A staff-created interval that prevents Session creation, including emergency
closures. A block reserves the same quarter-hour locks as a Session.

## Quarter lock

A deterministic Firestore document representing one occupied 15-minute period
for one trainer and local date. Three locks protect a 45-minute Session.

## Credit ledger entry

An immutable record of a credit charge, refund, purchase, or reward. User credit
balance remains a compatibility projection until every client reads the ledger.

## Booking projection

A rebuildable view of a Session used by legacy app queries. Projections are
written only by the Booking command module and are not independent sources of
truth.

## Notification outbox

One delivery record per event recipient. Its deterministic identifier makes
email retries idempotent per recipient.
