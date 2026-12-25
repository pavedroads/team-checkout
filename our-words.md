# Our words

| We say | We mean |
|---|---|
| **customer** | the person who pays. The café is a **business**, never a customer |
| **payment** | one customer pays one business, once. Its number begins with `pay_` |
| **token** | a code that stands for a card. It comes from the page of the card processor, and a thief can do nothing with it |
| **charge** | the same payment, as the card processor calls it. Its number there begins with `ch_` |
| **asked, taken, declined** | where a payment is. **Asked**: the bank of the card has not answered yet. **Declined**: it said no. That is an answer, not a failure |
| **refund** | money back for one payment, all of it or a part. Its number begins with `ref_` |
| **refund window** | how many days after a payment somebody can ask for a refund: 90, and 120 from v1.1.0 of refunds on |
| **asked, sent, done, failed** | where a refund is. **Asked**: nobody has sent the money yet. **Sent**: the card processor has it. **Done**: the money went back |
| **callback** | the card processor calls us, and says what became of a refund. Its signature proves who says it |
| **fee** | our part of a payment |
| **put aside** | a message failed five times, and now waits for a person. It is not lost, and the others go on |

Entry, payout and the bank's figure are [words of Settlement](https://github.com/pavedroads/team-settlement/blob/main/our-words.md). Words that all teams share stand in [the handbook](https://pavedroads.github.io/handbook/look-up/words/).
