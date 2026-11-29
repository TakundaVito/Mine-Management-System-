# KMC production and assurance implementation

Baseline checked: 29 November 2026. IRMA's website identifies v1.0 as the current standard. Use its normative guidance alongside the standard; v2.0 is a draft. This document is an implementation backlog, not a conformity assessment or exhaustive legal register.

Source: https://responsiblemining.net/what-we-do/standard/irma-mining-standard/

## Current gaps

The deployed application is a demonstration. Its role chooser does not authenticate staff. Browser storage is editable, device-local, and unsuitable as an authoritative mine record. Anonymous reports are not confidential. Evidence references are not verified documents. Review buttons are not independent approvals. No plant alarms or emergency notifications are delivered.

## Release 1: protected foundation

- Dedicated mine database and private document storage; isolate company/mine records.
- Invite-only accounts, password recovery, privileged-user MFA, session revocation, and account deactivation.
- Server-enforced department membership and role permissions; no self-assigned privileges.
- Separate confidential grievance access from operations, worker directory, and exports.
- Server-generated record IDs/timestamps; immutable application audit events with actor, action, prior/new version and reason. Database administrators remain privileged; independent retention controls required for stronger assurances.
- Document versioning, malware/file validation, private signed downloads, approved retention and lawful deletion workflows.
- Backup and restore drills, recovery targets, monitoring, security review and cross-mine access tests.
- Production configuration must fail closed; demo mode must remain separately labelled and isolated.

## Release 2: controlled operations

- Worker/contractor assignments, shift rosters, attendance corrections and independent review; approved rules for overtime and fatigue rather than invented thresholds.
- Training competencies, assessments, authorised assessors, certificates, expiry reminders, and task authorisations.
- Control-room equipment/event registry, escalation acknowledgements, unresolved handovers, linked faults and independently accepted handovers.
- Risk assessments, hazards, incidents/near misses, root-cause investigations and corrective/preventive action effectiveness reviews.
- Permit-to-work, isolation/lockout registers and approved procedures; software records never authorise plant operation or replace physical isolation verification.
- Inspections, asset maintenance, work orders, calibration and planned maintenance.
- Emergency plans, current contact lists, drills, evacuation/muster reconciliation, delivery-tested alerts and lessons learned.
- Export preview/redaction, least-privilege export approval, export audit records and manual WeChat sharing. Confidential complaints and medical details excluded by default.

## Release 3: responsible-mining assurance

- Requirement-level IRMA register including applicability, rationale, version, accountable owner, evidence, reviewer, findings, deadlines and closure effectiveness. Unassessed is the default; never derive conformity from feature availability.
- Legal/permit obligations register maintained by competent Zimbabwe advisers, with renewal dates and evidence.
- Worker and community grievance case management, confidential or anonymous intake/follow-up, non-retaliation safeguards, conflicts-of-interest handling, appeals and remedy tracking.
- Environmental and social impacts, stakeholder engagement, human rights due diligence and applicable consent/land/resettlement processes.
- Monitoring for water, emissions, noise, biodiversity, chemicals, waste and tailings, using approved sampling plans, units, validated limits and laboratory quality controls.
- Community health/security risks, contractor/supply-chain due diligence, closure/rehabilitation plans and financial provision evidence.
- Independent auditor access, evidence packages and complete finding history. Restricted material needs explicit disclosure approval.

## Acceptance gates

1. No unauthenticated reads of operational records; no department or mine boundary bypass.
2. Worker accounts cannot modify roles, audit events or confidential cases.
3. Approval and evidence changes require authenticated actors and server timestamps.
4. Exports omit confidential case data and medical information unless separately authorised.
5. Backup restoration and access revocation are demonstrated.
6. Safety professionals validate workflows, escalation routes, training and response procedures.
7. Qualified reviewers confirm Zimbabwe obligations and requirement mappings before claims of conformity.

## Required setup decisions

A dedicated backend project is required; existing connected projects belong to school management and distribution systems. Select the Supabase organisation before creating the KMC project. Site policies, approved thresholds, responsible officers, retention rules, emergency contacts and legal/assessment evidence must be supplied and validated by KMC before operational use.
