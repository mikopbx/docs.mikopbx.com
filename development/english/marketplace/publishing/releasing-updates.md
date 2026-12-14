---
description: >-
  The day-to-day release flow of an admitted module: develop and master,
  automatic versions, drafts, and how PBXes receive the update.
---

# Releasing new versions

Once a module is admitted and the workflow is in place (see [First publication](first-publication.md)), a new version needs **no new pull request** to module-applications and no manual upload: it is a push to `master`.

## Branches

| Branch | What the workflow does |
|--------|------------------------|
| `develop` | builds the module; with `create_github_release: true` attaches the build to a GitHub **prerelease** ("Development Build"). Nothing goes to the marketplace. |
| `master` | builds the module and uploads it to the MikoPBX Publisher API as a **draft**. |

## Release steps

1. Work in `develop`; keep the build green.
2. Merge `develop` into `master` and push.
3. Check the log of *Publish module (MikoPBX Publisher API)*: `Upload: HTTP 200`, `"result":"ok"`.
4. **Publish the draft** in the publisher cabinet.

To skip the draft and publish straight to the stable channel, set `release_now: "true"` in the workflow (see [parameters](publish-workflow.md#optional-parameters)). Keep the draft for modules with real users: it gives you a last look before clients see the version.

## Versions

You do not bump the version by hand. The workflow takes the latest GitHub release of the repository (`vX.Y`) and adds 0.1; if there are no releases yet, it starts from `version` in `module.json` (`1.1` → first release `1.2`). The computed number is written into `module.json` inside the ZIP.

An uploaded version **cannot be replaced**. If you need to fix a published build, push again — the next run gets the next number. Re-running the same workflow run is safe: the Publisher API recognises the same file (`409 version_exists` with the same checksum) and the step succeeds.

## How PBXes get the update

* The PBX checks the marketplace for updates of **installed** modules about **once an hour** and shows a notification ("module update available") in the admin interface.
* **Updates are not installed automatically.** The administrator opens **Modules → Marketplace** and clicks **Update**; the module settings and data are kept.
* The marketplace offers a version only to PBXes inside its `min_pbx_version` / `max_pbx_version` window ([Licensing](../licensing.md) explains the filtering).

## When module-applications must be updated

Releases do not touch module-applications. Update your `applications/<moduleUniqueID>/application.yaml` with a pull request only when the application data changes — repository, contact, maintainers, compatibility — or when MIKO asks for a newly checked commit. Such a PR changes `commit` (and the changed fields); the checks re-run, and the install test additionally installs the previously approved commit and upgrades it in place to the new one. MIKO approves the new commit as for a new module.
