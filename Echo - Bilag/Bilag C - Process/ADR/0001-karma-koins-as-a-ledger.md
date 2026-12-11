# Karma Koins are tracked as a ledger, not a stored balance

A User's Karma Koin balance is never stored. It is the sum of their Ledger Entries: positive entries when Organization Tasks are completed, negative entries when Rewards are redeemed. We chose this over a balance column on the User because Karma Koins are written by two separate features (Organization Tasks and Redemptions, built by different team members). A ledger gives each feature one simple, append-only way to change a balance, and keeps an audit trail that answers "why do I have this many Karma Koins?".

## Consequences

- Ledger Entries are never updated or deleted. A correction is a new, compensating entry.
- A Redemption must check the balance and write its negative entry atomically, e.g. by locking the User's ledger rows or using a serializable transaction. Otherwise two simultaneous Redemptions could overspend.
- If summing the ledger becomes slow, add a cached balance or snapshot table as a read optimisation. The ledger stays the source of truth.
