# Story 1: Add Column (ALTER) · point_program

Part of the HSB Loyalty Program redemption limit brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables & DDL) first.
Source: https://nemodao.github.io/lytpg_redemption_limit/ (tab 2 Logic / Canvas). Generated 2026-12-02.

### Task 1

- Add the 2 limit columns **“redeem_point_limit_per_txn”** and **“redeem_point_limit_per_day”** to `point_program`.
- `tz_minutes` already exists: do not add it again.
- Read the ALTER from this doc: 01-data.md → 1.1.
