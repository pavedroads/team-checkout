# Decisions

What we chose, since when, and why. We don't rewrite a decision. A new one goes on top and names the old one. The inside of an app is not here: those reasons stand beside its code.

## Money goes back to the card it came from

**Since 25 December 2026.** Not to another card, and not in cash.

**Why:** a thief who may choose where the money goes needs no other trick. And so each refund has a payment behind it.

**We also looked at** a button "paid back in cash". The café would tell us about money that we never saw, and our books could not prove it.

## Our fee is 1.4 percent and 5 pence, rounded down

**Since 25 December 2026.** Of £10.00 we keep 19 pence, of £3.00 we keep 9.

**Why:** nobody can pay a part of a penny. Somebody has to lose it, and that is us.

**We also looked at** rounding to the nearest penny. Then some payments cost more than our price says, and a business that checks our sums is right to complain.

## A customer never waits for our books

**Since 24 December 2026.** `payments` answers the customer first. A worker writes the payment into the ledger a moment later.

**Why:** a café can sell while the ledger is down. The message waits, so nothing is lost.

**We also looked at** writing into the ledger first. It is easier to follow, but then two apps have to be well to sell one coffee.

## Refunds for 120 days, not 90

**Since 24 December 2026.** Customers get it with v1.1.0 of refunds. Until then the app says no after 90 days. It is one setting, the same for every business.

**Why:** with most cards a customer can complain to their own bank for about 120 days. As long as they can do that, the café can settle it here.

**We also looked at** staying at 90 days: then there is a month in which only the bank can help. And at no limit: after years the card is gone, and the refund fails.

## We never see a card number

**Since 24 December 2026.** The customer types it on the page of the card processor. We get a token, and it does not even pass through merchant-app.

**Why:** what we don't have can't be stolen from us.

**We also looked at** a card form of our own. It would look nicer, and every log and every copy of ours would need the care of a safe.
