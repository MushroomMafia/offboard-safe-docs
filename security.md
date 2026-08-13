---
layout: default
title: Security reporting
description: Private vulnerability reporting and response expectations for Offboard Safe.
permalink: /security/
---

# Security reporting

Do not disclose suspected vulnerabilities in a public issue.

[Report an Offboard Safe vulnerability privately](https://github.com/MushroomMafia/offboard-safe-docs/security/advisories/new) through GitHub Private Vulnerability Reporting. Include the affected package version, impact, sanitized reproduction, and any safe proof of concept. Never include customer data, production access tokens, or authentication URLs.

MushroomMafia targets acknowledgment within two business days and an initial severity/triage update within five business days. For a confirmed critical issue, we target a safe remediation or mitigation within 30 days when Salesforce packaging and security-review constraints permit. We will communicate when a platform constraint changes that target.

## Security boundaries

- Package custom permissions never replace Salesforce-native permissions.
- Customer-record mutations use current-state checks and user-mode query/DML.
- Every mutation requires a current preview and explicit confirmation.
- Customer business records are never deleted.
- Dynamic identifiers are schema-derived or fixed allowlists.
- CSV exports neutralize spreadsheet formulas.
- The app has no external telemetry or MushroomMafia data service.
- Dashboard metadata mutation is disabled in 0.2.
