# Story 5: Get program · GET /admin/program/get

Part of the HSB Loyalty Program redemption limit brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables & DDL) first.
Source: https://nemodao.github.io/lytpg_redemption_limit/ (tab 2 Logic / Canvas). Generated 2026-12-02.

## Smart CRM · Admin API (change): GET /admin/program/get

### Step 0

**What this change does**
- The existing API `GET /admin/program/get?id=` returns 1 program for the view / edit form
- Return the 3 new values, so the form can show them and send them back to `program/edit`
- Nothing else in this API changes

Next → step 1

### Step 1

Goal: return `tz_minutes`, `redeem_point_limit_per_txn`, `redeem_point_limit_per_day` of the program

The existing query already reads `p.*` from `point_program`: add the 3 fields to `PointProgramDetailVo` only (`/admin/program/list` stays unchanged)

**New fields in response (null = no limit)**

```json
{
  "tzMinutes": 420,
  "redeemPointLimitPerTxn": 100000,
  "redeemPointLimitPerDay": null
}
```

*(this path ends here)*
