
# APEX TRADE INTELLIGENCE (ATI)
# IMPLEMENTATION MASTER PLAN

**Document ID:** ATI-IMP-PLAN-001  
**Version:** 0.1  
**Date:** 10 December 2026  
**Branch:** main  
**Status:** IMPLEMENTATION TRANSITION APPROVED — TECHNICAL READINESS CONDITIONAL

**Project Motto:** Analyse Everything. Filter the Noise. One Decision at a Time.

---

# 1. PURPOSE

This document establishes the controlled transition of APEX TRADE INTELLIGENCE (ATI) from architecture planning into engineering implementation.

The purpose is to:

1. Establish an authoritative implementation roadmap.
2. Preserve the approved ATI architecture.
3. Define implementation stages and dependencies.
4. Establish engineering and testing requirements.
5. Protect project governance and owner authority.
6. Evaluate affordable and sustainable technology.
7. Prevent premature deployment and unsafe trading execution.
8. Maintain traceability between requirements, implementation, tests and approvals.

Historical decision recovery will continue as a separate documentation-reconciliation activity. Missing historical records must not be invented or treated as approved.

Implementation planning may proceed while historical recovery remains open, provided unresolved matters are properly controlled.

# 2. PROJECT SCOPE

## 2.1 Initial Product Scope

ATI initially focuses on:

- Forex markets.
- Gold market analysis.
- Evidence-based market intelligence.
- Multi-timeframe analysis.
- Strategy and methodology evaluation.
- Risk assessment.
- Trading decision support.
- Controlled MT5 demo integration.
- Performance monitoring and learning.

## 2.2 Initial Analysis Framework

The initial planning framework includes:

- H4, H1 and M15 multi-timeframe analysis.
- Market structure.
- Supply and demand.
- Smart Money Concepts (SMC).
- Inner Circle Trader (ICT).
- ATA methodology.
- Original ATS framework and its 21 topics.
- Break of Structure (BOS).
- Change of Character (CHoCH).
- Market Structure Shift (MSS), where defined.
- Order Blocks (OB).
- Fair Value Gaps (FVG).
- Liquidity analysis.
- Premium and discount.
- Currency strength and correlation.
- ATR and volatility.
- Spread and slippage.
- Trading sessions and Kill Zones.
- Economic news and fundamentals.
- Gold-specific market context.

All analytical concepts must have documented definitions and testable rules before being treated as operational logic.

## 2.3 Final Decision Output

ATI must produce one final decision classification:

- BUY
- SELL
- NO TRADE

NO TRADE is a valid and necessary outcome whenever evidence is insufficient, contradictory, outdated or unsafe.

ATI must not manufacture trading opportunities to increase signal frequency.

# 3. PRESERVED ARCHITECTURE

ATI retains its twelve technical modules:

| ID | Official Module |
|---|---|
| M01 | Core Foundation |
| M02 | Data Acquisition |
| M03 | Data Quality & Storage |
| M04 | Market Structure Engine |
| M05 | SMC & ICT Intelligence |
| M06 | ATA & ATS Intelligence |
| M07 | Market Context Engine |
| M08 | Central Decision Engine |
| M09 | Risk Management Engine |
| M10 | MT5 Execution Engine |
| M11 | Learning & Reporting Engine |
| M12 | Security & Monitoring Engine |

ATI also retains its eighteen functional departments:

1. Market Research
2. Technical Analysis
3. Strategy Intelligence
4. Price Action
5. Liquidity Intelligence
6. Volume & Volatility
7. Multi-Timeframe
8. Currency Intelligence
9. Session Intelligence
10. Risk Management
11. Trade Execution
12. Trade Surveillance
13. Journaling
14. Performance Analytics
15. Backtesting & Validation
16. System Health
17. Notifications
18. Learning Intelligence

The twelve modules and eighteen departments are different architectural layers.

The department-to-module relationship must be verified using authoritative evidence. No unverified assignment may be presented as approved.

# 4. NON-NEGOTIABLE GOVERNANCE

The following controls apply throughout ATI development.

## 4.1 Financial Controls

1. No paid subscription without explicit owner approval.
2. No software purchase without explicit owner approval.
3. No paid hosting or cloud commitment without explicit owner approval.
4. No paid market-data provider without explicit owner approval.
5. Prefer free and affordable technology wherever practical.
6. Document limitations of free services.
7. Evaluate future operating costs before adopting external dependencies.

## 4.2 Trading Safety

