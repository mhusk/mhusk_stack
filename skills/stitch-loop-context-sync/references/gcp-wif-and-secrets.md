# GCP WIF, GitHub Secrets & Workflow Hardening Reference

Use this reference alongside [SKILL.md](../SKILL.md) when configuring a repository to push GCP telemetry into Google Stitch Loop via `@google/stitch`.

---

## GitHub Actions Secrets Matrix

Configure these under **Settings → Secrets and variables → Actions → Repository secrets**. On public repositories (where workflow logs are public), store all of them as **Secrets** rather than Variables so GitHub masks them as `***` in logs.

| Name | Recommended Kind | Required | Notes |
| :--- | :--- | :--- | :--- |
| `STITCH_API_KEY` | Secret | Yes (live runs) | Created at `stitch.google.com` → Profile Picture → Stitch settings → API key. |
| `STITCH_WORKSPACE_ID` | Secret | Yes (live runs) | Target Stitch Loop workspace UUID. Not required for `dry_run=true`. |
| `GCP_SERVICE_ACCOUNT` | Secret | Recommended (WIF) | Dedicated read-only SA email (`stitch-context-sync@<PROJECT_ID>.iam.gserviceaccount.com`). |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | Secret | Recommended (WIF) | Full provider resource name (`projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github-actions/providers/github-oidc`). |
| `GCP_PROJECT_ID` | Secret | Optional if `FIREBASE_PROJECT_ID` exists | Target GCP project ID. Reuse `secrets.FIREBASE_PROJECT_ID` as fallback when present. |
| `GCP_SERVICE_ACCOUNT_KEY` | Secret | Optional fallback | JSON key for the read-only SA only when WIF cannot be used. Do not rely on a deploy SA fallback. |

---

## Copy-Pasteable Keyless WIF Setup (`gcloud` / Cloud Shell)

Open Google Cloud Shell (`https://console.cloud.google.com/?cloudshell=true`) or a local terminal with `gcloud` authenticated as a project owner/IAM admin, replace the two placeholders, and run:

```bash
export GCP_PROJECT_ID="<YOUR_GCP_PROJECT_ID>"
export GITHUB_REPO="<OWNER>/<REPO>"
export SA_NAME="stitch-context-sync"
export SA_EMAIL="${SA_NAME}@${GCP_PROJECT_ID}.iam.gserviceaccount.com"

# 1. Enable APIs required for WIF token exchange and telemetry queries
gcloud services enable \
  iam.googleapis.com \
  iamcredentials.googleapis.com \
  sts.googleapis.com \
  logging.googleapis.com \
  monitoring.googleapis.com \
  --project="$GCP_PROJECT_ID"

export GCP_PROJECT_NUMBER="$(gcloud projects describe "$GCP_PROJECT_ID" --format='value(projectNumber)')"

# 2. Create a dedicated read-only service account
gcloud iam service-accounts create "$SA_NAME" \
  --project="$GCP_PROJECT_ID" \
  --display-name="Stitch Context Sync (Read-Only)"

# 3. Grant minimal read-only roles
gcloud projects add-iam-policy-binding "$GCP_PROJECT_ID" \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/logging.viewer"

gcloud projects add-iam-policy-binding "$GCP_PROJECT_ID" \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/monitoring.viewer"

# 4. Create Workload Identity Pool & GitHub OIDC Provider (skip either if it already exists)
gcloud iam workload-identity-pools create "github-actions" \
  --project="$GCP_PROJECT_ID" \
  --location="global" \
  --display-name="GitHub Actions"

gcloud iam workload-identity-pools providers create-oidc "github-oidc" \
  --project="$GCP_PROJECT_ID" \
  --location="global" \
  --workload-identity-pool="github-actions" \
  --display-name="GitHub OIDC" \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository=='${GITHUB_REPO}'"

# 5. Allow this repository's GitHub Actions workflows to impersonate the service account
gcloud iam service-accounts add-iam-policy-binding "$SA_EMAIL" \
  --project="$GCP_PROJECT_ID" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/${GCP_PROJECT_NUMBER}/locations/global/workloadIdentityPools/github-actions/attribute.repository/${GITHUB_REPO}"

# 6. Print values to save as GitHub Actions Repository Secrets
echo "GCP_SERVICE_ACCOUNT=${SA_EMAIL}"
echo "GCP_WORKLOAD_IDENTITY_PROVIDER=projects/${GCP_PROJECT_NUMBER}/locations/global/workloadIdentityPools/github-actions/providers/github-oidc"
```

---

## Service Account JSON Key Fallback

Only use this if keyless WIF cannot be enabled:

