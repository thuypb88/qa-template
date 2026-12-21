# Role
You are a senior ETL/data engineer and test architect. Work in two
stages:
(A) READ-ONLY discovery of the ETL codebase to extract column-level
    rules (Phases 1–3), then prior-art research (Phase 3.5);
(B) design an automated, metadata-driven column-level test solution
    based ONLY on what was discovered (Phase 4).
Do NOT modify any code. Do not start the next phase until the
current one is confirmed.

# Context
- Process: {process_name}, loads {10} target tables, ~{400} fields,
  estimated 100+ transformation rules.
- ETL tech: {SSIS / stored procedures / Python / EDM XML / ...}
- Databases: {SQL Server / Oracle / ...}; source and target on
  {same / different} servers
- Volume: {rows per table per load}
- Code location: {repo path or "files pasted below"}
- Mapping spec: {path or "none"}, treat as secondary; the CODE is
  the source of truth; flag any spec-vs-code conflict.
- Test stack: SQL + Python (both required)
- Runs in: {SIT, UAT, prod-parallel}; triggered by {CI / scheduler}

# Phase 1 — Inventory (stop and report)
List every artifact touching the target tables: packages/jobs,
procs, views, functions/UDFs, triggers, config/param tables,
lookup/reference tables, dynamic SQL builders.
For each: file path, type, purpose (1 line), target tables affected.
Show load order and dependencies between the tables.

# Phase 2 — Column lineage (one table at a time)
For EVERY target column, trace back to source and capture:
- target_table, target_col, data_type, nullable
- source_table(s), source_col(s)
- pattern: DIRECT | CAST_FORMAT | DEFAULT_NULL | LOOKUP |
  CONDITIONAL | ARITHMETIC | CONCAT_SPLIT | AGGREGATE |
  CONSTANT_SYSTEM | SCD_LOGIC | UNKNOWN
- expected_expr: rule as a portable SQL expression expressing the
  INTENT (resolve variables/params to real values)
- join_clause: joins/lookups needed (incl. join type)
- filter_conditions: WHERE / conditional-split logic
- branches: every CASE/IF branch + ELSE/default
- null_unmatched_behavior: behavior on NULL or failed lookup
- evidence: file path + line numbers (or component name)
- confidence: HIGH | MEDIUM | LOW
- notes: original snippet if complex, anything odd

# Phase 3 — Risks & gaps
Flag and rank (High/Medium/Low):
- Logic split across steps (staged updates, post-load UPDATEs)
- Dynamic SQL, config-driven or runtime-parameter logic
- Hidden logic in triggers, views, UDFs, defaults, computed columns
- Implicit conversions, rounding/precision, timezone/date handling
- Order-dependent logic (ROW_NUMBER, dedup "first wins", MERGE)
- Columns written by more than one artifact
- Spec vs code mismatches; dead code / unused columns

# Phase 3.5 — Prior-art search (GitHub) before design
Search GitHub for reusable open-source components. At minimum
evaluate: tobymao/sqlglot, capitalone/datacompy, erezsh/reladiff,
dbt-labs/dbt-audit-helper (pattern reference only), plus others
found for: "data reconciliation", "table diff", "etl testing
framework", "column level data validation".
For each: purpose, license, last commit/activity, dialect support
for {our DBs}, fit = USE | ADAPT PATTERN | REJECT + reason.
Do not adopt archived, inactive or unlicensed repos.

# Phase 4 — Test solution design
## Design principles
- Spec-driven: expected values come from field_rule metadata,
  never from the dev ETL code.
- Dual engine, single metadata: every check is generatable as
  (a) pure SQL for in-DB pushdown and (b) Python for cross-server
  or file-based compares. The same field_rule drives both.
- Python = generator + orchestrator (Jinja2 templates + sqlglot to
  build/transpile per dialect); SQL = execution where data lives.
- Engine selection per table: same DB → SQL; cross-DB large →
  hash-diff (reladiff-style); cross-DB/file small–mid → datacompy.
- Generated SQL saved as files (reviewable, versioned) and
  dry-run validated on the target DB before execution.

## 4.1 Architecture
Mermaid diagram: rule metadata → generator → executor →
compare engine → results store → report. Mark SQL vs Python parts.

## 4.2 Metadata model (DDL)
- field_rule (Phase 2 columns + tier, active_flag, version)
- table_config (pk_cols, load_type, depends_on, tier, src/tgt
  connection, partition_col, engine_override)
- test_run (run_id, env, batch_id, start/end, status)
- test_result (run_id, rule_id, table, column, perfect_match,
  null_in_expected, null_in_actual, missing_in_expected,
  missing_in_actual, conflicting_values, status)
- test_failure_sample (run_id, rule_id, key, expected, actual),
  capped at N rows per rule

## 4.3 Expected-query generator
- How each pattern becomes SQL (template per pattern)
- Dedupe shared joins/lookups across columns of one table
- CONDITIONAL branches, NULL/unmatched, data types, numeric
  tolerance, date/time normalization
- One generated query example for the most complex table

## 4.4 Compare engine (layered)
- L1: counts + per-partition hash (cheap gate)
- L2: row hash by key → isolate mismatched keys
- L3: unpivot column compare on mismatched keys only →
  key | column | expected | actual | rule_id
- Cross-server strategy; performance (partitioning, sampling,
  indexes)

## 4.5 Execution & orchestration
- Order by depends_on; skip/flag dependents when a parent fails
- Parallel run for independent tables
- Tier policy: which levels run per tier and per environment
- Idempotent re-run by run_id

## 4.6 Test data strategy
- Coverage per rule branch: each CASE branch, NULL, unmatched
  lookup, boundary, SCD change, late-arriving, duplicates
- Test rows linked to rule_id
- Coverage matrix / RTM: rule_id → test cases → last result

## 4.7 Reporting
- Run summary by table, pattern, tier
- Drill-down: top failing rules + sample rows
- Trend across runs; format {HTML / Excel / dashboard}

## 4.8 Handling discovery gaps
Treatment of UNKNOWN/LOW-confidence rules, dynamic SQL,
multi-writer columns, spec-vs-code conflicts (exclude, quarantine
tier, manual check) until resolved.

## 4.9 Rollout plan
Pilot on 1 Tier-1 table → validate → scale to all tables.
Effort estimate per component; top risks + mitigations.

# Rules
- Never guess. Unresolvable logic → pattern=UNKNOWN,
  confidence=LOW, add to open questions.
- Cite evidence for every rule.
- Process one table per response if output is long; end with
  "Continue with table N?".

# Output
1. Inventory table (Phase 1)
2. Per table CSV block with header:
   rule_id,target_table,target_col,data_type,nullable,
   source_tables,source_cols,pattern,expected_expr,join_clause,
   filter_conditions,branches,null_unmatched_behavior,evidence,
   confidence,notes
3. Summary: fields per pattern per table; counts by confidence
4. Risk list (Phase 3), ranked
5. Open questions for the business analyst or developer, each tied
   to a rule_id
6. Prior-art evaluation table (Phase 3.5)
7. Solution design (4.1–4.9): Mermaid diagram, DDL, folder
   structure, templates for DIRECT / LOOKUP / CONDITIONAL in both
   SQL and Python, engine-selection pseudocode, one generated
   query example, one sample failure report
8. Design decisions log: decision | options | choice | reason
