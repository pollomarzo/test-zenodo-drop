# Quick test: zenodo-publish workflows

Wires up `pollomarzo/test-zenodo-drop` against the new reusable workflows on `impact-scholars/isp-actions-config@feat/zenodo-publish` (PR #3). Sandbox-only, no real DOIs involved.

The point of this test is to validate three things:

1. The build/publish job split works (artifact handoff between jobs, protected env gates the publish job).
2. The script's new "submitted, no draft" error path fires cleanly when an editor forgets to click "New version" on Zenodo. **This is the highest-value test** — it covers the only behavioral change in `cmd_publish` and the security model depends on it.
3. The single-`ZENODO_TOKEN` env-var refactor doesn't break the happy path.

The `notify-newversion.yml` sticky comment is bolted on at the end as an eyeball test — no Zenodo API involved.

---

## Prereqs to check

State observed at start of test:

- `pollomarzo/test-zenodo-drop`
  - `myst.yml` has `doi: 10.5072/zenodo.495461` (sandbox concept) and `github: https://github.com/pollomarzo/test-zenodo-drop`.
  - Tags present: `v0.1.2`, `v0.1.3` → the paper is already published at least once on sandbox.
  - Secret: `ZENODO_SANDBOX_TOKEN` (old name; needs renaming).
  - Environments: only `github-pages`.
  - Current workflows on `main`: `deploy.yml`, `prepare-zenodo.yml`, `publish-zenodo.yml`, `validate.yml` — the two zenodo workflows are inline (full job definitions), not callers.
- `impact-scholars/isp-actions-config@feat/zenodo-publish` (PR #3): reusable workflows + `scripts/zenodo-deposit.py` exist on this branch only. **They do not exist at tag `v0.1.0`** — this matters for the next step.

---

## Bootstrap: fix `CONFIG_VERSION` on the feature branch

The reusable workflows fetch `scripts/zenodo-deposit.py` by checking out `impact-scholars/isp-actions-config` at `env.CONFIG_VERSION`, currently hardcoded to `v0.1.0`. Scripts don't exist at `v0.1.0`. For testing, point `CONFIG_VERSION` at the branch itself:

```bash
cd /home/paolo/Documents/work/nexus/isp-actions-config
git checkout feat/zenodo-publish
# edit both files: CONFIG_VERSION: v0.1.0  →  CONFIG_VERSION: feat/zenodo-publish
sed -i 's|CONFIG_VERSION: v0.1.0|CONFIG_VERSION: feat/zenodo-publish|' \
  .github/workflows/prepare-zenodo.yml \
  .github/workflows/publish-zenodo.yml
git diff
git commit -am "test: pin CONFIG_VERSION to feat/zenodo-publish for end-to-end test"
git push
```

Revert this commit (or change back to `v0.2.0`) before merging the PR. See "Cleanup" below.

---

## Wire up `test-zenodo-drop`

### 1. Create the `zenodo-publish` environment

Tag policy `v*`, no reviewer required, no env-level secret (the secret comes from repo scope).

```bash
gh api -X PUT repos/pollomarzo/test-zenodo-drop/environments/zenodo-publish \
  --field 'deployment_branch_policy[protected_branches]=false' \
  --field 'deployment_branch_policy[custom_branch_policies]=true'

# Add a tag policy to the env (only refs matching v* can deploy to it):
gh api -X POST repos/pollomarzo/test-zenodo-drop/environments/zenodo-publish/deployment-branch-policies \
  --field 'name=v*' \
  --field 'type=tag'

# Verify:
gh api repos/pollomarzo/test-zenodo-drop/environments/zenodo-publish/deployment-branch-policies
```

If the GitHub UI is faster: Settings → Environments → New environment → `zenodo-publish` → Deployment branches and tags → "Selected branches and tags" → add `v*` as a tag rule.

### 2. Rename the secret

The reusable workflow expects `ZENODO_TOKEN_SANDBOX`; the repo currently has `ZENODO_SANDBOX_TOKEN`. We can't read the existing secret — re-set it from your Zenodo sandbox token (https://sandbox.zenodo.org/account/settings/applications/tokens/, scope `deposit:write` only).

```bash
# Set the new secret (paste token when prompted, no echo):
gh secret set ZENODO_TOKEN_SANDBOX --repo pollomarzo/test-zenodo-drop

# Delete the old one (optional but tidier):
gh secret delete ZENODO_SANDBOX_TOKEN --repo pollomarzo/test-zenodo-drop

# Verify:
gh secret list --repo pollomarzo/test-zenodo-drop
```

### 3. Replace inline workflows with thin callers

```bash
cd /home/paolo/Documents/work/nexus/test-zenodo-drop
git checkout -b test/use-reusable-zenodo
```

Replace `.github/workflows/prepare-zenodo.yml` with:

```yaml
name: Prepare Zenodo deposit
on:
  workflow_dispatch:
    inputs:
      version:
        required: true
        type: string
        description: Release version (e.g. 0.1.4, no leading v)
      sandbox:
        required: false
        type: boolean
        default: true
        description: Use sandbox.zenodo.org

jobs:
  prepare:
    uses: impact-scholars/isp-actions-config/.github/workflows/prepare-zenodo.yml@feat/zenodo-publish
    with:
      version: ${{ inputs.version }}
      sandbox: ${{ inputs.sandbox }}
    secrets:
      ZENODO_TOKEN_SANDBOX: ${{ secrets.ZENODO_TOKEN_SANDBOX }}
```

Replace `.github/workflows/publish-zenodo.yml` with:

```yaml
name: Publish Zenodo deposit
on:
  push:
    tags: ['v*']

jobs:
  publish:
    uses: impact-scholars/isp-actions-config/.github/workflows/publish-zenodo.yml@feat/zenodo-publish
    with:
      tag: ${{ github.ref_name }}
    secrets:
      ZENODO_TOKEN_SANDBOX: ${{ secrets.ZENODO_TOKEN_SANDBOX }}
```

Add `.github/workflows/notify-newversion.yml`:

```yaml
name: Notify Zenodo new-version reminder
on:
  pull_request:
    types: [opened, reopened, ready_for_review]
    branches: [main]

jobs:
  remind:
    uses: impact-scholars/isp-actions-config/.github/workflows/notify-newversion.yml@feat/zenodo-publish
```

Commit, push, and merge to `main`:

```bash
git add .github/workflows/
git commit -m "test: switch to reusable zenodo workflows from isp-actions-config"
git push -u origin test/use-reusable-zenodo
gh pr create --title "test: switch to reusable zenodo workflows" --body "" --base main
gh pr merge --merge --delete-branch
```

---

## Test A — submitted-no-draft error path (highest value)

`myst.yml` already has a concept DOI and `v0.1.3` is already published on sandbox. If nobody has clicked "New version" on Zenodo since the last publish, the latest version is `submitted: true` and no unsubmitted draft exists. Tagging a new version should fail cleanly.

**Confirm starting state**: open https://sandbox.zenodo.org/records/495461 (concept). Click into the latest version. If the page shows the version as Published and there's no draft listed, you're in the right state. If a draft is listed, delete it on sandbox UI first (or skip to Test B).

**Trigger**:

```bash
cd /home/paolo/Documents/work/nexus/test-zenodo-drop
git pull
git tag v0.1.4
git push origin v0.1.4
```

**Expected**:

- Workflow run for tag `v0.1.4` starts.
- `build` job succeeds (no Zenodo API contact).
- `publish` job runs; the "Publish to Zenodo" step exits non-zero with:
  ```
  latest Zenodo deposition is already published and no unsubmitted draft exists for this concept.
    An editor must open the record on Zenodo and click 'New version' to spawn an empty draft, then re-run this workflow.
    Record: https://sandbox.zenodo.org/records/<recid>
  ```
- The protected env shows the deployment as failed.
- No partial upload anywhere on Zenodo (the upload step never ran).

**Failure modes to watch for**:

- Workflow runs but uses the old `actions/newversion` code path — means the caller is pulling a stale ref. Check the `uses:` ref on the publish workflow.
- "ZENODO_TOKEN not set" error in the publish step — means the secret rename didn't take, or the caller isn't passing it through.
- Build job fails fetching `environment.yml` at `v0.1.0` — unrelated to this PR; check `BASE_ENV_VERSION` in `build-paper.yml`.

If the test passes, delete the failed-tag's run state so the next test starts clean:

```bash
git push --delete origin v0.1.4
git tag -d v0.1.4
```

---

## Test B — happy path with editor-spawned draft

**Prep on Zenodo UI**:

1. Open https://sandbox.zenodo.org/records/<latest version recid>.
2. Click **New version**. Zenodo spawns an empty unsubmitted draft.
3. **Do not edit anything in the Zenodo form.** Close the tab.

**Trigger**:

```bash
git tag v0.1.4
git push origin v0.1.4
```

**Expected**:

- `build` succeeds, `publish` succeeds.
- The "Publish to Zenodo" step logs `[publish] reusing existing draft <id>`.
- The script uploads `paper.pdf`, `source.zip`, `publication-provenance.json`, plus any supplementary files (`*.csv`, `*.png`, `*.txt`, `*.zip`, `*.bib`, `myst.yml`) from the repo root.
- The commit-comment step posts a comment on the tagged commit linking to the draft.
- On the Zenodo UI, the draft now contains the uploaded files. Metadata is populated (title, authors, keywords, etc).
- An `zenodo-bundle-v0.1.4` artifact is attached to the workflow run.

**Don't click Publish** on the Zenodo UI for this test — leave the draft. Cleanup can delete it.

---

## Test C — notify-newversion sticky comment (eyeball)

```bash
cd /home/paolo/Documents/work/nexus/test-zenodo-drop
git checkout -b test/trigger-newversion-notify
echo "" >> README.md
git commit -am "test: trivial change to trigger notify"
git push -u origin test/trigger-newversion-notify
gh pr create --base main --title "test: trigger notify workflow" --body ""
```

**Expected**:

- A workflow run fires on PR open.
- A sticky comment with header `zenodo-newversion-reminder` appears on the PR containing:
  - The concept DOI (`10.5072/zenodo.495461`).
  - A link to https://sandbox.zenodo.org/records/495461.
  - The "Before tagging the next release, an editor must open the record…" body.
- Pushing another commit to the same PR does **not** create a duplicate comment; it updates the existing one in place.

Close the PR without merging.

---

## Cleanup

After all three tests pass:

1. **Revert the `CONFIG_VERSION` change** on `impact-scholars/isp-actions-config@feat/zenodo-publish`:

   ```bash
   cd /home/paolo/Documents/work/nexus/isp-actions-config
   git checkout feat/zenodo-publish
   sed -i 's|CONFIG_VERSION: feat/zenodo-publish|CONFIG_VERSION: v0.2.0|' \
     .github/workflows/prepare-zenodo.yml \
     .github/workflows/publish-zenodo.yml
   git commit -am "chore: pin CONFIG_VERSION to v0.2.0 ahead of release"
   git push
   ```

2. **Merge PR #3**, then **cut `v0.2.0`**:

   ```bash
   gh pr merge 3 --squash
   git checkout main && git pull
   git tag v0.2.0
   git push origin v0.2.0
   ```

3. **Repoint `test-zenodo-drop` callers** from `@feat/zenodo-publish` to `@v0.2.0`. Smoke-test by re-running Test C (cheap PR-comment check) on a throwaway PR. If it still works, the tagged release is good.

4. **Delete the sandbox drafts** left behind by Test B (and any stale ones from earlier development): https://sandbox.zenodo.org/me/uploads → trash icon next to each unsubmitted draft.

5. **Optional**: bump `BASE_ENV_VERSION` and the `build-paper.yml@v0.1.0` reference in `publish-zenodo.yml` to `v0.2.0` too, in a follow-up PR, so the build pipeline pins to the same release as the rest of the workflows.

---

## What this test does **not** cover

- The submission-script edit in `oaktree-sapling/scripts/create-submission-target.sh`. Run the full template → submission → publish loop separately if you want signal on that.
- CODEOWNERS routing on paper repos (test-zenodo-drop has no CODEOWNERS file).
- Org-level rulesets / `@impact-scholars/editors` team membership / tag protection.
- Org-secret allowlisting (this uses a per-repo secret on a `pollomarzo` repo).
- Production-zenodo path (sandbox only — same code path, but the prod token would prove org secret wiring once the impact-scholars admin mints it).