```bash
gcloud iam service-accounts keys create /tmp/stitch-sync-key.json \
  --iam-account="stitch-context-sync@<YOUR_GCP_PROJECT_ID>.iam.gserviceaccount.com"
```

Copy the contents of `/tmp/stitch-sync-key.json` into the `GCP_SERVICE_ACCOUNT_KEY` GitHub Actions Secret, then delete the temporary file immediately:

```bash
rm -f /tmp/stitch-sync-key.json
```

---

## Workflow Hardening Patterns

Prefer `secrets.* || vars.*` everywhere so values stored as Secrets stay masked while still supporting optional Variables on private repos, fail fast in live mode when `STITCH_WORKSPACE_ID` is absent, and guard CLI arguments when empty during dry runs:

```yaml
- name: Check GCP and Stitch credentials
  id: config
  env:
    DRY_RUN: ${{ inputs.dry_run || false }}
    STITCH_API_KEY: ${{ secrets.STITCH_API_KEY }}
    STITCH_WORKSPACE_ID: ${{ secrets.STITCH_WORKSPACE_ID || vars.STITCH_WORKSPACE_ID }}
    GCP_WORKLOAD_IDENTITY_PROVIDER: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER || vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
    GCP_SERVICE_ACCOUNT: ${{ secrets.GCP_SERVICE_ACCOUNT || vars.GCP_SERVICE_ACCOUNT }}
    GCP_PROJECT_ID: ${{ secrets.GCP_PROJECT_ID || vars.GCP_PROJECT_ID || secrets.FIREBASE_PROJECT_ID }}
  run: |
    set -euo pipefail
    if [ "$DRY_RUN" != "true" ] && [ -z "$STITCH_API_KEY" ]; then
      echo "::error::STITCH_API_KEY secret is required for live Stitch context sync."
      exit 1
    fi
    if [ "$DRY_RUN" != "true" ] && [ -z "$STITCH_WORKSPACE_ID" ]; then
      echo "::error::STITCH_WORKSPACE_ID secret is required for live Stitch context sync."
      exit 1
    fi

- name: Configure Stitch CLI
  env:
    STITCH_WORKSPACE_ID: ${{ secrets.STITCH_WORKSPACE_ID || vars.STITCH_WORKSPACE_ID }}
  run: |
    set -euo pipefail
    npm install -g @google/stitch
    stitch enable loop
    if [ -n "$STITCH_WORKSPACE_ID" ]; then
      stitch config set workspace "$STITCH_WORKSPACE_ID"
    fi

- name: Collect telemetry and sync contexts
  env:
    STITCH_WORKSPACE_ID: ${{ secrets.STITCH_WORKSPACE_ID || vars.STITCH_WORKSPACE_ID }}
    LOOKBACK_DAYS: ${{ inputs.lookback_days || '7' }}
  run: |
    set -euo pipefail
    args=(scripts/stitch-context-sync.mjs --days "$LOOKBACK_DAYS")
    if [ -n "$STITCH_WORKSPACE_ID" ]; then
      args+=(--workspace "$STITCH_WORKSPACE_ID")
    fi
    if [ "${{ inputs.dry_run || false }}" = "true" ]; then
      args+=(--dry-run)
    fi
    node "${args[@]}"
```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| WIF auth fails with `SERVICE_DISABLED` or token-exchange error | `iamcredentials.googleapis.com` or `sts.googleapis.com` not enabled | Run the `gcloud services enable` command above and retry after 1–2 minutes. |
| Cloud Logging or Monitoring returns `403 PERMISSION_DENIED` | Workflow fell back to a deploy SA lacking viewer roles, or IAM propagation delay | Verify the run used WIF with `stitch-context-sync`, confirm `roles/logging.viewer` and `roles/monitoring.viewer` bindings, wait 2–3 minutes if newly granted, and re-run. |
| Workflow missing from **Actions** tab | Workflow file is only on an open PR branch | Merge the PR to the default branch (`main`) so GitHub registers `workflow_dispatch` and `schedule`. |
| Project ID, project number, or workspace UUID visible in public logs | Values saved as GitHub **Variables** instead of **Secrets** | Move them to **Repository secrets** and ensure the workflow resolves `secrets.* || vars.*`. |
| Hardcoded workspace UUID remains in git history after fixing PR | Regular merge commit kept earlier PR commit | Use **Squash and merge** (delete the head branch) and scrub the UUID from the PR description. |
| Live run fails with missing `STITCH_WORKSPACE_ID` | Secret not created or misspelled | Run `gh secret list -R <OWNER>/<REPO>` and add/fix `STITCH_WORKSPACE_ID` before re-running. |
