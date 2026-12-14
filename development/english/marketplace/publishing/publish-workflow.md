---
description: >-
  Reference for the shared release workflow extension-publish-public.yml: the
  caller file, required module.json fields, parameters, and troubleshooting.
---

# Release workflow reference

The release logic lives in the shared workflow [`mikopbx/.github-workflows/.github/workflows/extension-publish-public.yml`](https://github.com/mikopbx/.github-workflows/blob/master/.github/workflows/extension-publish-public.yml). Your repository only references it and passes the publisher token — like any GitHub reusable workflow.

## The workflow file

`.github/workflows/publish.yml` in your module repository:

```yaml
name: Publish

on:
  push:
    branches: [master, develop]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  publish:
    uses: mikopbx/.github-workflows/.github/workflows/extension-publish-public.yml@master
    secrets:
      MIKOLAB_PUBLISHER_TOKEN: ${{ secrets.MIKOLAB_PUBLISHER_TOKEN }}
```

`contents: write` lets the workflow create GitHub releases and tags in your repository.

## Required `module.json` fields

| Field | Requirement |
|-------|-------------|
| `moduleUniqueID` | equals the repository name; used as the module ID in the marketplace |
| `developer`, `support_email` | non-empty |
| `min_pbx_version` | the minimum MikoPBX version; the Core refuses to install on older PBXes |
| `version` | `X.Y`; the starting point for automatic versions |
| `release_settings.publish_release` | `true` — otherwise `master` builds but does not upload |
| `release_settings.changelog_enabled` | `true` — a changelog from the commits is attached to the release |
| `release_settings.create_github_release` | `true` — builds are attached to GitHub releases (prereleases on `develop`) |

The ZIP must contain `Setup/PbxExtensionSetup.php` and `module.json` at its root — this holds when the module files are at the repository root. Files excluded from the package: `.git*`, `.github/`, `Tests/`, `tests/`, `*.md`, `phpunit.xml*`.

## What the workflow does

1. Validates `module.json` and that `moduleUniqueID` equals the repository name.
2. Computes the version (see [Versions](releasing-updates.md#versions)).
3. Installs PHP (version from `composer.json` `require.php`) and Composer dependencies (`--no-dev`; `mikopbx/core` is excluded — the PBX provides it).
4. Runs `custom_build_steps`, if given; syncs translations from the MikoPBX Core.
5. Builds `<moduleUniqueID>.<version>.zip` and the changelog.
6. Creates a GitHub release if `create_github_release` is on.
7. On `master`: checks the ZIP and uploads it to the MikoPBX Publisher API with your token (draft, or stable with `release_now: "true"`).

## Optional parameters

Pass them in a `with:` block next to `uses:`.

| Parameter | Default | Purpose |
|-----------|---------|---------|
| `release_now` | `"false"` | `"true"` — upload to the stable channel without a draft |
| `initial_version` | `version` from `module.json` | starting version while the repository has no releases |
| `custom_build_steps` | — | shell commands run before packaging (for example, a JS build) |
| `publisher_api` | MikoPBX Publisher API | do not change unless MIKO tells you to |

## Troubleshooting

| Message in the log | Cause and fix |
|--------------------|---------------|
| `secret MIKOLAB_PUBLISHER_TOKEN is not passed by the caller` | the repository has no such secret, or `publish.yml` lacks the `secrets:` block |
| `moduleUniqueID (...) must equal the repository name` | rename the repository or fix `moduleUniqueID` |
| `Required field '...' is missing` / `min_pbx_version not specified` | fill in the field in `module.json` |
| `Setup/PbxExtensionSetup.php is not at the ZIP root` | the module files are not at the repository root |
| `Upload: HTTP 401` / `403` | the token is wrong, revoked, or the module is not registered to your publisher account — contact MIKO |
| `version ... already exists with a different file` | that version is already uploaded with another file; push again to get the next version |
| `409 version_exists` then *already uploaded with the same sha256* | a re-run of the same build — not an error |

## Security

* The token reaches only the upload step and is not printed to the log (it is passed through a temporary file, not the command line).
* The workflow has no MIKO credentials and no access to MIKO storage: the file goes only to the Publisher API.
* Pull requests from forks do not receive repository secrets; publishing runs only on a push to `master`.

A working example: [ModuleMessengerHub](https://github.com/excla1mmm/ModuleMessengerHub/blob/master/.github/workflows/publish.yml).
