# Module 5 - CI/CD Pipelines and Deployment Support

**Platform:** Ubuntu Server 24.04 on EC2 for editing and Git, with GitHub-hosted `ubuntu-24.04` runners for CI/CD.  
**Outcome:** Validate a pull request, package the checked configuration, deploy it to simulated staging, and diagnose a failed smoke test followed by rollback.

## Prepare the repository

Use the public GitHub repository and local clone from Module 4. This guide expects `config/inventory.env` and `scripts/check-config.sh` on `main`. In Module 4's clone, run:

```bash
cd "$HOME/sre-module4/ops"
git switch main
git pull --ff-only
git status --short --branch
bash scripts/check-config.sh
```

**Command notes**

- `git switch main` selects the base branch. `git pull --ff-only` updates it only when Git can move the branch forward without creating a merge. `status --short --branch` displays a compact worktree and upstream summary. `bash SCRIPT` runs the validator. These checks help avoid carrying unrelated edits into a pipeline change.

**Fresh start if Module 4 was skipped.** Create an empty public GitHub repository with no README, license or `.gitignore`. Run the block on the EC2 host as your normal user. Replace the quoted owner, repository and author placeholders. For an HTTPS push, enter your GitHub username and an authorized token at the prompt. Use a short-lived fine-grained token scoped to this repo, with **Contents** and **Workflows** read/write permissions when you add the workflow file.

```bash
sudo apt-get update
sudo apt-get install -y git
mkdir -p "$HOME/sre-module5/ops"
cd "$HOME/sre-module5/ops"
git init -b main
git config --local user.name "YOUR_GIT_DISPLAY_NAME"
git config --local user.email "YOUR_GITHUB_NOREPLY_EMAIL"
git config --local credential.helper ""
mkdir -p config scripts
printf 'REQUEST_TIMEOUT_SECONDS=8\n' > config/inventory.env
cat > scripts/check-config.sh <<'BASH'
#!/bin/bash
set -u
file=${1:-config/inventory.env}
value=$(cat -- "$file") || exit 2
if [[ ! $value =~ ^REQUEST_TIMEOUT_SECONDS=([1-9]|[12][0-9]|30)$ ]]; then
    printf 'Invalid config: expected REQUEST_TIMEOUT_SECONDS between 1 and 30\n' >&2
    exit 1
fi
printf 'Config OK: %s\n' "$value"
BASH
bash scripts/check-config.sh
git add -- config/inventory.env scripts/check-config.sh
git commit -m "Seed inventory config for CI lab"
git remote add origin "https://github.com/YOUR_GITHUB_OWNER/YOUR_REPO.git"
git push -u origin main
```

**Command notes**

- `apt-get update` refreshes indexes and `install -y` installs Git. `mkdir -p` creates missing parent directories; `git init -b main` sets the initial branch. `git config --local` scopes author settings and the empty credential helper to this clone.
- `printf ... > FILE` writes the fixture. The quoted `<<'BASH'` writes literal script contents. `set -u` catches unset variables, `${1:-...}` supplies a fallback path, and `=~` tests the expected key and an integer from 1 to 30. `>&2` sends the error to stderr. Exit code `2` means the file could not be read and `1` means invalid data.
- `git add --` stages named paths, `commit -m` records the staged files with a message, `remote add` sets the GitHub URL, and `push -u` publishes `main` and sets its upstream. Use this sequence to create a reproducible starting commit.

Use whichever clone passed its local check for the rest of this guide. Keep the repo public and use only synthetic configuration. Public workflow logs and artifacts can expose anything you put into them. The terminal token is only for pushing files, while the runner uses its own scoped `GITHUB_TOKEN`. If the Module 4 token only has Contents permissions, authorize Workflows read/write as well or add the file using the signed-in GitHub browser editor. Do not embed the token in the URL.

[GitHub token permissions](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) · [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)

## 1. CI/CD concepts and benefits

CI validates small changes quickly and records their results. A pipeline gives every proposed change the same source inputs, checks and output. In production, repeatable evidence helps a reviewer decide whether an inventory default can be released. Find the Module 4 file and predict which values pass before writing the pipeline.

```bash
cat config/inventory.env
bash scripts/check-config.sh
printf 'validator exit=%s\n' "$?"
```

**Command notes**

- `cat` reads the current configuration and `bash` invokes the validator. `printf` prints `$?`, the previous command's exit status, immediately. Expect `0` for healthy data. This is the same pass/fail contract the CI runner uses.

