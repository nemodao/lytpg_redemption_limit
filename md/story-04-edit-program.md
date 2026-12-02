# Story 4: Edit program · POST /admin/program/edit

Part of the HSB Loyalty Program redemption limit brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables & DDL) first.
Source: https://nemodao.github.io/lytpg_redemption_limit/ (tab 2 Logic / Canvas). Generated 2026-12-02.

## Smart CRM · Admin API (change): POST /admin/program/edit

### Step 0

**What this change does**
- The existing API `POST /admin/program/edit` saves the whole program form (every field is sent every time)
- Add the same 3 fields as `program/add`. A limit sent as null removes that limit (the column becomes NULL)
- Nothing else in this API changes: the `updateDateTs` lock, program name check, currency lock and the response stay as today

**Request (the 3 last fields are new)**

```json
{
  "id": 1301,
  "updateDateTs": 1796176800000,
  "programName": "HSB Loyalty",
  "programDescription": "HSB client loyalty program",
  "cashCurrency": "USD",
  "displayHideBookType": 0,
  "enabled": 1,
  "tzMinutes": 420,
  "redeemPointLimitPerTxn": 100000,
  "redeemPointLimitPerDay": 150000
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
  - not a multiple of 15 → `ERROR_TZ_MINUTES_NOT_MULTIPLE_OF_15`: add this check to `firstEditFieldError`, after its last existing check
- 2- `request.redeemPointLimitPerTxn` `Long @Min(1) @Max(100000000)`
  - null or not sent = no limit → saved as NULL
  - decimal → `ERROR_FIELD_NOT_WHOLE_NUMBER`
  - outside 1 … 100000000 → `ERROR_FIELD_OUT_OF_RANGE` `{min: 1, max: 100000000}`
- 3- `request.redeemPointLimitPerDay` `Long @Min(1) @Max(100000000)`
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

Goal: update the program with the 3 new columns

Add the 3 fields (types of step 1) to `ProgramEditReqDto` and copy them into `PointProgram` in `PointProgramServiceImpl.editProgram` next to `setDisplayHideBookType`.

Add them to the SQL of `updateAdminProgram` always, also when the value is null: null must be written as NULL, otherwise a limit can never be removed (do not use `updateById` or a MyBatis if-tag that skips null). The response stays as today

**Update row in point_program (WHERE id = request.id)**

```text
1- program_name = request.programName
2- program_description = request.programDescription
3- cash_currency = request.cashCurrency
4- display_hide_book_type = request.displayHideBookType
5- enabled = request.enabled
6- update_user = {{currentUser}}
7- update_date = now()
8- tz_minutes = request.tzMinutes -- NEW column
9- redeem_point_limit_per_txn = request.redeemPointLimitPerTxn -- NEW. null → NULL (limit removed)
10- redeem_point_limit_per_day = request.redeemPointLimitPerDay -- NEW. null → NULL (limit removed)
```

*(this path ends here)*
