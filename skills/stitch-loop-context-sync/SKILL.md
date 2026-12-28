---
name: stitch-loop-context-sync
description: >-
  Use when setting up, reviewing, hardening, or troubleshooting a GitHub Actions
  workflow that syncs production GCP telemetry and static analysis into Google
  Stitch Loop via `@google/stitch` (including keyless Workload Identity
  Federation, public-repo secret masking, dry-run validation, and live run
  verification).
---

# Stitch Loop Context Sync Setup

Use this workflow when onboarding a repository onto an automated (scheduled or manual) GitHub Actions job that collects production GCP telemetry (Cloud Logging, Cloud Monitoring) and static-analysis snapshots and pushes them into Google Stitch Loop via `@google/stitch`.

Keep copy-pasteable `gcloud` setup commands, workflow YAML snippets, and troubleshooting tips in [gcp-wif-and-secrets.md](./references/gcp-wif-and-secrets.md).

---

## Step 1: Audit the Workflow & Collector Before Merging

1. **Inspect existing repo config and the PR diff:**
   - List configured secrets and variables (`gh secret list`, `gh variable list`) and read the workflow YAML, collector script, type declarations, tests, and docs before merging.
2. **Strip hardcoded identifiers (especially on public repos):**
   - Remove any hardcoded Stitch workspace UUIDs, GCP project IDs, or GCP project numbers from workflow YAML, scripts, type declarations, unit tests, and docs.
   - Require `STITCH_WORKSPACE_ID` for live runs—fail fast before calling `stitch` or GCP APIs when empty.
   - Keep `--dry-run` working without `STITCH_API_KEY`, `STITCH_WORKSPACE_ID`, or GCP credentials by falling back to a synthetic nil UUID (`00000000-0000-0000-0000-000000000000`). Use a fictional UUID (such as `11111111-1111-4111-8111-111111111111`) in unit tests.
3. **Prefer `secrets.*` over `vars.*` in workflow YAML:**
   - Resolve `STITCH_WORKSPACE_ID`, `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT`, and `GCP_PROJECT_ID` with `secrets.* || vars.*` (falling back to `secrets.FIREBASE_PROJECT_ID` when already configured for deploys) so sensitive identifiers stay masked in public Actions logs.
   - Guard `stitch config set workspace "$STITCH_WORKSPACE_ID"` and `--workspace "$STITCH_WORKSPACE_ID"` with `[ -n "$STITCH_WORKSPACE_ID" ]` so dry runs without a workspace ID still succeed.
4. **Do not fall back to an existing deploy service account:**
   - Even if the workflow falls back to a secret like `FIREBASE_SERVICE_ACCOUNT`, avoid relying on it: deploy SAs are over-privileged for read-only sync and typically lack `roles/logging.viewer` and `roles/monitoring.viewer`. Use a dedicated read-only service account instead.
5. **Re-run repository checks after hardening edits:**
   - Confirm zero leftover hardcoded IDs (`rg`), then run the repo's hygiene, lint, format, typecheck, and unit tests before pushing back to the PR branch.

---

## Step 2: Provision Least-Privilege GCP IAM & Keyless WIF

Follow the copy-pasteable commands in [gcp-wif-and-secrets.md](./references/gcp-wif-and-secrets.md) (runnable in-browser via Google Cloud Shell with no local `gcloud` install required):

1. **Enable required APIs first** (often omitted from generated docs):
   - `iam.googleapis.com`
   - `iamcredentials.googleapis.com` *(required by `google-github-actions/auth@v2` when minting `token_format: access_token`)*
   - `sts.googleapis.com` *(required for GitHub OIDC token exchange)*
   - `logging.googleapis.com` and `monitoring.googleapis.com` *(required for telemetry queries)*
2. **Create a dedicated read-only service account** (for example, `stitch-context-sync@<PROJECT_ID>.iam.gserviceaccount.com`) and grant **only**:
   - `roles/logging.viewer`
   - `roles/monitoring.viewer`
3. **Bind a GitHub OIDC Workload Identity Pool and Provider** scoped strictly to `<OWNER>/<REPO>` via both `--attribute-condition` and the `roles/iam.workloadIdentityUser` `principalSet`.

