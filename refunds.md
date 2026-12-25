# refunds

Gives a customer their money back: all of it or a part, once and never twice.

## It fails. What now?

1. **A new version in the last days?** `pave app status refunds` says so. Then go back first. You need no approval:

    ```sh
    pave release rollback refunds --reason "refunds wait"
    ```

2. **Refunds are slow?** Their state says where they wait:

    - `asked`: our worker `sender` has not done it yet. Look into `pave app logs refunds --component sender`. `waits for an answer` means that somebody else is silent: [payments](payments.md), [ledger](https://github.com/pavedroads/team-settlement/blob/main/ledger.md) or the card processor. It does not say who, so look at all three.
    - `sent`: the card processor has it, and has not answered. We can only wait.
    - `failed`: the money did not go back. The books are right again already. A sentence beside it says why.

3. **Nobody can ask for a refund?** Look at [payments](payments.md) too. `api` asks it first.

4. **One refund fails again and again?** After five tries its message is put aside, and the others go on. We find it in the morning. Go back to bed.

5. **None of these?** Open [the runbook](https://github.com/pavedroads/refunds/blob/main/docs/when-it-fails.md), beside the code.

**Never send money back by hand at the card processor.** The ledger would not know, and the customer could get it twice.

## What people notice

| What is wrong | The customer | The business |
|---|---|---|
| `api` | nothing yet | can't ask for a refund. It can try again later |
| `sender`, or the card processor | their money comes later | sees `asked` or `sent` for longer |

A no is not a failure. More than is left of the payment, or a payment that is too old: the business reads why.

## Who calls it, and whom it calls

| Who | Way | What for |
|---|---|---|
| merchant-app | in, may `ask` and `read` | a business gives money back |
| card processor | in, may `reply` | says what became of a refund. Signed |
| payments | out | is this payment there, was it taken, and which charge is it? |
| card processor | out, from `sender` only | sends the money back |
| ledger | out, from `sender` only | writes the refund into the books |

## How a refund goes

1. A business asks in merchant-app. `api` looks at the payment, its day and the amount, and says `asked`.
2. `sender` asks payments for the charge and the card processor for the money. Then it writes the refund into the ledger, and says `sent`. It has five minutes for this.
3. The card processor calls us back, and the refund is `done`. Or it is `failed`, and a second entry in the ledger puts the books right.

## Good to know

- A payment can be given back for 120 days. [Why not 90](decisions.md#refunds-for-120-days-not-90)
- What is left of a payment, refunds counts itself. payments does not know it.
- A small program of ours plays the card processor. To see a refund fail, ask for an amount that ends in 13 pence.
- Doors, goals and settings stand in its [app.yaml](https://github.com/pavedroads/refunds/blob/main/app.yaml).

## Who to ask

[Ask us](ask-us.md). At night, whoever is on call for all apps: [the rota](https://github.com/pavedroads/org/blob/main/rota.yaml).

## Not there yet

- A phone that rings at night. An alarm is an issue on GitHub, and it names whoever is on call.
- The alarms for slow calls and for a message that waits. They are written, and neither has rung for this app. The second one [has rung for payments](https://github.com/pavedroads/payments/issues/8).

The app went live on 25 December 2026. On the same day [v1.2.0](https://github.com/pavedroads/refunds/releases/tag/v1.2.0) went back by itself: 3 of its 59 calls had failed, and none of the 456 that v1.1.0 answered beside it. Until then it had 10 of 100 calls, for 2 minutes and 34 seconds. And [v1.2.1](https://github.com/pavedroads/refunds/releases/tag/v1.2.1) went back by hand, in a rehearsal: Chloe Dubois from Settlement, who was on call, did it alone. The last call to it came 3.3 seconds after her command, and no call was lost. Nobody has gone back by hand yet because something was broken. [What runs today](https://pavedroads.github.io/handbook/look-up/what-runs-today/) says what else was seen.