## 2. Continuous Integration, Delivery and Deployment

| Concept | In this guide | Production example |
| --- | --- | --- |
| Continuous Integration | A pull request runs syntax and configuration checks. | Catch an invalid setting while the change is still under review. |
| Continuous Delivery | A passing run creates a named, verified release bundle. | Keep a deployable artifact ready for a controlled promotion. |
| Continuous Deployment | A successful push to `main` promotes into simulated staging automatically unless an environment gate pauses it. | Promote every verified revision into a test environment. |

Open your repo's **Actions** tab and make sure Actions is enabled. The first CI run appears when the workflow is pushed. In production, the choice of gate is made per environment and change risk.

## 3. Source, build, test, package, deploy and verify

| Stage | Evidence to find |
| --- | --- |
| Source | Checkout records the source commit. |
| Build | Bash syntax validation checks the interpreted script before tests. |
| Test | The config validator returns an exit code. |
| Package | The run produces a commit-specific archive and checksum. |
| Deploy | A separate job downloads that artifact, verifies it and switches a simulated staging release. |
| Verify | The smoke check validates the configuration from the active deployment path. |

The shell-based fixture has no compilation stage. Build here means a syntax and input-shape validation before testing and packaging. Successful staging exists only on the hosted runner for that job. No EC2 SSH credential or cloud deployment is needed.

## 4. Pipeline as code

Write the following from the repository root. Prefer a pull request with base `main` and compare `feature/module5-pipeline` when adding the workflow. If the repo blocks the first workflow run, review the **Actions** run and any approval notice in GitHub. After merging, **Run workflow** is available from the workflow page on the default branch.

```bash
git switch -c feature/module5-pipeline
mkdir -p .github/workflows
cat > .github/workflows/inventory-ci.yml <<'YAML'
name: Inventory CI and staging rehearsal

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      simulate_smoke_failure:
        description: Inject a bad setting in the staging candidate
        type: boolean
        default: false

permissions:
  contents: read

jobs:
  ci:
    runs-on: ubuntu-24.04
    steps:
      - name: Checkout source
        uses: actions/checkout@v7
        with:
          persist-credentials: false
      - name: Build check
        run: bash -n scripts/check-config.sh
      - name: Test inventory configuration
        run: bash scripts/check-config.sh config/inventory.env
      - name: Package tested files
        run: |
          mkdir -p dist
          printf '%s\n' "$GITHUB_SHA" > dist/revision.txt
          tar -czf dist/inventory.tgz config/inventory.env scripts/check-config.sh
          (cd dist && sha256sum inventory.tgz revision.txt > SHA256SUMS)
      - name: Upload release bundle
        uses: actions/upload-artifact@v7
        with:
          name: inventory-${{ github.sha }}
          path: dist/
          if-no-files-found: error
          retention-days: 7

  staging:
    needs: ci
    if: github.ref == 'refs/heads/main' && (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
    runs-on: ubuntu-24.04
    environment: lab-staging
    concurrency:
      group: inventory-lab-staging
      cancel-in-progress: false
    env:
      LAB_SITE: ${{ vars.LAB_SITE || 'training' }}
      SIMULATE_FAILURE: ${{ inputs.simulate_smoke_failure || false }}
    steps:
      - name: Download the tested bundle
        uses: actions/download-artifact@v8
        with:
          name: inventory-${{ github.sha }}
          path: bundle
      - name: Verify the bundle and promote candidate
        shell: bash
        run: |
          (cd bundle && sha256sum --check SHA256SUMS)
          test "$(cat bundle/revision.txt)" = "$GITHUB_SHA"

          root=$(mktemp -d)
          mkdir -p "$root/candidate" "$root/previous/config"
          tar -xzf bundle/inventory.tgz -C "$root/candidate"
          printf 'REQUEST_TIMEOUT_SECONDS=5\n' > "$root/previous/config/inventory.env"

          validator="$root/candidate/scripts/check-config.sh"
          bash "$validator" "$root/previous/config/inventory.env"
          ln -s "$root/previous" "$root/current"

          if [[ "$SIMULATE_FAILURE" == true ]]; then
            printf 'REQUEST_TIMEOUT_SECONDS=0\n' > "$root/candidate/config/inventory.env"
          fi

          switch_release() {
            ln -s "$1" "$root/next"
            mv -Tf -- "$root/next" "$root/current"
          }

          switch_release "$root/candidate"
          printf 'Site=%s revision=%s\n' "$LAB_SITE" "$GITHUB_SHA"
          if bash "$validator" "$root/current/config/inventory.env"; then
            printf 'SMOKE PASS: candidate remains active\n'
          else
            printf 'SMOKE FAIL: restoring previous validated configuration\n' >&2
            switch_release "$root/previous"
            bash "$validator" "$root/current/config/inventory.env"
            printf 'ROLLBACK VERIFIED\n'
            exit 1
          fi
YAML

git add -- .github/workflows/inventory-ci.yml
git diff --cached --stat
git commit -m "Add GitHub Actions inventory CI and staging rehearsal"
git push -u origin feature/module5-pipeline
```

