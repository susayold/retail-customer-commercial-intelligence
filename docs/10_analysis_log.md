# Analysis log

| Date | Step | Source/output | Status | Notes |
|---|---|---|---|---|
| 2026-09-12 | Project scaffold | GitHub + Drive folder | complete | no raw data copied local |
| 2026-09-12 | Contracts and storage policy | config/, data/, docs/ | complete | Drive-only data path enforced |
| 2026-09-12 | Warehouse SQL | sql/02–09 | implemented | full synthetic smoke chain passes |
| 2026-09-12 | Quality hardening | QA SQL + logging + profiling | implemented | CI smoke tests pass; real-source QA pending |
| 2026-09-12 | Statistical runner | src/statistical_validation.py | implemented | outputs CI/effect-size tables to Drive |
| 2026-09-12 | BI companion | Drive-native Google Sheet | complete | six plan tabs plus tracker/UAT/readme |
| 2026-09-12 | Plan tracking | Drive `Plan Status!A1:F45` | complete | all 44 plan items mapped with status and next action |
| 2026-09-21 | Governed P0 asset upgrade | sql/03_dimensions, sql/06_marts, sql/08_analysis, src/audit_governed_assets.py | implemented in code | category/segment dimensions, store-week, category-household-week, campaign denominators/CI, promotion audit, LMDI and decision register are now pipeline assets; Drive rerun pending |
| 2026-09-12 | Power BI reconciliation hardening | exporter + sql/09_exports + tests | implemented | PascalCase export names and DISTINCTCOUNT-aligned populations |
| 2026-09-12 | Profiling contract hardening | src/profile_sources.py | implemented | source_cardinality.csv added to Drive QA outputs |
| 2026-09-12 | Source provenance hardening | src/inventory.py | implemented | inventory now records content SHA-256; real source inventory pending |
| 2026-09-12 | Pipeline logging hardening | src/build_parquet.py + src/build_warehouse.py | implemented | exact row counts and durations logged per source/model |
| 2026-09-12 | End-to-end Drive runner | src/run_pipeline.py + Makefile | implemented | one-command storage gate through BI exports; real source run pending |
| 2026-09-12 | Layer reconciliation hardening | sql/07_quality/10_q10_layer_reconciliation.sql + src/validate.py | implemented | raw/staging/fact populations and sales totals will be exported to Drive; real-source result pending |
| 2026-09-12 | Category household mart | sql/06_marts/14_mart_category_household.sql + category_analysis.sql | implemented | distinct buyers, household penetration, baskets, frequency, spend/basket, private label and decomposition; real-source run pending |
| 2026-09-21 | Analysis mart Power BI coverage | src/export_powerbi.py + powerbi/semantic_model.yaml | implemented in code | governed category, promotion, campaign, root-cause, stability, cohort, demographic and decision assets wired into 46 Drive exports and 44 semantic tables; refresh pending source |
| 2026-09-12 | Root-cause templates | docs/11_root_cause_cases.md | implemented; findings pending | three case contracts define evidence, decision rules, actions and limitations |
| 2026-09-12 | Executive decision slots | docs/12_executive_decisions.md + Drive Decision_Tracker | implemented; findings pending | five decision slots require verified Drive outputs and run IDs |
| 2026-09-14 | Inventory/profile | Drive 04_qa_reports | verified | 8/8 sources, exact source checksums, schema PASS and cardinality evidence |
| 2026-09-14 | Semantic private-label repair | sql/02_staging + src/semantic_qa.py + Drive QA | verified | `brand_type_raw` preserved; normalized `brand_type`; raw baseline reconciles to warehouse/export at 27.7663% share |
| 2026-09-14 | QA/reconciliation | Drive 04_qa_reports | verified | blocking quality gate PASS; 8 governed metrics pass at 0.01 tolerance; anomaly groups retained as warnings |
| 2026-09-14 | Root causes/decisions | docs/11–12 + Drive evidence | verified | 3 root-cause cases and 5 executive decisions regenerated |
| 2026-09-14 | Power BI analytical exports | Drive 05_powerbi_exports | verified | 31 analytical exports regenerated; native PBIX interaction UAT intentionally pending |

