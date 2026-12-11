# Transactions are double-entry: every transfer balances to zero

[ADR 0001](0001-karma-koins-as-a-ledger.md) made a User's Karma Koin balance the sum of their Ledger Entries. It left open how a single Ledger Entry comes to exist. We record every movement of value as a `Transaction` holding exactly two `LedgerEntry` rows: one negative on the account the value leaves, one positive on the account it arrives at. The two always sum to zero.

The alternative was a single signed entry per event ("Contributor +120 KK"). That cannot answer where the value came from. It is tolerable for Karma Koins, which Echo issues itself, but not for the real money a Requester pays a Contributor: money held in Escrow must leave Escrow in the same breath it reaches the Contributor, or the two can drift apart. One rule for both assets is simpler than two.

This requires accounts that are not owned by a User. Karma Koins are issued from a platform issuance account, so the total Karma Koins in circulation is readable as the negative of its balance. Money awaiting the completion of a Peer Task sits in an escrow account.

A `Transaction` is a transfer between two accounts, not a general journal of N entries. Nothing in Echo moves value between more than two parties at once, and the narrower shape makes an unbalanced transaction impossible to represent rather than merely invalid.

## Consequences

- The domain cannot express value appearing from nowhere: a transfer needs a source account.
- System accounts are seeded with fixed ids in a migration, like the Identity roles.
- Karma Koin transfers are `Completed` the moment they are written. Kroner transfers start `Pending` because an external payment provider has to confirm them, and reach `Completed` or `Failed` later.
- Amounts stay `NUMERIC(20,4)` as drawn in the ER diagram. A `Money` value object enforces what the column cannot: Karma Koins are whole units, kroner have at most two decimals.
- A correction is still a new, compensating transaction. Entries are never updated or deleted.
