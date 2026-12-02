# Story 3: Create program · POST /admin/program/add

Part of the HSB Loyalty Program redemption limit brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables & DDL) first.
Source: https://nemodao.github.io/lytpg_redemption_limit/ (tab 2 Logic / Canvas). Generated 2026-12-02.

## Smart CRM · Admin API (change): POST /admin/program/add

### Step 0

**What this change does**
- The existing API `POST /admin/program/add` creates a program on the Smart CRM program form
- Add 3 fields: the program timezone and the 2 redemption limits (01-data.md → 1.1)
- Nothing else in this API changes: client group checks, program name check, the `promo_client_group` insert and the response stay as today

**Request (the 3 last fields are new)**

```json
{
  "programName": "HSB Loyalty",
  "programDescription": "HSB client loyalty program",
  "cashCurrency": "USD",
  "displayHideBookType": 0,
  "clientGroup": "HSB_VIP",
  "tzMinutes": 420,
  "redeemPointLimitPerTxn": 100000,
  "redeemPointLimitPerDay": 0
}
```

Next → step 1

### Step 1

Goal: validate the 3 new fields

**New request fields and their checks**

- 1- `request.tzMinutes` `Integer @NotNull @Min(-720) @Max(840)`
  - null → `ERROR_FIELD_REQUIRED`
  - decimal (e.g. 420.5) → `ERROR_FIELD_NOT_WHOLE_NUMBER`
  - outside −720 … 840 → `ERROR_FIELD_OUT_OF_RANGE` `{min: -720, max: 840}`
  - not a multiple of 15 → `ERROR_TZ_MINUTES_NOT_MULTIPLE_OF_15`: add this check to `firstAddFieldError`, after its last existing check
- 2- `request.redeemPointLimitPerTxn` `Long @Min(0) @Max(100000000)`
  - null or not sent → saved as 0
  - 0 = no limit
  - decimal → `ERROR_FIELD_NOT_WHOLE_NUMBER`
  - outside 0 … 100000000 → `ERROR_FIELD_OUT_OF_RANGE` `{min: 0, max: 100000000}`
- 3- `request.redeemPointLimitPerDay` `Long @Min(0) @Max(100000000)`
  - same as `redeemPointLimitPerTxn`
  - no cross-check between the 2 limits

Next → step 1.1, step 1.2

#### Step 1.1

IF valid

→ continue as today, then go to step 2

Next → step 2

#### Step 1.2

IF not valid

→ return `ERROR_INVALID_FIELDS` with this 1 error in `result.errors` (`[{field, code, params}]`)

*(this path ends here)*

### Step 2

Goal: insert the program with the 3 new columns

Add the 3 fields (types of step 1) to `ProgramAddReqDto`, copy them into `PointProgram` in `PointProgramServiceImpl.addProgram` next to `setDisplayHideBookType`, and add them to the SQL of `insertProgram`. The response stays as today

**Insert new row to point_program (request + `{{currentUser}}`)**

```text
1- program_name = request.programName
2- program_description = request.programDescription
3- enabled = 1
4- cash_currency = request.cashCurrency
5- kpi_name_point_multiplier = NULL
6- display_hide_book_type = request.displayHideBookType
7- create_date = now()
8- create_user = {{currentUser}}
9- update_date = now()
10- update_user = {{currentUser}}
11- tz_minutes = request.tzMinutes -- NEW column
12- redeem_point_limit_per_txn = request.redeemPointLimitPerTxn (null → 0) -- NEW column. 0 = no limit
13- redeem_point_limit_per_day = request.redeemPointLimitPerDay (null → 0) -- NEW column. 0 = no limit
```

*(this path ends here)*