1. Demo-first development and validation are mandatory.
2. Live trading remains disabled unless separately authorized by the owner.
3. No real-money execution is authorized by this implementation plan.
4. M09 must independently authorize or reject every execution request before M10 can process it.
5. A BUY or SELL analytical decision does not automatically authorize an order.
6. Risk controls must be enforced independently of strategy preferences.
7. Safe failure and NO TRADE behavior must be tested.

## 4.3 System Governance

1. M11 cannot silently modify approved strategies or risk limits.
2. Strategy changes must be version-controlled.
3. Configuration changes must be auditable.
4. Historical decisions must not be fabricated or silently renumbered.
5. Existing architecture documents must not be deleted without verification and authorization.
6. Every implementation stage must have documented acceptance criteria.
7. Every release must have traceable testing evidence.
8. The owner retains authority over major architecture, financial and live-trading decisions.

## 4.4 Data and Audit Governance

ATI must preserve:

- Data-source identity.
- Data timestamps.
- Data quality results.
- Analytical evidence.
- Strategy versions.
- Decision history.
- Risk assessments.
- Execution events.
- Test results.
- Configuration changes.
- Audit records.

Data retention targets must be evaluated for technical and financial feasibility before they are promised as guaranteed capabilities.

# 5. CURRENT REPOSITORY BASELINE

The following documents were observed during the repository review on 10 December 2026:

| Document | Observed Status |
|---|---|
| module-register.md | Twelve-module register present |
| technical-requirements-specification.md | M01–M12 specifications present; draft and pending verification |
| communication-contracts.md | Foundational communication-contract documentation present |
| department-to-module-mapping.md. | Department register present; assignments pending verification; filename has a trailing period |
| ATI_12_Module_Consolidated_Verification_Report_v0.2.md | Documentary verification with outstanding conditions |
| ATI_Phase1_Condition_Closure_Register_v0.1.md | Partial documentary closure; technical conditions remain open |

Important repository finding:

The expected historical decision-register path was not found during the reviewed repository lookup:

docs/architecture/ATI_Historical_Decision_Recovery_Register_v0.3.md

Earlier register versions were visible. The actual latest historical register location and version must be verified before editing or replacing any historical record.

This plan does not claim that historical recovery is complete.

# 6. IMPLEMENTATION ROADMAP

## STAGE 0 — REPOSITORY AND BASELINE INTEGRITY

Purpose:

Establish a reliable source of truth before engineering work begins.

Activities:

1. Verify the authoritative repository and branch.
2. Verify the latest committed architecture documents.
3. Locate and verify the latest historical decision register.
4. Identify duplicate and similarly named files.
5. Verify document contents before any rename or deletion.
6. Preserve the twelve-module register.
7. Preserve the eighteen-department register.
8. Record outstanding architecture conditions.
9. Record unresolved historical conflicts.
10. Establish implementation-document version control.

Acceptance criteria:

- The source-of-truth document list is recorded.
- Existing historical evidence is preserved.
- Duplicate-file risks are documented.
- Outstanding conditions have traceable references.
- No unverified historical decision is represented as approved.

## STAGE 1 — AFFORDABLE TECHNOLOGY FEASIBILITY

Purpose:

Select a sustainable technology architecture that ATI can realistically develop and maintain.

Evaluation criteria:

1. Free-tier or no-cost availability.
2. Android-phone accessibility.
3. Browser-based development support.
4. Repository integration.
5. Automated testing capability.
6. Data acquisition capability.
7. Security and credential protection.
8. Data export and portability.
9. Backup and recovery.
10. Scalability.
11. Maintenance requirements.
12. Future operating costs.

Candidate technologies may include:

- Python-based backend services.
- API-based module communication.
- Lightweight web or Progressive Web Application interfaces.
- Controlled MT5 integration.
- GitHub-based version control.
- Portable database and file-storage options.

These are candidates for evaluation, not final technology approvals.

Acceptance criteria:

- Technology alternatives are compared.
- Free-tier restrictions are documented.
- Recurring costs are identified.
- Android development limitations are assessed.
- Data-provider availability and licensing are evaluated.
- The recommended architecture is documented.
- Material technology choices receive owner approval.

## STAGE 2 — M01 CORE FOUNDATION

Purpose:

Build the foundational software structure.

Required capabilities:

1. Application initialization.
2. Configuration management.
3. Configuration validation.
4. Module registration.
5. Dependency management.
6. Standardized communication interfaces.
7. Logging.
8. Error reporting.
9. Controlled shutdown.
10. Recovery procedures.
11. Environment separation.
12. Version management.