**Command notes**

- `git switch -c` creates a feature branch, `mkdir -p` creates the workflow directory, and `cat ... <<'YAML'` writes the workflow literally. `git diff --cached --stat` checks staged scope. `git commit -m` records the workflow edit, and `git push -u` pushes and sets tracking.
- `on` defines the triggers. The manual Boolean input defaults to a clean run. `permissions: contents: read` restricts the `GITHUB_TOKEN`; `persist-credentials: false` avoids keeping the checkout token available to later Git commands. `needs: ci` makes staging depend on CI success, and its `if` limits promotions to `main` push or manual runs. `concurrency` serializes overlapping staging jobs in the group, with running jobs allowed to finish.
- `bash -n` checks syntax. `tar -czf` creates (`-c`) a gzip archive (`-z`) in the specified file (`-f`); `sha256sum` produces checksums. `printf` writes the run SHA to the manifest. A subshell changes directories for checksum paths that can be verified after the download.
- `sha256sum --check` verifies the downloaded files, and `test ... =` verifies the revision. `mktemp -d` creates a temporary staging directory. `tar -xzf ... -C PATH` extracts the compressed archive into the candidate directory. The previous fixture is built and validated before promotion.
- `ln -s` creates a symbolic link and `mv -Tf --` replaces the active link without treating its target directory as a destination (`-T`), forcing replacement (`-f`). The shell function reuses that operation for promotion and rollback. `exit 1` keeps the run red after rollback, so the incident remains visible.
- The artifact actions upload and download the same named release bundle. `if-no-files-found: error` fails packaging when no files match, and `retention-days` controls lab retention.

Open and merge the workflow PR after the CI job succeeds. Review the CI run and the `main` push run under **Actions**. The PR run should show a skipped staging job. The `main` run should show `SMOKE PASS` after deployment. These are the expected outcomes if you have no unfulfilled environment gate.

## 5. Build artifacts and version management

Open the successful `main` run, download `inventory-<SHA>` from **Artifacts**, and inspect the filenames. The archive carries only the files that passed the checks. Run the following from the folder where you extracted the outer artifact ZIP.

```bash
cat revision.txt
sha256sum --check SHA256SUMS
tar -tzf inventory.tgz
```

**Command notes**

- `cat` displays the source revision. `sha256sum --check` compares the current files with the manifest. `tar -tzf` lists members (`-t`) from a gzip archive (`-z`) using the supplied filename (`-f`). Use the archive and SHA together when correlating releases, deployments and rollbacks.

The run SHA identifies the exact build input. Merge method can affect the commit SHA, so use the artifact from the run tied to the deployed event. [GitHub Actions artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)

## 6. Environment variables, secrets and configuration

Under **Settings → Environments → lab-staging**, add an environment **variable** `LAB_SITE` with value `training-use1`. Run the workflow from `main` with the manual input off. Look for `Site=training-use1` in the staging log. The workflow passes the GitHub `vars` expression to Bash through `env`, and `printf` displays only the non-secret label. If the variable is absent, the workflow displays `training`.

A deployment credential belongs in the approved secrets store. GitHub makes environment secrets available to that job after any configured protection rules pass. This simulator needs no target credential. Do not put secrets in public files, URLs, logs or artifacts. [GitHub Actions environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)

## 7. Rolling, blue-green and canary strategies

| Strategy | Traffic change | Typical rollback |
| --- | --- | --- |
| Rolling | Replace a few instances at a time. Old and new instances may serve together. | Stop the rollout and restore the previous version in batches. |
| Blue-green | Prepare a separate candidate environment, then switch traffic. | Switch back while the old environment remains usable. |
| Canary | Send a small traffic share to the candidate and increase it based on evidence. | Return candidate traffic to zero and investigate. |

The active symlink models a blue-green switch in one filesystem. Review where actual traffic switching, monitoring and state compatibility would fit when using a load balancer. A database schema change may need its own forward-compatible recovery plan.

