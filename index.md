---
layout: default
title: Safer Salesforce offboarding
description: Scan inactive Salesforce users, review dependencies, and remediate supported items with explicit administrator confirmation.
permalink: /
---

# Know what an inactive user still owns.

Offboard Safe is a free Salesforce administrator app by MushroomMafia. It scans inactive internal users, explains what needs attention, and offers guarded remediation where Salesforce provides a documented API.

<div class="callout"><strong>Safety boundary:</strong> scheduled work never remediates or deactivates users. Customer business records are never deleted. Every supported mutation is reviewed and explicitly confirmed by an authorized administrator.</div>

<div class="grid">
  <section class="card"><h2>Scan</h2><p>Run one-user, portfolio, or scheduled scans with independent execution, coverage, and risk results.</p></section>
  <section class="card"><h2>Review</h2><p>See evidence, remediation guidance, manual checks, and honest incomplete-coverage states.</p></section>
  <section class="card"><h2>Act safely</h2><p>Preview supported transfers or relationship changes, confirm them, and verify the result with a fresh scan.</p></section>
</div>

## What Offboard Safe covers

The app checks scheduled Apex, dashboards, pending approvals, delegated approvers, record ownership, direct group and queue membership, manager references, supported teams and territories, and in-flight asynchronous Apex. Availability varies with Salesforce features and the operator's native permissions.

A green result always says **No Issues Found in Scanned Areas**. A failed or permission-skipped scanner makes coverage incomplete and can never produce a green result.

## Product status

Offboard Safe 0.2 is a pre-release candidate for Enterprise, Performance, Unlimited, and Developer editions on Salesforce Summer ’26 / API 67.0. Dashboard and analytic-subscription write actions are deferred from 0.2; findings remain visible with a manual or connection-required fallback.

- [Installation and permissions]({{ '/installation/' | relative_url }})
- [Coverage and action matrix]({{ '/coverage/' | relative_url }})
- [Known limitations]({{ '/limitations/' | relative_url }})
- [Privacy policy]({{ '/privacy/' | relative_url }})
- [Support]({{ '/support/' | relative_url }})
- [Report a security vulnerability]({{ '/security/' | relative_url }})
