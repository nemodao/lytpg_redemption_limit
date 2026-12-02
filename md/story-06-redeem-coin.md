# Story 6: Redeem Coin · POST /api/point/redeem-point

Part of the HSB Loyalty Program redemption limit brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables & DDL) first.
Source: https://nemodao.github.io/lytpg_redemption_limit/ (tab 2 Logic / Canvas). Generated 2026-12-02.

## Partner · Partner API (change): POST /api/point/redeem-point

### Step 0

**What this change does**
- The existing partner API `POST /api/point/redeem-point` deducts Coin when the client redeems a gift at a partner
- The 2 limits now come from the client's program (01-data.md → 1.1) instead of the partner config. The daily total counts every partner, in the program timezone
- `singleLimit` / `dailyLimit` of the partner config are no longer read: remove them from `PartnerConfig` and `loadPartnerConfig`
- Nothing else changes: the checks before `//step3`, the insufficient-points check, the deduction, the snapshot, and the 2 error messages returned to the partner

Next → step 1

### Step 1

Goal: `Query 1` = the limits of the client's program

Put it where the existing `//step3` single-limit check is (after the `invalid partner` and `invalid amount` checks)

```sql
-- Query 1: the limits of the client's program
-- the client's group = the same lookup as getGroupCodeByClientId (latest crm_customer_base row)
SELECT
   b.tz_minutes,
   b.redeem_point_limit_per_txn,       -- NULL = no limit
   b.redeem_point_limit_per_day        -- NULL = no limit
FROM promo_client_group AS a
  INNER JOIN point_program AS b ON b.id = a.promo_config_id
WHERE a.promo_table = 'point_program'
  AND a.client_group = (SELECT group_code
                        FROM crm_customer_base
                        WHERE client_id = {{clientId}} AND deleted = 0
                        ORDER BY id DESC
                        LIMIT 1)
LIMIT 1
-- no filter on a.enabled / b.enabled: the limits apply even when the program or its group link is switched off
-- a group has at most 1 program link (enabled or not), so LIMIT 1 is safe
```

Next → step 1.1, step 1.2

#### Step 1.1

IF `Query 1` returns 1 row

→ go to step 2

Next → step 2

#### Step 1.2

IF `Query 1` returns 0 rows (the client has no group, or the group has no program)

→ no limit check at all: `//step4` → insufficient-points check → `//step6`

*(this path ends here)*

### Step 2

Goal: check the limit for one redemption (`{{deduct}}` = `req.getConvertedAmount()`)

Next → step 2.1, step 2.2

#### Step 2.1

IF `query1.redeem_point_limit_per_txn` IS NOT NULL AND `{{deduct}}` > `query1.redeem_point_limit_per_txn`

→ return failed `single transaction limit exceeded` + Telegram alert, as today (with the program limit)

*(this path ends here)*

#### Step 2.2

IF `query1.redeem_point_limit_per_txn` IS NULL, or `{{deduct}}` ≤ it

→ `//step4` and the insufficient-points check as today → then step 3

Next → step 3

### Step 3

Goal: check the daily limit

Put it where the existing `//step5` is

> **Important, before you code this step**
> ⚠️ Keep this check after `listAvailableForUpdate` (the client's lots locked FOR UPDATE), like today: 2 redemptions of the same client, from any partner, then run one after the other, so `Query 2` sees the other one.

Next → step 3.1, step 3.2

#### Step 3.1

IF `query1.redeem_point_limit_per_day` IS NOT NULL

→ go to step 4

Next → step 4

#### Step 3.2

IF `query1.redeem_point_limit_per_day` IS NULL

→ no daily limit: go to `//step6`

*(this path ends here)*

### Step 4

Goal: `Query 2` = the Coin the client already redeemed today

*Pseudo-logic — implement this in code; it is not runnable SQL.*

```text
-- Today's window, computed in Java like getUsedTodayPoint does today (WIB replaced by the program timezone):
  zone       = ZoneOffset.ofTotalSeconds(query1.tz_minutes * 60)
  localToday = now.toInstant().atZone(zone).toLocalDate()      -- now = the same `now` as //step4
  dayStart   = Date.from(localToday.atStartOfDay(zone).toInstant())
  dayEnd     = Date.from(localToday.plusDays(1).atStartOfDay(zone).toInstant())
-- e.g. now = 2026-12-03 15:00:00 UTC, tz_minutes = 420 -> local 2026-12-03 22:00:00
-- then dayStart = 2026-12-02 17:00:00 UTC, dayEnd = 2026-12-03 17:00:00 UTC
```

```sql
-- Query 2: Coin the client already redeemed today, from every partner
-- = the existing sumDailyRedeemed with the external_system filter removed
SELECT COALESCE(SUM(coin_amount), 0) AS used_today
FROM point_redemption_transaction
WHERE client_id = {{clientId}}
  AND status = 1                       -- 1 = redeemed. 2 = refunded, not counted
  AND create_date >= {{dayStart}}
  AND create_date <  {{dayEnd}}
  AND id <> {{redeemTrxId}}            -- redeemTrx.getId(): the row of this request, inserted at //step4
```

Next → step 4.1, step 4.2

#### Step 4.1

IF `query2.used_today` + `{{deduct}}` > `query1.redeem_point_limit_per_day`

→ delete the redemption row, Telegram alert, return failed `daily limit exceeded`, as today

*(this path ends here)*

#### Step 4.2

IF `query2.used_today` + `{{deduct}}` ≤ `query1.redeem_point_limit_per_day`

→ go to `//step6`

*(this path ends here)*