## 8. Approvals, gates and rollback planning

Open the `lab-staging` environment and inspect protection rules. With a collaborator, optionally add them as a required reviewer and run from `main` again. Expect the staging job to wait for review, then run after approval. Keep the solo path ungated if no eligible reviewer is available.

Identify three controls in the workflow: the configuration validation in CI, the default-branch deployment condition, and the post-switch check with a rollback path. In production, define rollback criteria before release. For this lab, any failure in the active configuration check reactivates the previously validated fixture. [Review deployments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)

## 9. Pipeline logs and troubleshooting

After merging the workflow, make a disposable PR that sets the timeout to an invalid value. Its test should fail, so the package and upload steps are skipped and staging cannot run. Keep the PR open for the next check.

```bash
git switch main
git pull --ff-only
git switch -c lab/module5-invalid-config
printf 'REQUEST_TIMEOUT_SECONDS=0\n' > config/inventory.env
git add -- config/inventory.env
git commit -m "Exercise failing inventory validation"
git push -u origin lab/module5-invalid-config
```

**Command notes**

- The first two Git commands obtain the current `main` workflow. `switch -c` isolates the deliberate fault. `printf > FILE` replaces the test setting, and `add`, `commit -m`, and `push -u` send the single fixture change for review. Do not merge the invalid PR.

Open the PR against `main`. Under **Checks** or **Actions**, expand **Test inventory configuration**. Expect the validator's out-of-range message and exit code `1`. If checkout fails, inspect token access or the action version. If package pickup fails, verify artifact name matches and that `needs: ci` succeeded. Use the first failed step rather than just the top-level red status.

## 10. Post-deployment validation and smoke testing

Add an independent contract check on the invalid-config PR branch after restoring the fixture. Place this step directly after **Test inventory configuration** and before packaging, at the same YAML indentation.

```yaml
      - name: Check reject path
        shell: bash
        run: |
          bad=$(mktemp)
          printf 'REQUEST_TIMEOUT_SECONDS=99\n' > "$bad"
          result=0
          bash scripts/check-config.sh "$bad" || result=$?
          rm -- "$bad"
          test "$result" -eq 1
```

**Command notes**

- `mktemp` creates a temporary file, then `printf` writes invalid input. The `||` branch captures the exit code immediately. `rm --` removes the fixture path, and `test ... -eq 1` requires the exact rejection code. This protects against an accidentally permissive validator and distinguishes a missing-file error from an expected rejection.

Restore the approved setting and publish the new test step.

```bash
git restore --source=main -- config/inventory.env
bash scripts/check-config.sh
git add -- config/inventory.env .github/workflows/inventory-ci.yml
git diff --cached --stat
git commit -m "Restore valid config and test the validator rejection path"
git push
```

**Command notes**

- `restore --source=main -- PATH` copies the locally synchronized approved config into the worktree. `bash` checks it before staging. `diff --cached --stat` shows the index changes, and `git push` updates the tracked PR branch. The PR should now show a passing validation and rejection check. Review the final PR diff before merging.

## End-to-end demo - failed promotion and verified rollback

1. In **Actions → Inventory CI and staging rehearsal**, select **Run workflow**, choose `main` and leave `simulate_smoke_failure` off. Confirm the candidate passed the smoke test. Capture the run link and artifact SHA.
2. Dispatch again on `main` with `simulate_smoke_failure` on. CI should pass because it tests the source config. Staging then copies the verified artifact and introduces a bad value only in its temporary candidate directory.
3. Expand **Verify the bundle and promote candidate**. Look for the validator error, `SMOKE FAIL`, `Config OK: REQUEST_TIMEOUT_SECONDS=5`, and `ROLLBACK VERIFIED`. The workflow should still be marked failed, with the prior configuration verified locally on the runner.
4. Dispatch a fresh clean run with the input off. Verify the SHA, the successful smoke test, and the evidence that the runner has no persistent production state across runs.

Explain which failure occurred before packaging and which occurred after promotion. Record the first failing check, affected revision, recovery action, and successful post-recovery result.

## Cleanup

Close any unmerged lab-only pull requests and delete their temporary branches from GitHub if desired. Keep the public repository, workflow and evidence for review. The simulated deployment lives inside a GitHub-hosted job. Revoke a lab token when you finish pushing.

[GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · [Building and testing code with actions](https://docs.github.com/en/actions/automating-builds-and-tests)
