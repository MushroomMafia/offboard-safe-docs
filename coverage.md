---
layout: default
title: Coverage and action matrix
description: Native scanner coverage, severity, stored evidence, and supported remediation boundaries.
permalink: /coverage/
---

# Coverage and action matrix

Disabled Salesforce features are **Not Applicable**. A required permission or query failure makes coverage **Incomplete** without hiding findings from scanners that did run.

| Area                          | Severity | Evidence stored                                | 0.2 action disposition                                    |
| ----------------------------- | -------- | ---------------------------------------------- | --------------------------------------------------------- |
| Scheduled Apex                | Blocker  | Job/class, state, schedule                     | Abort after identity verification and `DELETE`            |
| Dashboard owner               | Blocker  | Dashboard identifier/name                      | Connection Required; write action deferred                |
| Dashboard running user        | Blocker  | Dashboard identifier/name and run-as reference | Connection Required; write action deferred                |
| Analytic subscription         | Blocker  | Source/owner/run-as/schedule when queryable    | Manual Action Required unless a documented path is proven |
| Pending approval              | Blocker  | Work item and parent type                      | Replace actor; never approve, reject, or delete           |
| Delegated approver            | Blocker  | Referencing users                              | Manual Salesforce Setup action                            |
| Record ownership              | Warning  | Object API/label and count only                | Transfer up to 10,000 records; never delete records       |
| Direct group/queue membership | Warning  | Group/queue name and type                      | Replace or remove; guarded restore where supported        |
| Manager references            | Warning  | Active report names/count                      | Manual Salesforce Setup action                            |
| Standard/default teams        | Warning  | Relationship, role, access                     | Replace or remove with compatible fields                  |
| Territory membership          | Warning  | Territory and role                             | Replace or remove when the feature/API permits            |
| In-flight asynchronous Apex   | Warning  | Job type and state                             | Abort after verified identity; no reassignment            |

## Always-visible manual checks

- Hard-coded approval-process approvers.
- Assignment and escalation rules.
- User IDs in Flow, Apex, formulas, custom metadata, or settings.
- Workflow email alerts and metadata-only automation.
- Arbitrary custom User lookup fields.
- Installed-package configuration.
- Named credentials, integrations, and off-platform systems.
- Dashboard and subscription write actions deferred from 0.2.

License Hygiene uses login and supported record create/modify activity. It does not claim to detect record views, every login, every metadata operation, or off-platform activity.