Acceptance criteria:

- The system initializes reproducibly.
- Invalid configuration is rejected safely.
- Modules can register through documented interfaces.
- Dependencies are identifiable.
- Errors are recorded consistently.
- Automated foundation tests pass.

## STAGE 3 — M02 DATA ACQUISITION

Purpose:

Acquire approved market and supporting information.

Required capabilities:

1. Forex market-data acquisition.
2. Gold market-data acquisition.
3. Standardized source adapters.
4. Historical data retrieval.
5. Live data retrieval where available and authorized.
6. Timestamp preservation.
7. Source identification.
8. Configurable collection intervals.
9. Connection monitoring.
10. Failure detection.
11. Controlled reconnection.
12. Data acquisition reporting.

Acceptance criteria:

- Every acquired dataset has source information.
- Timestamps are preserved.
- Missing or incomplete acquisition is reported.
- Data-source limitations are documented.
- Licensing and cost restrictions are respected.
- Invalid acquisition results are not silently accepted.

## STAGE 4 — M03 DATA QUALITY AND STORAGE

Purpose:

Validate, organize, preserve and retrieve ATI data.

Required capabilities:

1. Data normalization.
2. Missing-record detection.
3. Duplicate detection.
4. Stale-data detection.
5. Malformed-data detection.
6. Data-quality reporting.
7. Historical storage.
8. Data retrieval.
9. Portable export.
10. Backup management.
11. Restoration testing.
12. Audit-record preservation.
13. Integrity verification.
14. Retention management.

Acceptance criteria:

- Invalid records can be identified and quarantined.
- Data-source provenance is preserved.
- Validated records can be retrieved.
- Backup and restoration procedures are tested.
- Data-integrity checks are reproducible.
- Retention targets are evaluated realistically.

## STAGE 5 — M04 MARKET STRUCTURE ENGINE

Purpose:

Identify and evaluate objective market-structure information.

Required capabilities:

1. Swing-high identification.
2. Swing-low identification.
3. Structural highs and lows.
4. BOS detection.
5. CHoCH detection.
6. Trading-range analysis.
7. Multi-timeframe structure.
8. Premium and discount analysis.
9. Structural event history.
10. Conflicting-structure reporting.

Acceptance criteria:

- Rules are objectively defined.
- Events are timestamped.
- Calculations are reproducible.
- Historical replay tests are available.
- Conflicting observations are reported.
- False-positive behavior is evaluated.

## STAGE 6 — M05 SMC AND ICT INTELLIGENCE

Purpose:

Evaluate approved SMC and ICT concepts.

Required capabilities:

1. Order Block candidate identification.
2. Fair Value Gap identification.
3. Liquidity-pool analysis.
4. Liquidity-sweep analysis.
5. Displacement evaluation.
6. Premium and discount confluence.
7. Kill Zone analysis.
8. Multi-timeframe evaluation.
9. Evidence recording.
10. Confirmation and invalidation handling.

Acceptance criteria:

- Each concept has an explicit definition.
- Identification rules are testable.
- Candidate and confirmed observations are distinguished.
- Invalidated observations are recorded.
- Historical tests evaluate false positives.
- Analytical evidence is traceable.

## STAGE 7 — M06 ATA AND ATS INTELLIGENCE

Purpose:

Implement ATI's approved ATA and ATS frameworks.

Required capabilities:

1. Preserve the original ATS 21-topic framework.
2. Recover and verify authoritative methodology rules.
3. Assign unique identifiers to methodology rules.
4. Version-control methodology configurations.
5. Evaluate applicable market conditions.
6. Identify confluences.
7. Identify methodology conflicts.
8. Record supporting evidence.
9. Support historical replay.
10. Evaluate methodology performance.

Acceptance criteria:

- Authoritative rule definitions are available.
- Unverified rules are not represented as approved.
- Every rule has an identifier and version.
- Methodology results are reproducible.
- Overlapping evidence is not double-counted without justification.

## STAGE 8 — M07 MARKET CONTEXT ENGINE

Purpose:

Evaluate broader market conditions affecting trading decisions.

Required capabilities:

1. Currency-strength analysis.
2. Currency-correlation analysis.
3. ATR calculations.
4. Volatility analysis.
5. Spread assessment.
6. Slippage assessment.
7. Economic-calendar integration.
8. News and fundamental context.
9. Gold-market context.
10. Session information.
11. Market-condition warnings.
12. Context freshness validation.

