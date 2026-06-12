---
name: account-deep-dive
description: "Run a full Account Deep Dive report for any Snowflake capacity customer. Produces all sections here in chat — never deploys anything. Triggers: 'run account deep dive for', 'account deep dive', 'account report for', 'deep dive on', 'run report for'."
---

# Account Deep Dive Report

Produces a complete account health, consumption, feature adoption, use case analysis, and customer sentiment report for any named account. All output is displayed here in chat. Nothing is deployed to Snowflake.

## Setup

- Connection: `snowhouse` | Role: `SALES_BASIC_RO` | Warehouse: `SNOWADHOC`
- All queries: `USE ROLE SALES_BASIC_RO;` first
- Output here in chat only — never write files or deploy

## Workflow

### Step 1: Resolve Account

Look up the account by name (case-insensitive ILIKE match):

```sql
USE ROLE SALES_BASIC_RO;
SELECT SALESFORCE_ACCOUNT_ID, SALESFORCE_ACCOUNT_NAME, GEO, SALES_AREA,
       SALESFORCE_OWNER_NAME, LEAD_SALES_ENGINEER_NAME, DM, RVP, GVP,
       FIRST_CAPACITY_CUSTOMER_FY, CURRENT_CAPACITY_CUSTOMER_DATE
FROM sales.raven.d_salesforce_account_customers
WHERE SALESFORCE_ACCOUNT_NAME ILIKE '%{ACCOUNT_NAME}%'
  AND IS_CAPACITY_CUSTOMER = TRUE AND IS_REVENUE_ACCOUNT = TRUE
ORDER BY SALESFORCE_ACCOUNT_NAME LIMIT 5;
```

If multiple matches found, use `ask_user_question` to let user pick. Store `SALESFORCE_ACCOUNT_ID` as `{ACCT_ID}`.

**⚠️ New Account Check:** If `CURRENT_CAPACITY_CUSTOMER_DATE` is within the last 60 days, flag in the report header that this is a brand-new contract — consumption, contract, use case, and feature data may not yet be populated in reporting views. Proceed with queries anyway; note which sections returned no data and why.

### Step 2: Run All Data Queries in Parallel

Execute all queries simultaneously. Use `{ACCT_ID}` for the resolved account ID.

**If most queries return 0 rows:** The primary account ID may not be the one tied to usage data. Run a fallback lookup for related entities, then retry the failing queries with each ID found:
```sql
SELECT SALESFORCE_ACCOUNT_ID, SALESFORCE_ACCOUNT_NAME, IS_CAPACITY_CUSTOMER, IS_REVENUE_ACCOUNT
FROM sales.raven.d_salesforce_account_customers
WHERE SALESFORCE_ACCOUNT_NAME ILIKE '%{ACCOUNT_NAME}%'
ORDER BY SALESFORCE_ACCOUNT_NAME;
```

**Contract:**
```sql
SELECT contract_start_date::VARCHAR, contract_end_date::VARCHAR,
       ROUND(capacity_purchased,2) AS CAPACITY_PURCHASED,
       ROUND(total_capacity,2) AS TOTAL_CAPACITY_AVAILABLE,
       GREATEST(0,ROUND(total_capacity - total_revenue,2)) AS CAPACITY_REMAINING,
       GREATEST(0,ROUND(perc_capacity_available,4)) AS UTILIZATION_PCT
FROM SALES.RAVEN.DIM_CONTRACT_VIEW
WHERE salesforce_account_id = '{ACCT_ID}'
  AND CURRENT_DATE() BETWEEN contract_start_date AND contract_end_date
  AND agreement_type = 'Capacity';
```

**Health / Overage Prediction:**
```sql
SELECT CASE WHEN day_of_overage IS NOT NULL THEN 'Overage' ELSE 'Underage' END AS STATUS,
       overage_underage_prediction, day_of_overage::VARCHAR, days_till_overage
FROM SALES.RAVEN.A360_OVERAGE_UNDERAGE_PREDICTION_VIEW
WHERE salesforce_account_id = '{ACCT_ID}';
```

