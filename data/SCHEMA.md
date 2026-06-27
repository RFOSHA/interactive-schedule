# P6 Schedule Dataset — Schema Reference

Mirrors the Primavera P6 EPPM database schema. Five tables, all joinable via `proj_id`, `task_id`, and `rsrc_id`.

---

## Tables

### PROJECT
One row per project.

| Column | Type | Notes |
|---|---|---|
| proj_id | VARCHAR | Primary key |
| proj_short_name | VARCHAR | Short code |
| proj_name | VARCHAR | Full name |
| plan_start_date | DATE | |
| scd_end_date | DATE | Scheduled finish |
| last_recalc_date | DATE | Last CPM recalculate |
| status_code | VARCHAR | `WS_Active`, `WS_Inactive`, `WS_Complete` |
| orig_cost / act_cost / remain_cost | DECIMAL | Budget, spent, remaining |

---

### PROJWBS
WBS hierarchy. Self-referencing via `parent_wbs_id`.

| Column | Type | Notes |
|---|---|---|
| wbs_id | VARCHAR | Primary key |
| proj_id | VARCHAR | FK → PROJECT |
| parent_wbs_id | VARCHAR | Self-ref; NULL for root node |
| wbs_short_name | VARCHAR | Short code |
| wbs_name | VARCHAR | Full name |
| seq_num | INT | Sort order within parent |
| status_code | VARCHAR | `WS_Active`, `WS_NotStart`, `WS_Complete` |
| phys_complete_pct | DECIMAL | 0–100 |
| orig_cost / act_cost / remain_cost | DECIMAL | Rolled-up costs |

---

### TASK
One row per activity (P6 calls activities "tasks").

| Column | Type | Notes |
|---|---|---|
| task_id | VARCHAR | Primary key |
| proj_id | VARCHAR | FK → PROJECT |
| wbs_id | VARCHAR | FK → PROJWBS |
| task_code | VARCHAR | Activity ID shown in P6 UI (e.g. `A1230`) |
| task_name | VARCHAR | |
| task_type | VARCHAR | `TT_Task` (normal), `TT_Mile` (milestone), `TT_LOE` (level of effort) |
| status_code | VARCHAR | `TK_NotStart`, `TK_Active`, `TK_Complete` |
| target_start_date / target_end_date | DATE | Planned dates |
| act_start_date / act_end_date | DATE | Actual dates; NULL if not started/finished |
| target_drtn_hr_cnt | INT | Original duration in hours (8 hrs = 1 day) |
| remain_drtn_hr_cnt | INT | Remaining duration in hours |
| total_float_hr_cnt | INT | Total float in hours; 0 = on critical path |
| free_float_hr_cnt | INT | Free float in hours |
| phys_complete_pct | DECIMAL | 0–100 |
| crit_path_flag | CHAR(1) | `Y`/`N` |
| driving_path_flag | CHAR(1) | `Y`/`N` |
| orig_cost / act_cost / remain_cost | DECIMAL | |
| rsrc_id_primary | VARCHAR | FK → RSRC; primary resource for quick lookup |

---

### TASKPRED
Relationships (logic ties) between activities.

| Column | Type | Notes |
|---|---|---|
| task_pred_id | VARCHAR | Primary key |
| task_id | VARCHAR | FK → TASK — the **successor** activity |
| pred_task_id | VARCHAR | FK → TASK — the **predecessor** activity |
| proj_id | VARCHAR | Project of the successor |
| pred_proj_id | VARCHAR | Project of the predecessor (supports cross-project links) |
| pred_type | VARCHAR | `PR_FS` (Finish-Start), `PR_SS` (Start-Start), `PR_FF` (Finish-Finish), `PR_SF` (Start-Finish) |
| lag_hr_cnt | INT | Lag in hours; negative = lead |

---

### RSRC
Resource library (labor, equipment, materials).

| Column | Type | Notes |
|---|---|---|
| rsrc_id | VARCHAR | Primary key |
| rsrc_short_name | VARCHAR | |
| rsrc_name | VARCHAR | |
| rsrc_type | VARCHAR | `RT_Labor`, `RT_Equip`, `RT_Mat` |
| unit_id | VARCHAR | `HR` (hours), `CY` (cubic yards), `TON`, `LF` (linear feet), `EA` (each) |
| cost_per_qty | DECIMAL | Rate per unit |
| max_qty_per_hr | INT | Crew size / capacity per hour; NULL for materials |

---

### TASKRSRC
Resource assignments — bridges TASK and RSRC.

| Column | Type | Notes |
|---|---|---|
| taskrsrc_id | VARCHAR | Primary key |
| task_id | VARCHAR | FK → TASK |
| proj_id | VARCHAR | FK → PROJECT |
| rsrc_id | VARCHAR | FK → RSRC |
| rsrc_type | VARCHAR | Copied from RSRC for easy filtering |
| target_qty | DECIMAL | Planned quantity |
| act_reg_qty | DECIMAL | Actual quantity to date |
| remain_qty | DECIMAL | Remaining quantity |
| target_cost / act_reg_cost / remain_cost | DECIMAL | |
| cost_per_qty | DECIMAL | Rate at time of assignment |
| pct_complete | DECIMAL | 0–100 |

---

## Key relationships

```
PROJECT ──< PROJWBS (self-join for hierarchy)
PROJECT ──< TASK
PROJWBS ──< TASK
TASK ──< TASKPRED (as successor)  >── TASK (as predecessor)
TASK ──< TASKRSRC >── RSRC
```

## Useful derived columns for Fabric notebooks / SQL

```sql
-- Convert hours to days (8hr calendar day)
target_drtn_hr_cnt / 8.0 AS target_drtn_days

-- Remaining duration as pct of original
(1.0 - (remain_drtn_hr_cnt / NULLIF(target_drtn_hr_cnt, 0))) * 100 AS sched_pct_complete

-- Is on critical path?
CASE WHEN total_float_hr_cnt = 0 THEN 1 ELSE 0 END AS is_critical

-- Relationship type readable
REPLACE(pred_type, 'PR_', '') AS rel_type_short   -- FS, SS, FF, SF

-- Lag in days
lag_hr_cnt / 8.0 AS lag_days
```

## Loading into Microsoft Fabric

1. Upload CSVs to a Fabric Lakehouse via **Files** section
2. Right-click each file → **Load to Tables** (auto-infers schema)
3. Or use a Fabric Notebook:

```python
df = spark.read.option("header","true").option("inferSchema","true").csv("Files/TASK.csv")
df.write.mode("overwrite").saveAsTable("p6_schedule.TASK")
```

Repeat for each table. Then define a semantic model / DirectLake dataset on top for Power BI.