Acceptance criteria:

- Formulas and lookback periods are documented.
- Sources and timestamps are recorded.
- Outdated context is identified.
- Missing information is not treated as confirmed evidence.
- Context outputs are reproducible.

## STAGE 9 — M08 CENTRAL DECISION ENGINE

Purpose:

Integrate analytical evidence and produce ATI's final decision.

Required capabilities:

1. Receive M04–M07 outputs.
2. Evaluate multi-timeframe agreement.
3. Evaluate methodology confluence.
4. Identify contradictory evidence.
5. Evaluate market context.
6. Apply mandatory decision gates.
7. Separate evidence quality from confidence.
8. Produce BUY, SELL or NO TRADE.
9. Record decision explanations.
10. Preserve evidence references.
11. Record decision timestamps.
12. Deliver proposed decisions to M09.

Acceptance criteria:

- Every decision is traceable.
- Contradictory evidence is handled explicitly.
- Missing or stale evidence cannot silently support a trade.
- NO TRADE is available as a normal outcome.
- The decision can be reconstructed from stored evidence and rule versions.

## STAGE 10 — M09 RISK MANAGEMENT ENGINE

Purpose:

Independently protect the system against unacceptable trading risk.

Required capabilities:

1. Position-sizing calculations.
2. Stop-loss validation.
3. Take-profit validation.
4. Risk-to-reward evaluation.
5. Exposure controls.
6. Account-equity checks.
7. Margin checks.
8. Drawdown monitoring.
9. Execution eligibility checks.
10. Independent authorization or rejection.

Acceptance criteria:

- Risk formulas are documented.
- Owner-approved risk limits exist before operational use.
- M09 can veto every execution request.
- Risk limits cannot be increased automatically.
- Rejected execution requests are logged.
- Risk-control tests pass.

No numerical live-risk limits are approved by this document.

## STAGE 11 — M10 MT5 EXECUTION ENGINE

Purpose:

Provide controlled execution integration, beginning with demo environments.

Required capabilities:

1. MT5 connectivity.
2. Environment identification.
3. Demo-account isolation.
4. Authorized order requests.
5. Order validation.
6. Duplicate-request prevention.
7. Order-status tracking.
8. Timeout handling.
9. Rejection handling.
10. Requote handling.
11. Partial-fill handling.
12. Position reconciliation.
13. Emergency stop and safe shutdown.

Acceptance criteria:

- Demo connectivity is reproducible.
- M09 authorization is mandatory.
- Duplicate orders are prevented.
- Execution failures are logged.
- Recovery behavior is tested.
- Live execution remains disabled.

## STAGE 12 — M11 LEARNING AND REPORTING ENGINE

Purpose:

Maintain transparent records and evaluate system performance.

Required capabilities:

1. Decision journaling.
2. Trade journaling.
3. NO TRADE recording.
4. Rejected-opportunity recording.
5. Performance reporting.
6. Execution-cost analysis.
7. Strategy evaluation.
8. Historical reporting.
9. Portable exports.
10. Learning recommendations.

Acceptance criteria:

- Decisions and outcomes are traceable.
- Performance metrics have documented formulas.
- Costs are included in performance analysis.
- Learning recommendations are explainable.
- No learning process silently changes approved trading rules.

## STAGE 13 — M12 SECURITY AND MONITORING ENGINE

Purpose:

Protect ATI's operation, data and system integrity.

Required capabilities:

1. Authentication.
2. Role and permission controls.
3. Secret management.
4. Security-event logging.
5. System-health monitoring.
6. Integrity monitoring.
7. Backup monitoring.
8. Alert management.
9. Incident handling.
10. Recovery procedures.
11. Configuration-change auditing.
12. Security testing.

Acceptance criteria:

- Access boundaries are documented.
- Secrets are not committed to the repository.
- Security events are recorded.
- Monitoring failures are detectable.
- Backup and recovery procedures are tested.
- A threat model is documented.

# 7. INTEGRATION ARCHITECTURE

The intended high-level flow is:

M01 — Foundational coordination.

M02 — Market and supporting data acquisition.

M03 — Data validation and storage.

M04 — Market structure analysis.

M05 — SMC and ICT intelligence.

M06 — ATA and ATS intelligence.

M07 — Market context analysis.

M08 — Central decision integration.

M09 — Independent risk authorization.

M10 — Authorized MT5 execution.

M11 — Journaling, reporting and learning.

M12 — Security, monitoring and integrity.

