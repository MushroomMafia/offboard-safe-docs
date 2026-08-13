---
layout: default
title: Remediation and recovery
description: How Offboard Safe previews, confirms, executes, verifies, and audits supported administrator actions.
permalink: /remediation/
---

# Remediation and recovery

Remediation is always administrator initiated. Scheduled jobs never remediate or deactivate users.

1. Select compatible current findings for one inactive user.
2. Select one action meaning and, when needed, an active internal replacement user.
3. Review current counts, permissions, compatibility warnings, unsupported items, and irreversible effects.
4. Confirm within 15 minutes by typing the inactive username, or `DELETE` for destructive relationship/job actions.
5. Monitor per-item success, skip, or sanitized failure results. Retry failed items only.
6. Review the automatic verification scan.

Customer business records can be transferred in bounded actions but are never deleted. Before-state is limited to what is required to recreate a supported direct relationship and expires after 30 days. Scheduled-job and asynchronous-job aborts are irreversible.

Uninstalling the package does not reverse changes already confirmed and committed in the customer org.
