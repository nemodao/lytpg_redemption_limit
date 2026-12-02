# HSB Loyalty – Program redemption limit: overview for the developer / AI

Source: https://nemodao.github.io/lytpg_redemption_limit/ · Generated 2026-12-02.
Give the AI this file + `01-data.md` + the ONE story file you are working on.

## 1. What the feature is
- Two Coin redemption limits per program: one limit for a single redemption, one limit per client per day.
- Admin sets them on the Smart CRM program form, together with the program timezone `tz_minutes` (the column already exists).
- The partner redeem API reads them from the client's program. The daily total counts every partner, and "one day" follows `tz_minutes`.
- The old per-partner limits in the partner config (`singleLimit` / `dailyLimit`) are removed.

## 2. Stories (build in this order)
| Story | What | Name | File |
|---|---|---|---|
| Story 1 | Add Column (ALTER) | `point_program` | `story-01-add-column-alter.md` |
| Story 2 | Index (suggestion) | `point_redemption_transaction` | `story-02-index-suggestion.md` |
| Story 3 | Create program | `POST /admin/program/add` | `story-03-create-program.md` |
| Story 4 | Edit program | `POST /admin/program/edit` | `story-04-edit-program.md` |
| Story 5 | Get program | `GET /admin/program/get` | `story-05-get-program.md` |
| Story 6 | Redeem Coin | `POST /api/point/redeem-point` | `story-06-redeem-coin.md` |

Story 1 (ALTER) before everything. Story 2 is a suggested index. Stories 3–5 change the admin APIs, Story 6 changes the partner redeem API.

## 3. How to read this brief
- **The spec is the specification — implement it as written.** Stories 3–6 change existing APIs: change only what the Story says, everything else stays as today.
- A box fenced as `sql` is real SQL: copy it verbatim. A box labelled *Pseudo-logic* is logic to implement in code.
- Steps are numbered. A step with sub-steps `N.1 / N.2` is a branch: each sub-step starts with **IF**.
- Notation:
  - `{{clientId}}`, `{{deduct}}`, `{{redeemTrxId}}`… = values from the existing code or an earlier step (the step says which).
  - `Query 1`, `Query 2` = the result of that step's query; later steps read its columns (`query1.x`).
  - `request.x` / `response.x` = fields of the API request / response.
  - `//step3`, `//step4`… = the step comments inside the existing `redeem()` code.

## 4. Key business rules (already decided)
- Limit 0 = no limit (column default 0). Otherwise a whole number from 1 to 100000000.
- A redemption equal to the limit is allowed; only "more than" is rejected.
- Daily total = Coin of the client's redemptions today with `status` = 1, from every partner. Refunded ones (`status` = 2) do not count.
- "Today" = local day in the program's `tz_minutes`.
- The client's program = their client group's program link. No program → no limit. The limits apply even when the program or the group link is switched off.
- The 2 error messages returned to the partner stay exactly as today.