The flow is subject to detailed interface contracts and dependency verification.

No module may bypass mandatory security or risk controls.

# 8. COMMUNICATION CONTRACT REQUIREMENTS

Every inter-module communication contract must define:

1. Message identifier.
2. Source module.
3. Destination module.
4. Message type.
5. Schema version.
6. Timestamp.
7. Correlation identifier.
8. Payload structure.
9. Validation rules.
10. Authentication and authorization.
11. Timeout behavior.
12. Retry behavior.
13. Duplicate protection.
14. Error response.
15. Audit requirements.

Module-specific schemas must be machine-testable.

# 9. TESTING AND VALIDATION FRAMEWORK

ATI must use multiple testing levels.

## 9.1 Unit Testing

Test individual calculations, rules, functions and components.

## 9.2 Integration Testing

Verify communication and data exchange between modules.

## 9.3 Contract Testing

Verify that module inputs and outputs follow documented schemas.

## 9.4 Historical Replay Testing

Evaluate analytical rules against historical data.

## 9.5 Out-of-Sample Testing

Evaluate performance using data not used to develop or tune the rules.

## 9.6 Stress Testing

Evaluate behavior during unusual volatility, poor data, connectivity failure and adverse execution conditions.

## 9.7 Security Testing

Evaluate access control, secret handling, data integrity and failure recovery.

## 9.8 Forward Demo Validation

Operate in a controlled demo environment for a predeclared evaluation period.

Testing must include realistic trading costs where applicable, including spread, commission, slippage and execution limitations.

Historical performance alone must never be treated as proof of future profitability.

# 10. RELEASE AND AUTHORIZATION GATES

| Gate | Required Evidence |
|---|---|
| G0 | Repository and document baseline verified |
| G1 | Technology feasibility evaluated and approved |
| G2 | M01 foundation and contracts tested |
| G3 | M02 and M03 data pipeline tested |
| G4 | M04–M07 analytical rules tested |
| G5 | M08 and M09 decision and risk controls tested |
| G6 | Owner-approved bounded demo deployment |
| G7 | Forward demo validation completed |
| G8 | Separate explicit live-operation authorization |

Passing one gate does not automatically pass the next gate.

Gate approvals must be recorded.

# 11. OPEN CONDITIONS

The following matters remain tracked until supported by sufficient evidence:

1. Historical decision recovery.
2. Conflicting historical decision identifiers.
3. Verification of all eighteen department-to-module assignments.
4. Detailed machine-testable module communication contracts.
5. Measurable module acceptance criteria.
6. Module ownership and dependency boundaries.
7. M09 risk-control specifications.
8. M10 execution-safety specifications.
9. M12 threat model and security specifications.
10. Affordable technology feasibility.
11. Market-data availability and licensing.
12. Automated testing evidence.
13. Cross-module integration evidence.
14. Forward demo validation.

Starting implementation does not automatically close these conditions.

# 12. IMPLEMENTATION WORKING RULES

1. Work in small, verifiable stages.
2. Preserve existing approved architecture.
3. Verify existing files before editing them.
4. Never delete a file merely because its name resembles another file.
5. Use version-controlled changes.
6. Test before declaring completion.
7. Record failed tests and unresolved defects.
8. Document technology limitations.
9. Keep demo and live environments separate.
10. Obtain owner approval for material scope, financial, risk and live-trading changes.

# 13. IMMEDIATE NEXT ACTIONS

The next work sequence is:

1. Verify the authoritative historical decision-register location.
2. Verify the complete M01–M12 technical-requirements document.
3. Resolve the department-mapping filename and verify possible duplicate files.
4. Record the remaining architecture conditions.
5. Conduct the affordable technology feasibility evaluation.
6. Recommend a no-cost-first technology stack.
7. Obtain approval for the selected implementation foundation.
8. Begin M01 foundation development only after its requirements and acceptance tests are sufficiently defined.

# 14. DOCUMENT STATUS AND AUTHORITY

This document authorizes the controlled transition into implementation planning and preparatory engineering.

It does not:

- Declare all modules fully approved.
- Declare all technical requirements complete.
- Approve unverified department assignments.
- Close historical decision recovery.
- Authorize paid services or purchases.
- Authorize live trading.
- Guarantee profitability.
- Declare ATI production-ready.

All outstanding conditions remain subject to evidence-based closure.

---

# APEX TRADE INTELLIGENCE

**Analyse Everything. Filter the Noise. One Decision at a Time.**
