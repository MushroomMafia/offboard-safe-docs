---
layout: default
title: Installation and permissions
description: Supported Salesforce editions, permission boundaries, and initial Offboard Safe setup.
permalink: /installation/
---

# Installation and permissions

Offboard Safe supports Enterprise, Performance, Unlimited, and Developer editions. Install the managed package for administrators only.

## Permission sets

- **Offboard Safe Scanner**: search, scan, view, export, and delete package scan history.
- **Automation Manager**: configure scheduled scans, continuations, notifications, and activity assessment.
- **Remediation Operator**: preview and perform supported non-destructive transfer or replacement actions.
- **Destructive Remediator**: remove supported relationships or abort supported jobs after destructive confirmation.

Packaged permission sets grant app, tab, class, package-object, and custom-permission access. They do not grant broad Salesforce permissions. Operators still need the native permissions reported by preflight, including View All Data and View Setup and Configuration for scanning.

## Initial setup

1. Assign only the permission sets each administrator requires.
2. Grant required Salesforce-native permissions separately.
3. Open Offboard Safe and run preflight before the first scan.
4. Leave Automation disabled until its owner, notification user, cadence, and time zone have been reviewed.

Automation supports a 1–12 month interval and uses the scheduler owner's Salesforce time zone. It never deactivates a user or runs remediation.

## Dashboard actions in 0.2

Dashboard scanning is included. Dashboard owner, running-user, deletion, and restore actions are not enabled in 0.2 because the same-org Metadata API path has not completed its release capability proof. The app reports those actions as **Connection Required** or **Manual Action Required** and provides Salesforce guidance where available.
