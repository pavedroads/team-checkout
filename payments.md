# payments

Takes a customer's card payment, and knows what became of it.

## It fails. What now?

1. **A new version in the last days?** `pave app status payments` says so. Then go back first. You need no approval:

    ```sh
    pave release rollback payments --reason "calls fail"
    ```

    Pave says that there is no earlier version? That is so as long as only v1.0.0 was live. Then stop what does harm: `pave app pause payments`.

2. **The card processor is down?** Then refunds has trouble too, and one alarm names them all. We can mend nothing here. Watch until it is back.

3. **The card page does not open?** Then it is [merchant-app](https://github.com/pavedroads/team-merchants/blob/main/merchant-app.md), not this app.

4. **Customers can pay, but `recorder` waits?** Only our books are late, and no money is lost. Look at [ledger](https://github.com/pavedroads/team-settlement/blob/main/ledger.md). The ledger has to be back before 02:30, when the payout file leaves.

5. **None of these?** Open [the runbook](https://github.com/pavedroads/payments/blob/main/docs/when-it-fails.md), beside the code.

A declined card is not a failure. The bank of that card said no.

## What people notice

| What is wrong | The customer | The business |
|---|---|---|
| `api`, or the card processor | can't pay by card | takes cash, or loses the sale |
| `api` is slow | waits. A second tap changes nothing | has a longer queue |
| `recorder` | nothing | nothing by day. After 02:30 this money comes one working day later |

**Was a payment taken or not?** Look at the list in merchant-app before the card is used again. `asked` means that the bank has not answered yet. We ask again by ourselves, and the money is taken once at most.

## Who calls it, and whom it calls

| Who | Way | What for |
|---|---|---|
| everybody | in, may `pay` | the browser of a customer pays |
| merchant-app | in, may `read` | shows a business its payments |
| refunds | in, may `read` | finds the payment behind a refund |
| card processor | out | takes the money from the card |
| ledger | out, from `recorder` only | writes each payment into the books |

## How a payment goes

1. The customer types the card on the page of the card processor. The browser gets a token.
2. The browser gives the token and the amount to `api`. It writes the payment down, and asks the card processor.
3. The customer sees the answer: `taken`, `declined`, or `asked` while the bank is late.
4. `recorder` writes it into the ledger, a moment later.

## Good to know

- Money is a whole number of pence: 1250 is £12.50. One payment is between 1 penny and £10,000.
- A small program of ours plays the card processor, and merchant-app shows its card page. No real card works here, and a number that looks like one is refused.
- To try it, use a token that begins with `tok_ok_`, `tok_declined_` or `tok_slow_`.
- Doors, goals and settings stand in its [app.yaml](https://github.com/pavedroads/payments/blob/main/app.yaml).

## Who to ask

[Ask us](ask-us.md). At night, whoever is on call for all apps: [the rota](https://github.com/pavedroads/org/blob/main/rota.yaml).

## Not there yet

- A phone that rings at night. An alarm is an issue on GitHub, and it names whoever is on call.
- The alarm for slow calls. It is written, and nobody has seen it ring. The one for a message that waits [has rung](https://github.com/pavedroads/payments/issues/8): `recorder` stood still for eight minutes, 411 messages waited, and all of them were in the book half a minute after it came back.

The app went live on 25 December 2026 with v1.0.0. Nobody can go back before the second version is out. [What runs today](https://pavedroads.github.io/handbook/look-up/what-runs-today/) says what else was seen.
