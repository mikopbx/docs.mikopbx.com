---
description: >-
  How a module gets from your GitHub repository to the MikoPBX marketplace: the
  one-time admission, the publisher token, and releases on every push to master.
---

# Publishing a module

This section describes how a module author publishes a module to the **MikoPBX marketplace** and ships new versions of it. Your module repository stays on GitHub under your own account; the publishing code is maintained by MIKO; the only credential you hold is your **publisher token**.

## The whole path at a glance

```
1. First publication (once per module)
   your public GitHub repo ──► PR to mikopbx/module-applications ──► automated checks ──► MIKO approves
        ──► module registered to your publisher account ──► MIKO issues the publisher token

2. Every release
   push to master ──► shared workflow builds the ZIP ──► upload to the MikoPBX Publisher API as a draft
        ──► you publish the draft in the publisher cabinet ──► version appears in the marketplace
        ──► PBXes see "update available" ──► administrator clicks Update
```

## What you need

| What | Where it comes from |
|------|---------------------|
| A **public** GitHub repository with the module at its root | you |
| A valid `module.json` (see [module.json reference](../../module-developement/module-json.md)) | you |
| Admission of the module in [`mikopbx/module-applications`](https://github.com/mikopbx/module-applications) | a one-time pull request, approved by MIKO |
| The **publisher token** `MIKOLAB_PUBLISHER_TOKEN` | issued by MIKO; one token per publisher, valid for all your modules |
| A 15-line workflow file in your repository | copied from [Release workflow reference](publish-workflow.md) |

## Pages in this section

* [First publication of a module](first-publication.md) — admission, the token, the first release.
* [Releasing new versions](releasing-updates.md) — the day-to-day release flow, versions, how PBXes get updates.
* [Release workflow reference](publish-workflow.md) — the workflow file, `module.json` fields, parameters, troubleshooting.

{% hint style="info" %}
For paid modules the same publishing path applies; licensing keys and how the marketplace filters versions are described in [Licensing](../licensing.md).
{% endhint %}
