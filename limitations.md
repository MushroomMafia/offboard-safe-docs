---
layout: default
title: Known limitations
description: Explicit product and coverage limitations for Offboard Safe 0.2.
permalink: /limitations/
---

# Known limitations

Offboard Safe 0.2 is guidance and guarded remediation—not a complete identity-governance product.

- It supports internal Salesforce users, not guest or Experience Cloud identities.
- A clean result means only **No Issues Found in Scanned Areas**.
- It does not discover every user ID embedded in metadata, code, formulas, custom settings, installed-package configuration, credentials, integrations, or off-platform systems.
- Analytic subscription scanning depends on documented objects exposed in the subscriber org.
- Dashboard owner, dashboard running-user, dashboard deletion/restore, and analytic-subscription write actions are deferred from 0.2.
- License Hygiene cannot see record views or every activity signal and never concludes that a user should be deactivated.
- Scheduled automation scans and notifies only; it never remediates or deactivates.
- Generic ownership transfer is capped at 10,000 records per action.
- Customer business records are never deleted.
- Salesforce validation rules, triggers, sharing, licenses, locks, and feature availability can reject an otherwise supported action.
- Usage-triggered cleanup means an unused org may retain eligible package records until the app runs again.
- Package uninstall does not reverse already committed customer-org mutations.

Unsupported operations remain visible as **Manual Action Required** or **Connection Required** rather than being approximated through undocumented endpoints.
