# 1. Data model

| # | Table | Used for | One row is |
|---|---|---|---|
| 1.1 | `point_program` (+2 columns) | The 2 redemption limits, and the program timezone that defines "one day" | 1 program |
| 1.2 | `point_redemption_transaction` (+1 index) | Index for the daily sum of the redeem API | 1 partner redemption |

### 1.1 `point_program`: the 2 limits and the program timezone

| Column | Type, default | Meaning |
|---|---|---|
| `tz_minutes` | int NOT NULL, 420 | **Already exists. Do not add it again.**<br>Program timezone, as an offset from UTC in minutes (420 = GMT+7).<br>New: editable through `program/add` and `program/edit`.<br>New: defines "one day" for `redeem_point_limit_per_day` = local 00:00:00 up to (not including) the next local 00:00:00. |
| `redeem_point_limit_per_txn` | bigint NOT NULL, 0 | The most Coin a client can spend in **one** redemption.<br>0 = no limit. Otherwise 1 … 100000000.<br>Request Coin > this value → rejected. Equal is allowed. |
| `redeem_point_limit_per_day` | bigint NOT NULL, 0 | The most Coin a client can spend on redemptions in **one day**.<br>0 = no limit. Otherwise 1 … 100000000.<br>Used today = Coin of the client's redemptions today, from all partners, refunded ones not counted.<br>Used today + request Coin > this value → rejected. Equal is allowed. |

DDL change (ALTER). Adds the 2 limit columns only.

```sql
ALTER TABLE `point_program`
  ADD COLUMN `redeem_point_limit_per_txn` bigint NOT NULL DEFAULT 0
    COMMENT '单笔兑换积分上限；0=不限制',
  ADD COLUMN `redeem_point_limit_per_day` bigint NOT NULL DEFAULT 0
    COMMENT '每日兑换积分上限(按 tz_minutes 的当天计算，所有合作方合计，仅计 status=1)；0=不限制';
```

### 1.2 `point_redemption_transaction`: index (suggestion only)

The redeem API now sums the client's redemptions of today across all partners, filtered by `client_id`, `status`, `create_date`. The existing index `idx_partner_order_daily_limit` starts with `external_system`, so it cannot serve this sum, and MySQL would read the whole table. Suggested index:

```sql
ALTER TABLE `point_redemption_transaction`
  ADD KEY `idx_client_daily_limit` (`client_id`,`status`,`create_date`);
```