**Active Use Cases (summary):**
```sql
SELECT use_case_number, use_case_id, use_case_name, use_case_acv, use_case_stage,
       use_case_status, decision_date::VARCHAR, go_live_date::VARCHAR, prioritized_feature
FROM SALES.RAVEN.SDA_USE_CASE_VIEW
WHERE salesforce_account_id = '{ACCT_ID}'
  AND use_case_status NOT IN ('Not In Pursuit','Production')
ORDER BY use_case_acv DESC NULLS LAST;
```

**Use Case Full Detail (for Use Case Analysis section):**
```sql
SELECT USE_CASE_NUMBER, USE_CASE_NAME, USE_CASE_ID, USE_CASE_STATUS, USE_CASE_STAGE,
       USE_CASE_ACV, USE_CASE_DESCRIPTION, USE_CASE_COMMENTS, NEXT_STEPS,
       NEXT_STEPS_LAST_MODIFIED_DATE::VARCHAR, DECISION_DATE::VARCHAR, GO_LIVE_DATE::VARCHAR,
       TECHNICAL_WIN, TECHNICAL_CHAMPION, POC_STAGE, POC_DECISION,
       USE_CASE_RISK, RISK_DESCRIPTION, USE_CASE_RISK_LEVEL,
       COMPETITORS, INCUMBENT_VENDOR,
       MEDDPICC_METRICS, MEDDPICC_METRICS_SCORE,
       MEDDPICC_ECONOMIC_BUYER_NAME, MEDDPICC_ECONOMIC_BUYER_SCORE,
       MEDDPICC_DECISION_CRITERIA, MEDDPICC_DECISION_CRITERIA_SCORE,
       MEDDPICC_DECISION_PROCESS, MEDDPICC_DECISION_PROCESS_SCORE,
       MEDDPICC_IDENTIFY_PAIN, MEDDPICC_IDENTIFY_PAIN_SCORE,
       MEDDPICC_CHAMPION_NAME, MEDDPICC_CHAMPION_SCORE,
       MEDDPICC_COMPETITOR_SCORE, MEDDPICC_OVERALL_SCORE,
       DAYS_IN_STAGE, DAYS_IN_STATUS, PARTNER_COMMENTS, PRIORITIZED_FEATURE
FROM SALES.RAVEN.SDA_USE_CASE_VIEW
WHERE salesforce_account_id = '{ACCT_ID}'
  AND use_case_status NOT IN ('Not In Pursuit','Production')
ORDER BY use_case_acv DESC NULLS LAST;
```

**Open Pipeline:**
```sql
SELECT opportunity_name, opportunity_type, close_date::VARCHAR, total_acv,
       stage_name, forecast_status, renewal_type
FROM SALES.RAVEN.SDA_OPPORTUNITY_VIEW
WHERE salesforce_account_id = '{ACCT_ID}'
  AND is_open = 1 AND is_lost = false AND is_won = false
ORDER BY total_acv DESC NULLS LAST;
```

**Support Cases (last 90 days) — use A360_CUST_SUPPORT_CASES_VIEW, NOT SDA_SUPPORT_CASE_VIEW:**
```sql
SELECT SFDC_CASE_NUMBER, SUBJECT, STATUS, SEVERITY, CREATED_DATE::VARCHAR, IS_CLOSED
FROM SALES.RAVEN.A360_CUST_SUPPORT_CASES_VIEW
WHERE SALESFORCE_ACCOUNT_ID = '{ACCT_ID}'
  AND CREATED_DATE >= DATEADD('day', -90, CURRENT_DATE())
ORDER BY CREATED_DATE DESC;
```

**Monthly Consumption (last 7 months) — use GENERAL_DATE, NOT USAGE_DATE:**
```sql
SELECT DATE_TRUNC('month', GENERAL_DATE)::DATE::VARCHAR AS MONTH,
       ROUND(SUM(TOTAL_REVENUE),0) AS MONTHLY_REVENUE,
       ROUND(SUM(COMPUTE_REVENUE),0) AS COMPUTE,
       ROUND(SUM(STORAGE_REVENUE),0) AS STORAGE,
       ROUND(SUM(SNOWPIPE_REVENUE),0) AS SNOWPIPE
FROM SALES.RAVEN.SDA_CONSUMPTION_DAILY_VIEW
WHERE salesforce_account_id = '{ACCT_ID}'
  AND GENERAL_DATE >= DATEADD('month', -7, CURRENT_DATE())
  AND GENERAL_DATE < CURRENT_DATE()
  AND IS_ACTIVE_CONTRACT = TRUE
GROUP BY 1 ORDER BY 1 DESC LIMIT 7;
```

