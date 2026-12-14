---
description: >-
  One-time steps to get a new module into the MikoPBX marketplace: prepare the
  repository, pass admission in module-applications, get the publisher token,
  and upload the first release.
---

# First publication of a module

These steps are done once per module. After them, every new version is published by a push to `master` — see [Releasing new versions](releasing-updates.md).

## 1. Prepare the repository

* The repository is **public on GitHub** and lives under your account (or your organisation). The module files are at the **repository root**: `module.json`, `Setup/PbxExtensionSetup.php`, `Lib/`, `App/`, and so on.
* The repository name **equals `moduleUniqueID`** in `module.json` (for example `github.com/you/ModuleMyModule` ↔ `"moduleUniqueID": "ModuleMyModule"`). The marketplace identifies the module by this ID.
* `module.json` contains at least:

```json
{
  "moduleUniqueID": "ModuleMyModule",
  "developer": "My Company",
  "support_email": "support@example.com",
  "version": "1.0",
  "min_pbx_version": "2025.1.1",
  "release_settings": {
    "publish_release": true,
    "changelog_enabled": true,
    "create_github_release": true
  }
}
```

* A `LICENSE` file is in the repository (the license must be stated in SPDX form in the application below).
* The module installs, enables, disables and uninstalls cleanly on a current MikoPBX — the admission checks do exactly that.

## 2. Pass admission in module-applications

Admission is a pull request to [`mikopbx/module-applications`](https://github.com/mikopbx/module-applications). The detailed rules are in that repository's `README` and `CONTRIBUTING`; in short:

1. Open a PR that adds **one file**, `applications/<moduleUniqueID>/application.yaml` (template: `templates/application.yaml`). It names your module, its public repository, the **full 40-character commit SHA** to check, the license (SPDX), a support e-mail, maintainers and compatibility (`min_pbx_version`, `max_pbx_version`, architectures).
2. Automated checks run on the PR: acceptance of the terms (a checkbox), the publisher agreement (a comment), validation of the application and the module against the rules, and an **install test** in a clean MikoPBX container for each declared architecture (x86_64, arm64) without network access: install, PHP syntax, enable, workers, disable, uninstall, no fatal errors in the logs. Then an AI review reports problems with references to the rules.
3. Fix what the checks report; every new commit re-runs them.
4. A MIKO reviewer **approves that exact commit** and merges the PR. After merge MIKO registers the module to your publisher account.

{% hint style="warning" %}
The module-applications process is a pilot: the terms and the publisher agreement are drafts, and the registration after merge is currently done manually by MIKO. Follow the repository's `README` for the current state.
{% endhint %}

## 3. Get the publisher token

MIKO issues the **publisher token** (`MIKOLAB_PUBLISHER_TOKEN`) for your publisher account. One token covers all your modules. It is a long opaque string; keep it only in GitHub secrets — never in code, issues or chats.

Add it to the module repository: **Settings → Secrets and variables → Actions → New repository secret**, name `MIKOLAB_PUBLISHER_TOKEN`, value — the token itself (without the word `Bearer`).

## 4. Add the release workflow

Create `.github/workflows/publish.yml` with the content from [Release workflow reference](publish-workflow.md#the-workflow-file). Commit it to `develop` first and check that the build on the **Actions** tab is green.

## 5. Upload the first release

1. Merge `develop` into `master` and push. The workflow builds the module and uploads it to the MikoPBX Publisher API **as a draft**. In the log of the step *Publish module (MikoPBX Publisher API)* you should see `Upload: HTTP 200` and `"result":"ok"` with a `release_id`.
2. Open the **publisher cabinet** and **publish** the draft.
3. The module appears in **Modules → Marketplace** on PBXes whose version fits `min_pbx_version` / `max_pbx_version`.

Next: [Releasing new versions](releasing-updates.md).
