# i128 arithmetic safety audit

Scope: every addition or subtraction involving an `i128` balance-like value in
`src/lib.rs` (token amounts, funding totals, refunds, budget lines, releases and
organizer statistics). All arithmetic is ordinary Rust `i128` arithmetic; this
document records the invariant that keeps each site in range.

## Amount validation invariants used throughout

- `create_event` rejects `funding_goal <= 0` and every tier with `price <= 0`.
- `add_tier` / `update_tier` reject `price <= 0`.
- `sponsor_event`, `add_budget_line` and `release_funds` reject `amount <= 0`.
- `buy_ticket`, `sponsor_event` and `add_budget_line` reject a contribution
  that would take the running total past `event.funding_goal`.
- `release_funds` requires `amount <= event.balance` and
  `line.released + amount <= line.amount`.
- Refund paths are one-shot: `ticket.refunded` blocks a second ticket refund,
  and `refund_sponsorship` resets `SponsorTotal` to zero before paying out.
- Soroban transactions are atomic: if any later call (including token transfer
  or `pay_out`) fails, all storage writes for that invocation are rolled back.

## Audited sites

| # | Line | Expression | Function | Invariant / why it is safe |
|---|------|------------|----------|----------------------------|
| 1 | 713 | `event.balance + price > event.funding_goal` | `buy_ticket` | `price` is a validated positive tier price and `balance` starts at 0; the comparison enforces that the post-state balance stays `<= funding_goal`. See residual note R1. |
| 2 | 726 | `event.balance += price` | `buy_ticket` | Only reached after site 1 passes, so the new balance is `<= funding_goal`; both operands are non-negative. |
| 3 | 730 | `stats.total_raised += price` | `buy_ticket` | Cumulative organizer statistic; every increment is a positive amount that was accepted into an event balance. It is monotonic and non-negative. See residual note R2. |
| 4 | 980 | `event.balance + amount > event.funding_goal` | `sponsor_event` | `amount` is validated `> 0`; running `balance <= funding_goal` is preserved by the check so the result stays past-cap-checked against the goal. See R1. |
| 5 | 1001 | `load_sponsor_total(...) + amount` | `sponsor_event` | Per-sponsor, per-event total is the sum of sponsorships that already passed the event funding cap, so it never exceeds `event.balance <= funding_goal`. |
| 6 | 1008 | `event.balance += amount` | `sponsor_event` | Only reached after site 4 passes; post-state balance is `<= funding_goal` and non-negative. |
| 7 | 1012 | `stats.total_raised += amount` | `sponsor_event` | Cumulative organizer statistic, same non-negative monotonic invariant as site 3. See R2. |
| 8 | 1132 | `event.balance -= amount` | `refund_ticket` | `amount = ticket.price_paid` was added to this event's balance when the ticket was bought and has not been refunded (`ticket.refunded` guard), so `balance >= amount`; result is non-negative. |
| 9 | 1136 | `stats.total_refunded += amount` | `refund_ticket` | Cumulative refund statistic, only incremented by successfully claimed, previously unrefunded ticket prices. Non-negative; see R2. |
| 10 | 1170 | `event.balance -= amount` | `refund_sponsorship` | `amount` is the sponsor's total contribution recorded in `SponsorTotal`; it was included in `event.balance` when contributed. The total is reset to 0 before payout, so it cannot be subtracted twice; `balance >= amount`. |
| 11 | 1174 | `stats.total_refunded += amount` | `refund_sponsorship` | Cumulative refund statistic, same invariant as site 9. See R2. |
| 12 | 1218 | `budgeted + amount > event.funding_goal` | `add_budget_line` | `budgeted` is the sum of previously accepted line amounts (`<= funding_goal`), `amount > 0`; check keeps total `<= funding_goal`. See R1. |
| 13 | 1237 | `budgeted + amount` | `add_budget_line` | Stores the new budgeted total only after site 12 passes; result is `<= funding_goal`. |
| 14 | 1286 | `budgeted - line.amount` | `remove_budget_line` | `line.amount` is part of `budgeted` (added at site 13 and never partially reduced; line removal sets it to 0 and requires budget unlocked before any funding). Thus `budgeted >= line.amount`; result is non-negative. |
| 15 | 1327 | `line.released + amount > line.amount` | `release_funds` | `line.released` starts at 0 and is only increased by post-check releases; `amount > 0`; the comparison caps total releases at `line.amount`. See R1. |
| 16 | 1330 | `line.released += amount` | `release_funds` | Only reached after site 15 passes; `line.released <= line.amount`. |
| 17 | 1351 | `load_total_released(...) + amount` | `release_funds` | Sum of releases across budget lines; each line is capped by its own `amount` and the sum of line amounts is bounded by `funding_goal`, so the total stays bounded. |
| 18 | 1353 | `event.balance -= amount` | `release_funds` | Explicitly guarded by `amount > event.balance` -> `InsufficientFunds` just above (line 1318); result is non-negative. |
| 19 | 1357 | `stats.total_released += amount` | `release_funds` | Cumulative organizer statistic; every increment is a successful payout bounded by a budget line and event balance. Non-negative; see R2. |
| 20 | 1583 | `(event.funding_goal - event.balance).max(0)` | `get_remaining_funding_goal` | All inflow paths keep `balance <= funding_goal` (sites 1, 4 and budget rules), so the subtraction is non-negative; `.max(0)` additionally saturates any legacy/corrupt state at zero. |

`ticket.tickets_sold += 1`, `stats.events_created += 1`, `*_counter + 1` and the
other `u32` counters around these functions are counters, not `i128`
balance-like values, so they are outside this audit.

## Residual notes

- **R1 — unchecked pre-check additions.** The cap checks compare
  `a + b > funding_goal` (or `line.amount`) using `i128` addition before
  validating the sum. With realistic USDC stroop amounts and goals far below
  `i128::MAX` this cannot overflow; a goal or tier price deliberately set near
  `i128::MAX` could overflow the comparison itself. A future hardening pass can
  replace these with `checked_add`/`checked_sub` and an `Overflow` error.
- **R2 — cumulative organizer statistics.** `OrganizerStats.total_raised`,
  `total_refunded` and `total_released` accumulate across every event an
  organizer creates. They have no per-organizer cap; overflow would require
  lifetime protocol volume beyond `i128::MAX` base units. They are non-negative
  and monotonic under normal operation.
- **R3 — token transfer ahead of storage updates.** `buy_ticket` and
  `sponsor_event` call the token contract before writing updated balances, and
  refunds/payouts update storage before `pay_out`. This ordering is safe because
  Soroban rolls back the entire invocation (including token state) on failure.