---

## Step 3: Create `STITCH_API_KEY` & Configure GitHub Actions Secrets

1. Create a Stitch API key at [stitch.google.com](https://stitch.google.com/) (**Profile Picture → Stitch settings → API key → Create key**). Never paste secrets into chat or commit them to git.
2. Under **Settings → Secrets and variables → Actions → Repository secrets**, store the following as **Secrets** (not Variables) on public repos so GitHub masks them as `***` in public logs:
   - `STITCH_API_KEY`
   - `STITCH_WORKSPACE_ID`
   - `GCP_SERVICE_ACCOUNT`
   - `GCP_WORKLOAD_IDENTITY_PROVIDER`
   - `GCP_PROJECT_ID` *(optional if `FIREBASE_PROJECT_ID` is already set and wired as a fallback)*
3. Verify secret names and spelling before merging or running:
   ```bash
   gh secret list -R <OWNER>/<REPO>
   ```

---

## Step 4: Merge Cleanly to the Default Branch

1. Confirm all CI checks are green (`gh pr checks <PR_NUMBER> -R <OWNER>/<REPO>`).
2. Merge the PR into `main`—GitHub Actions only registers new `workflow_dispatch` and `schedule` workflows after they land on the default branch.
3. **If an earlier PR commit contained a hardcoded workspace UUID or project identifier**, use **Squash and merge** (delete the head branch, and optionally scrub the PR description) so that identifier never enters `main`'s git history.

---

## Step 5: Two-Stage Verification Gate (Dry Run → Live Run → Log Audit)

1. **Stage A — Dry run (`dry_run: true`):**
   - Trigger the workflow via **Actions → Run workflow** with `dry_run: true` (or `gh workflow run <workflow.yml> -R <OWNER>/<REPO> --ref main -f dry_run=true`).
   - Inspect logs (`gh run view <RUN_ID> --log`) and confirm:
     - WIF authentication succeeded and the SA-key fallback step was skipped.
     - `STITCH_API_KEY`, `STITCH_WORKSPACE_ID`, `GCP_PROJECT_ID`, and `GCP_ACCESS_TOKEN` all render as `***`.
     - Live Cloud Logging and Cloud Monitoring queries returned real metrics (not `skipped` or `403`).
     - `@google/stitch` `--dry-run` schema validation succeeded for every context stream.
2. **Stage B — Live run (`dry_run: false`):**
   - Trigger the workflow again with `dry_run: false`.
   - Confirm in logs that each context stream reports `[created]` (first run) or `[updated]` (subsequent runs), with zero unmasked secrets.
3. **Stage C — Verify in Stitch Loop:**
   - Open [stitch.google.com/loop](https://stitch.google.com/loop) (or run `stitch find contexts -w <WORKSPACE_ID>`) and confirm the new context snapshots appear.
   - Note: Context sync provides grounded evidence for Stitch Loop's next analysis cycle; it does not necessarily open a PR immediately after the workflow finishes.

---

## Validation Checklist

- [ ] No hardcoded workspace UUIDs, GCP project IDs, or project numbers remain in workflow YAML, scripts, tests, or docs (and squash-merged if an earlier PR commit contained one).
- [ ] `gh secret list` confirms `STITCH_API_KEY`, `STITCH_WORKSPACE_ID`, `GCP_SERVICE_ACCOUNT`, `GCP_WORKLOAD_IDENTITY_PROVIDER`, and `GCP_PROJECT_ID` (or `FIREBASE_PROJECT_ID`) exist as Repository Secrets.
- [ ] `dry_run: true` log audit shows WIF auth succeeded, SA-key fallback skipped, all secrets masked as `***`, real telemetry collected, and schema validation passed.
- [ ] `dry_run: false` log audit shows `[created]` / `[updated]` for every context stream with zero unmasked secrets.
- [ ] Context snapshots are visible in Stitch Loop.

Related: [cloud-deploy-gates](../cloud-deploy-gates/SKILL.md) for boundary-by-boundary verification when adding cloud IAM, APIs, and secrets.