**Feature Adoption — last 3 full months (Data Engineering + Analytics only):**
```sql
SELECT product_category, primary_feature,
       DATE_TRUNC('month', general_date)::DATE::VARCHAR AS month,
       ROUND(SUM(total_credits), 2) AS credits
FROM sales.raven.A360_PRODUCT_CATEGORY_DAILY_VIEW
WHERE salesforce_account_id = '{ACCT_ID}'
  AND general_date >= DATEADD('month', -3, DATE_TRUNC('month', CURRENT_DATE()))
  AND general_date < DATE_TRUNC('month', CURRENT_DATE())
  AND product_category IN ('Data Engineering', 'Analytics')
GROUP BY 1, 2, 3
HAVING credits > 0
ORDER BY 1, 2, 3;
```

**New Features — all-time history for first-adoption detection:**
```sql
SELECT month::VARCHAR,
       ROUND(SUM(QUERY_ACCELERATION_CREDITS),2)            AS query_accel,
       ROUND(SUM(SNOWPARK_CONTAINER_SERVICES_CREDITS),2)   AS spcs,
       ROUND(SUM(AI_SERVICES_CREDITS),2)                   AS ai_services,
       ROUND(SUM(SNOWPIPE_STREAMING_CREDITS),2)            AS snowpipe_streaming,
       ROUND(SUM(HYBRID_TABLE_REQUESTS_CREDITS),2)         AS hybrid_tables,
       ROUND(SUM(DATA_QUALITY_MONITORING_CREDITS),2)       AS data_quality,
       ROUND(SUM(SEARCH_OPTIMIZATION_CREDITS),2)           AS search_opt
FROM sales.raven.A360_CREDIT_USAGE_VIEW
WHERE salesforce_account_id = '{ACCT_ID}'
GROUP BY 1 ORDER BY 1;
```

**Gong Calls (last 6 months):**
```sql
SELECT GONG_ID, TITLE, SCHEDULED_TIME::VARCHAR AS CALL_DATE,
       CALL_DURATION, OWNER_NAME,
       RELATED_STATS, RELATED_TOPICS, RELATED_TRACKERS
FROM sales.activity.GONG_RAW_ACTIVITY
WHERE ACCOUNT_ID = '{ACCT_ID}'
  AND SCHEDULED_TIME >= DATEADD('month', -6, CURRENT_DATE())
ORDER BY SCHEDULED_TIME DESC
LIMIT 20;
```

### Step 3: Render Report

Output each section in this exact order. All sections are required.

---

**Header:**
```
## Account Snowflake Usage Drilldown — [ACCOUNT_NAME](https://snowforce.lightning.force.com/lightning/r/Account/{ACCT_ID}/view)
**Theater:** {GEO} | **Region:** {SALES_AREA} | **AE:** {OWNER} | **SE:** {SE} | **DM:** {DM} | **RVP:** {RVP}
```

**⏰ Time-Sensitive Insights** — synthesize from health, renewals, and support data:
- Overage/underage prediction with dollar amount and date
- Any renewals closing within 90 days with no committed opp
- Any use cases with decision dates within 30 days
- Any open Sev-1/2/3 support cases

**📄 Contract Status** — table: period, capacity purchased, total available, running actual, remaining, utilization %

**🎯 Active Use Cases** — table with UC# as markdown link using format `[UC-XXXXXX](https://snowforce.lightning.force.com/lightning/r/Use_Case__c/{use_case_id}/view)`, name, ACV, stage, status, decision date, go-live date

**💰 Open Pipeline** — table: opportunity, type, close date, ACV, stage, forecast status

**🎫 Support Cases (Last 90 Days)** — table: case#, subject, severity, status, date