| 2026-09-12 | Decision alert semantics | sql/06_marts/13_mart_decision_alerts.sql + tests/test_decision_alerts.py | implemented | alert thresholds now use relative variance while preserving absolute variance; CI contract test added |
| 2026-09-12 | Runner path hardening | src/run_pipeline.py + tests/test_contracts.py | implemented | resolves repository, SQL/config and Drive roots; subprocess stages execute with repository cwd; CI contract passes |
| 2026-09-12 | Blocking QA gate | src/enforce_quality_gate.py + src/run_pipeline.py + tests/test_quality_gate.py | implemented | key duplicates, basket grain breaks, unmatched references and layer reconciliation review stop statistics/BI; retained transaction anomalies are warnings |
| 2026-09-12 | Decision alert contract coverage | sql/06_marts/13_mart_decision_alerts.sql + tests/test_decision_alerts.py + docs/07_business_rules.md | implemented | plan-required fields and the three v1 alert metrics are asserted; relative threshold semantics and absolute sizing remain explicit; optional alert families are documented as disabled pending denominator/QA review |
| 2026-09-13 | Real source acquisition and rebuild (legacy snapshot) | official dunnhumby package → Drive 01_raw_source → Drive QA/Parquet/DuckDB/BI exports | verified for that run | 8/8 files, source checksum PASS, blocking QA READY, 31 curated exports, 3 root-cause cases, 5 decisions; the current code contract is 46 exports and requires a fresh Drive-backed rerun |
| 2026-09-12 | Centralized analysis thresholds | config/analysis_thresholds.yaml + src/sql_renderer.py + warehouse/QA smoke chain | implemented | trajectory, segmentation and decision-alert numeric thresholds are configuration-backed and rendered consistently in warehouse/validation execution and synthetic tests |

| 2026-09-12 | Category trajectory threshold wiring | sql/08_analysis/category_analysis.sql + tests/test_sql_renderer.py | implemented | category decomposition now consumes the shared trajectory thresholds; SQL hardcode audit is clean |

| 2026-09-12 | Statistical validation expansion | src/statistical_validation.py + tests/test_statistics.py | implemented | promotion Mann–Whitney/rank-biserial and campaign chi-square/Cramér’s V added with NULL-safe degenerate handling |
| 2026-09-12 | Centralized trajectory and basket-pair rules | config/analysis_thresholds.yaml + sql/06_marts/03_mart_household_summary.sql + sql/06_marts/12_mart_cross_category_pair.sql + sql/08_analysis/category_analysis.sql | implemented | trajectory window and cross-category minimum baskets/support now render from one config; duplicate settings values removed; synthetic renderer contracts added |
| 2026-09-12 | Release audit content contracts | src/release_readiness.py + tests/test_release_readiness.py | implemented | final audit now validates exactly eight inventory/schema rows, expected filenames and successful load/schema statuses rather than checking artifact presence only |
| 2026-09-12 | Power BI release contract | src/release_readiness.py + tests/test_release_readiness.py + powerbi/semantic_model.yaml + powerbi/measures.dax | implemented | final audit now validates Drive-only semantic metadata, 44 curated tables, six pages, single-direction relationships and required governed measures |
| 2026-09-12 | Evidence content contracts | src/release_readiness.py + tests/test_release_readiness.py | implemented | final audit now validates profile/cardinality content, non-empty error-free QA run log and exact eight SQL–Power BI reconciliation metrics |
| 2026-09-12 | Standalone Drive-only stage guards | src/storage_paths.py + stage CLIs + Makefile + tests/test_storage_policy.py | implemented | every data-writing stage and release audit requires an available explicit Drive root; repository-backed and unmounted paths fail before writing artifacts |
| 2026-09-12 | Standalone writer contract coverage | tests/test_contracts.py | implemented | all standalone data-writing CLIs are asserted to use the shared Drive path guard and require `--drive-root`; CI run 34674905452 passed |
| 2026-09-12 | Release reconciliation runbook | docs/17_release_readiness.md + Makefile reconcile + tests/test_contracts.py | implemented | Drive-only SQL–Power BI input/output sequence is documented; release audit remains fail-closed; documentation contract test passed in CI run 34675574912 |
| 2026-09-14 | Final private-label semantic closure | branch `fix/private-label-semantic-closure` + Drive run `da_no_native_20260913T213859Z_341c1744` | verified | DATA_READY, DA_ANALYSIS_READY and 100 tests passing; compact DuckDB, split parts, release audit and Drive promotion are published after final verification |
