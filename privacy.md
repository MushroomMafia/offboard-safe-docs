---
layout: default
title: Privacy policy
description: What Offboard Safe processes, where data stays, and how long package-owned records are retained.
permalink: /privacy/
---

# Privacy policy

Effective August 13, 2026.

Offboard Safe processes Salesforce data inside the installing customer's Salesforce org. MushroomMafia receives no scan, user, finding, remediation, credential, or activity data. The product has no telemetry, licensing callback, advertising, or external data store.

## Data stored in the customer org

The package stores selected and requesting users, execution/coverage/risk states, object-level ownership counts, setup-artifact identifiers needed for findings, supported activity timestamps and object names, exclusions, and per-item remediation audit results.

Ownership scans do not retain customer record IDs or field values. A confirmed ownership transfer enumerates current record IDs only during the action workflow. Digest notifications contain names, counts, coverage, and an authenticated app link—not customer field values.

## Retention

- Scans and completed run groups: 90 days.
- Restorable before-state payloads: 30 days.
- Remediation audit headers and items: 365 days.
- Non-excluded license-hygiene monitoring state: 90 days after the last assessment.
- License-hygiene exclusions: until restored or package data is removed.

Cleanup is bounded and usage triggered. An unused org can retain eligible package records until Offboard Safe runs again.

## Connections and uninstall

Dashboard metadata mutation is disabled in 0.2. No OAuth token is shipped with the package. Offboard Safe sends no data to MushroomMafia.

Uninstalling removes package components and package-owned data according to Salesforce managed-package behavior. It cannot reverse customer-org changes an administrator already confirmed and committed.

For privacy questions, use the private contact instructions on the [support page]({{ '/support/' | relative_url }}); do not include customer data or secrets in a public issue.
