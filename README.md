Objective: To build EWS for MSME customer to reduce the default rate
"""
We have 18 months of history per account:

- month_no = 1..18  --> observation window (past behaviour)
- early_warning_flag_6m is defined ONLY at month_no = 18
  as: "Will this account slip into distress / default within NEXT 6 months?"

So for modeling, we:
1) Use the behaviour in months 1–18 (or last 6/12 months) as features.
2) Use early_warning_flag_6m at month_no = 18 as the TARGET (future).
3) Aggregate monthly rows to one row per account when training classical models.
"""