**📈 Consumption — Last 7 Months** — table: month, total, compute, storage, snowpipe. Add trailing avg and utilization note.

**🔬 Feature Adoption — Data Engineering** — pivot credits by feature (rows) × month (columns), sorted by most recent full month DESC. Only include features with > 0 credits. Add trend column (↑↑/↑/→/↓ with MoM %).

**📊 Feature Adoption — Analytics** — same pivot format.

**💡 Key Observations** — 4-6 bullets synthesizing the most important feature trends: fastest growing features, spikes, declines, anomalies. Connect to support cases or use cases where relevant.

**🆕 New & Emerging Features** — analyze all-time history from A360_CREDIT_USAGE_VIEW. Identify:
- Features first used in last 6 months (zero/negligible before)
- Features with significant growth inflection in last 3 months
- Features that resumed after a gap of 3+ months
Present as two tables: "First Adoption" and "Resumed Features".

**🔍 Use Case Analysis** — for each active use case:
- **Header**: `#### [UC-XXXXXX](sfdc_link) — {NAME} | {ACV} | Stage {N} | {STATUS}`
- **Summary paragraph**: synthesize description + most recent comments/next steps into 3-4 sentences covering what the use case is, current status, and what's happening right now
- **MEDDPICC table**: M/E/D/D/P/I/C/C scores with key text from each field. Bold low scores (0-3) as gaps.
- **Win Likelihood**: 🟢 High / 🟡 Medium / 🔴 Low — with 2-3 sentence rationale based on MEDDPICC gaps, champion strength, competitive situation, and use case comments
- **Deploy to Production Likelihood**: same scale with rationale based on go-live date, technical win status, risk level, and implementation progress

**💬 Customer Sentiment Analysis** — analyze RELATED_TOPICS and RELATED_TRACKERS JSON from all Gong calls:
- **Call Cadence table**: group by month, count calls, list key topics
- **✅ What They're Happy With**: synthesize positive signals from topics, champion quotes in use case comments, high-engagement calls
- **⚠️ What They're Concerned About**: synthesize from Customer concerns/objections/pain tracker counts, product feedback volume, pricing discussions, competitor mentions
- **📊 Sentiment Summary table**: dimensions (Engagement, Technical Satisfaction, Pricing Sensitivity, Product Friction, Competitive Pressure, Documentation Quality) × Signal × Rating (🟢/🟡/🟠/🔴)

**If Gong returns 0 results:** Note that the account is in execution/delivery mode and engagement is not tracked via Gong. Infer sentiment from use case comments instead — scan for customer quotes, champion language, risk flags, competitive mentions, and blocker descriptions across all use case COMMENTS and NEXT_STEPS fields.

---

## Key Notes

- `A360_PRODUCT_CATEGORY_DAILY_VIEW` is the most current feature data (lags ~3 days)
- `A360_CREDIT_USAGE_VIEW` lags ~1 month — use for new features history only
- `AGG_MONTHLY_ACCOUNT_WORKLOAD_A360_METRICS` is stale (only through ~Feb 2025) — do NOT use
- `SDA_SUPPORT_CASE_VIEW` does NOT exist — always use `A360_CUST_SUPPORT_CASES_VIEW`
- `SDA_CONSUMPTION_DAILY_VIEW` uses `GENERAL_DATE` not `USAGE_DATE`
- SFDC Account URL: `https://snowforce.lightning.force.com/lightning/r/Account/{id}/view`
- SFDC Use Case URL: `https://snowforce.lightning.force.com/lightning/r/Use_Case__c/{use_case_id}/view`
- Gong data: `SALES.ACTIVITY.GONG_RAW_ACTIVITY` — filter by `ACCOUNT_ID` (= SFDC account ID)
- New accounts (CURRENT_CAPACITY_CUSTOMER_DATE < 60 days): reporting views lag 30–60 days; consumption/contract/feature data may be empty — this is expected, flag it clearly
- Role used for all queries: `SALES_BASIC_RO` (4,900+ grants covering all SALES.RAVEN.* and SALES.ACTIVITY.* views)

## Output

Full account report rendered in chat with all 13 sections. No files written. No Snowflake deployments.
