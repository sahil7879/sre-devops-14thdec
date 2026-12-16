# Modules 4 and 5 - Git, GitHub Actions and Deployment Support

**Platform:** Ubuntu Server 24.04 LTS on EC2, Bash, Git, and a browser signed in to GitHub.  
**Outcome:** Trace a configuration change through Git, pull request review, GitHub Actions, staged promotion and verified rollback.

## Prepare the environment

Run terminal blocks on the EC2 instance as your regular user. Use `sudo` only for package setup. The labs use a new **public GitHub repository** and synthetic inventory data. Anyone can read a public repository and its history, so keep passwords, keys, real hostnames and production configuration out of it. No earlier module is required.

Create a public repository named `sre-module45-ops` on GitHub under your own account. Choose a different unused name if needed. Leave the README, license and `.gitignore` options unselected so the first push can initialize `main`. Use your own repo for all changes.

For pushes over HTTPS, create a fine-grained personal access token in **Settings → Developer settings → Personal access tokens → Fine-grained tokens**. Choose your account as resource owner, restrict access to the new repository, set a short expiry, and grant **Repository permissions → Contents and Workflows → Read and write**. When Git prompts for credentials, use your GitHub username and paste the token at the password prompt. Public clones and reads do not require that token. Open, review and merge pull requests in the browser using your signed-in session.

```bash
sudo apt-get update
sudo apt-get install -y git
git --version

LAB="$HOME/sre-module45"
mkdir -p "$LAB"/{seed,evidence}
cd "$LAB/seed"
git init -b main
git config --local user.name "YOUR_GIT_DISPLAY_NAME"
git config --local user.email "YOUR_GITHUB_NOREPLY_EMAIL"
git config --local credential.helper ""
```

**Command notes**

- `apt-get update` refreshes Ubuntu's package indexes; `install -y git` installs Git and accepts package prompts. `git --version` identifies the installed version for troubleshooting.
- `mkdir -p` creates missing parents and `{seed,evidence}` expands to two directories. `cd` changes to the seed directory. Use a fresh workspace, or resume at the relevant checkpoint if you have already created this lab.
- `git init -b main` initializes history with `main` as the starting branch. `git config --local` applies the author and credential settings only to this repository. Replace the quoted author placeholders, using the GitHub-provided no-reply address shown in email settings if you want to keep your email private. The empty credential-helper value clears the inherited helper list for this repo. Git can prompt again when a later push needs credentials.

[Create a GitHub repository from local code](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github) · [Manage personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

### Seed the sample operations repository

Replace `YOUR_GITHUB_OWNER` and the repository name in the URL if needed. Run from `$LAB/seed` after the earlier block.

```bash
REPO_URL='https://github.com/YOUR_GITHUB_OWNER/sre-module45-ops.git'
mkdir -p config scripts
printf '# Inventory operations lab\n' > README.md
printf 'REQUEST_TIMEOUT_SECONDS=5\n' > config/inventory.env
cat > .gitignore <<'IGNORE'
/.local/
*.pem
*.key
IGNORE

cat > scripts/check-config.sh <<'BASH'
#!/bin/bash
set -u
file=${1:-config/inventory.env}
if [[ ! -f $file || ! -r $file ]]; then
  printf 'Cannot read configuration: %s\n' "$file" >&2
  exit 2
fi
value=$(cat -- "$file") || exit 2
if [[ ! $value =~ ^REQUEST_TIMEOUT_SECONDS=([1-9]|[12][0-9]|30)$ ]]; then
  printf 'Invalid config: expected REQUEST_TIMEOUT_SECONDS between 1 and 30\n' >&2
  exit 1
fi
printf 'Config OK: %s\n' "$value"
BASH

bash -n scripts/check-config.sh
bash scripts/check-config.sh
git add -- README.md .gitignore config/inventory.env scripts/check-config.sh
git diff --cached --stat
git commit -m "Seed inventory operations lab"
git remote add origin "$REPO_URL"
git remote -v
git push -u origin main
```

**Command notes**

- `printf ... > FILE` creates a fixture and replaces its content on rerun. `cat > FILE <<'MARKER'` writes a literal here-document. `.gitignore` keeps matching untracked files out of normal staging; it does not change files already tracked.
- `set -u` makes unset-variable expansion an error. `${1:-...}` defaults to the sample config, `-f` checks for a regular file, and `-r` checks readability. The `=~` test requires the whole config to have the expected key and a value from 1 to 30. `>&2` sends diagnostics to stderr. Exit `2` reports a file/input error and `1` reports an invalid value; success prints the accepted config.
- `bash -n` checks syntax without executing. `bash SCRIPT` runs the check. `git add -- PATH...` stages the named paths; `--` separates options from paths. `git diff --cached --stat` summarizes staged changes. `git commit -m MESSAGE` records staged content and sets the message.
- `git remote add origin URL` names the GitHub repository `origin`. `git remote -v` shows fetch and push URLs. `git push -u origin main` sends the local branch to GitHub and sets its upstream, which links local and remote branches for later status and synchronization checks.

Expect `Config OK: REQUEST_TIMEOUT_SECONDS=5` before the push. Refresh GitHub and check that `main` contains the four seed files. If a command fails, fix that step before continuing.

## Module 4 - Git and version control

Labs 1–9 use a working clone of the seed repository. Run Lab 1 before the others. Recreate it from the setup above if you are starting from a fresh instance. If you reconnect, run `LAB="$HOME/sre-module45"` and `cd "$LAB/ops"` in the new session.

### 1. Git and distributed version control

A normal clone has its own repository history. It can inspect commits and create branches locally. A remote lets teammates exchange changes. This is useful during an incident when you need to identify what configuration was deployed.

```bash
cd "$LAB"
git clone "$REPO_URL" ops
cd "$LAB/ops"
git remote -v
git log -1 --oneline
git ls-files
git config --local user.name "YOUR_GIT_DISPLAY_NAME"
git config --local user.email "YOUR_GITHUB_NOREPLY_EMAIL"
git config --local credential.helper ""
```

**Command notes**

- `git clone URL ops` copies history into `ops`, creates `origin` and checks out the default branch. If reopening this exercise, enter the existing clone instead of cloning over it.
- `git log -1 --oneline` shows one commit on one line. `git ls-files` lists files in the index. `git remote -v` confirms the clone points to GitHub. Use these to identify the source and version of a working copy.
- Clone-local `git config` sets the author and disables automatic credential saving for the lab, because the seed repository's local configuration is separate.

Expect to see the seed commit and the files `README.md`, `.gitignore`, `config/inventory.env` and `scripts/check-config.sh`. [git clone](https://git-scm.com/docs/git-clone)

### 2. Repositories, working tree, staging area and commits

The working tree holds files you edit. The index holds the contents selected for the next commit. A commit records a snapshot of the index. Use the staged diff as a final check before committing a production change.

```bash
git status --short --branch
printf '\nTrack inventory config changes here.\n' >> README.md
git diff -- README.md
git add -- README.md
git diff --cached -- README.md
git restore --staged -- README.md
git restore -- README.md
git status --short --branch
```

**Command notes**

- `status --short --branch` shows a compact change list and branch/upstream summary. `>>` appends a line. `git diff -- PATH` compares the working copy with the index and `--cached` compares staged content with the current commit.
- `git add -- README.md` stages the edit. `git restore --staged -- README.md` resets the staged copy while leaving the worktree edit. `git restore -- README.md` then discards the disposable edit from the worktree. Use `restore` on an explicitly reviewed path.

Observe the edit move from unstaged to staged, then verify the worktree is clean. [git restore](https://git-scm.com/docs/git-restore)

### 3. Branching strategies and feature branches

A branch is a movable reference to a commit. A short-lived feature branch isolates one reviewable change. Teams may also maintain release branches for supported versions. Use a feature branch for a bounded configuration update that can be validated and reviewed.

```bash
git switch main
git pull --ff-only
git switch -c feature/request-timeout
printf 'REQUEST_TIMEOUT_SECONDS=8\n' > config/inventory.env
bash scripts/check-config.sh
git diff -- config/inventory.env
git add -- config/inventory.env
git commit -m "Raise inventory request timeout to 8 seconds"
git push -u origin feature/request-timeout
```

**Command notes**

- `git switch main` changes branches. `git pull --ff-only` fetches and advances `main` only if it can fast-forward. If histories diverge, inspect rather than forcing the update.
- `git switch -c` creates and checks out the feature branch. Review the one-line change with `git diff` and validate it with `bash` before staging and committing.
- `git push -u` publishes the feature branch and sets its upstream. It gives reviewers a GitHub branch without moving `main`.

Expect `Config OK: REQUEST_TIMEOUT_SECONDS=8`. Leave this branch on GitHub for Lab 5. [git switch](https://git-scm.com/docs/git-switch)

### 4. Merge, rebase and conflict resolution

A merge joins branch histories. A rebase replays branch commits onto another base and gives those replayed commits new IDs. Use a merge when you want to preserve existing branch history. For this lab, rebase only a private local branch.

Start with a clean worktree. The next commands intentionally change the same line on two **local-only** branches.

```bash
git switch main
git switch -c lab/conflict-app
printf 'REQUEST_TIMEOUT_SECONDS=9\n' > config/inventory.env
git add -- config/inventory.env
git commit -m "Set application timeout to 9 seconds"

git switch main
git switch -c lab/conflict-ops
printf 'REQUEST_TIMEOUT_SECONDS=12\n' > config/inventory.env
git add -- config/inventory.env
git commit -m "Set operations timeout to 12 seconds"

git switch lab/conflict-app
git merge lab/conflict-ops
```

**Command notes**

- `git switch -c` starts both branches from `main`. The `printf`, `add` and `commit -m` commands record conflicting versions of one config line.
- `git merge lab/conflict-ops` attempts to join that branch into the currently checked-out branch. Expect a nonzero status and a content conflict. The local-only branches keep this exercise isolated from the public feature PR.

Run the next block only after Git reports the conflict. In a real change, agree on the intended value before staging it.

```bash
git status --short
git diff -- config/inventory.env
printf 'REQUEST_TIMEOUT_SECONDS=12\n' > config/inventory.env
bash scripts/check-config.sh
git add -- config/inventory.env
git merge --continue
git log --oneline --graph -6
```

**Command notes**

- `git status --short` shows `UU` for an unresolved file. `git diff` displays the conflicting versions. Writing the agreed value replaces the fixture's conflict markers. Validate it, then `git add` marks the path resolved in the index.
- `git merge --continue` completes the merge. If an editor opens, save the merge message and exit. `git log --oneline --graph -6` draws the latest six commits. While a merge is in progress, `git merge --abort` cancels it and tries to restore the pre-merge state.

For the rebase exercise, start an independent README change from `main` and replay it on the resolved local branch.

```bash
git switch main
git switch -c lab/rebase-sandbox
printf '\nLocal rebase example.\n' >> README.md
git add -- README.md
git commit -m "Document the local rebase example"
git rev-parse --short HEAD
git rebase lab/conflict-app
git rev-parse --short HEAD
git log --oneline --graph -6
git switch main
```

**Command notes**

- `git rev-parse --short HEAD` prints the abbreviated tip commit ID. `git rebase lab/conflict-app` replays the README commit on the resolved branch tip. Compare the IDs before and after even though the README change is the same. `git rebase --abort` cancels an in-progress rebase if needed. Use this on unshared work to avoid rewriting a colleague's history.

[git merge](https://git-scm.com/docs/git-merge) · [git rebase](https://git-scm.com/docs/git-rebase)

### 5. Pull requests and code review

A pull request (PR) proposes a change between branches and records the diff, discussion and merge outcome. In production, review the scope, verification and rollback before approving a deployment-related file.

1. Open your GitHub repository. Choose **Pull requests → New pull request**. Set base to `main` and compare to `feature/request-timeout`.
2. Title it `Raise inventory request timeout to 8 seconds`. Describe the previous and proposed values, successful local validation, and rollback to the previous approved value if timeouts worsen.
3. Under **Files changed**, verify that only `config/inventory.env` changed. If working with a collaborator, have them submit a review through **Review changes**. For a solo lab, record a review comment on the diff. PR authors cannot approve their own PR.
4. Merge the PR once any repository-required approvals or checks pass. Return to the clone and synchronize it.

```bash
git switch main
git pull --ff-only
git log --oneline -5
git show HEAD:config/inventory.env
bash scripts/check-config.sh
```

**Command notes**

- `git pull --ff-only` advances the local base after the GitHub merge without creating a separate local merge commit. `git log --oneline -5` shows recent commits. `git show HEAD:PATH` reads the file stored in the checked-out commit, and running the validator verifies the pulled working copy.

Expect `REQUEST_TIMEOUT_SECONDS=8` in both checks. This approved state is the basis for the release. [Create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)

### 6. Tags, releases and versioning

A release tag marks a specific commit. An annotated tag records metadata and a message. A GitHub Release adds published notes and optional assets associated with a tag. Use a release tag to identify a known-good configuration or correlate a deployed revision with incident evidence.

Run after Lab 5 when `main` is current and the validator passes.

```bash
git tag -a v1.0.0 -m "Validated inventory configuration" HEAD
git show --no-patch v1.0.0
git push origin v1.0.0
```

**Command notes**

- `git tag -a` creates an annotated tag; `-m` supplies its message and `HEAD` is the approved target. `git show --no-patch` displays tag and commit information without the diff. `git push origin v1.0.0` publishes only the named tag.

On GitHub, open **Releases → Draft a new release**, select the existing `v1.0.0` tag, record the validated timeout, and publish the lab release. Here `1.0.0` is a baseline version. In a SemVer project, major, minor and patch represent compatibility changes, compatible features and compatible fixes, respectively. Keep published tags stable. [GitHub releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) · [Semantic Versioning](https://semver.org/)

### 7. Configuration and deployment files in Git

Track reviewable desired state, such as a deployment manifest or non-secret configuration defaults. Store environment-specific credentials in the approved secret system and inject them at runtime. During an incident, compare the reviewed release content with the running config before changing either.

```bash
mkdir -p .local
printf 'DUMMY_LOCAL_VALUE=example\n' > .local/lab.env
git check-ignore -v -- .local/lab.env
git diff v1.0.0 HEAD -- config/
bash scripts/check-config.sh config/inventory.env
```

**Command notes**

- `mkdir -p` creates the ignored local directory. The sample is intentionally synthetic. `git check-ignore -v -- PATH` shows the ignore rule and its source. Use it to verify which untracked paths match before staging.
- `git diff TAG HEAD -- config/` compares committed snapshots just for the config path. An empty diff means the current committed config matches that release. The explicit path argument tells the validator which config to check.

Use this exercise after the release tag exists. If a credential was committed, revoke or rotate it promptly and follow the repository's incident procedure. Ignoring its path only affects normal tracking of future untracked files. [gitignore](https://git-scm.com/docs/gitignore)

### 8. Common Git issues and recovery commands

For an unstaged error, inspect the diff and restore only the intended path. For a shared bad commit, `git revert` records an inverse commit while keeping audit history. For a lost local branch reference, `git reflog` can help identify its earlier commit ID.

Start on clean `main`. This exercise creates a disposable local branch so `main` and the release remain usable.

```bash
git status --short
git switch -c lab/recovery
printf '\nTemporary recovery exercise.\n' >> README.md
git diff -- README.md
git restore -- README.md
git status --short
git reflog -5 --oneline
git switch main
```

**Command notes**

- `git status --short` confirms the worktree state. `git switch -c` creates the disposable branch, `git diff` shows the change, and `git restore -- README.md` discards only the fixture edit. This is useful for a local edit you have explicitly decided to discard.
- `git reflog -5 --oneline` shows five recent local reference movements in compact form. To recover lost work, first identify the commit in that output, then use `git branch RECOVERY_NAME COMMIT_ID` to give it a new branch reference. Use `git revert COMMIT_ID` when the fault is in a commit already shared with others.

[git reflog](https://git-scm.com/docs/git-reflog) · [git revert](https://git-scm.com/docs/git-revert)

### 9. Secure repository access and credentials

Public reads are anonymous. Pushes require an authorized identity. Scope write access to the task and avoid preserving tokens in URLs, shell history or command output. In production, separate human and automation access using the organization's approved identity mechanism.

```bash
git remote get-url origin
git config --local --get credential.helper
git ls-remote --heads origin main
```

**Command notes**

- `git remote get-url origin` returns the configured URL. Confirm it contains no token or username/password pair before sharing any evidence.
- `git config --local --get credential.helper` reads the clone-local setting. Expect an empty value from setup. `git ls-remote --heads origin main` asks the remote for the matching branch ref without fetching commits. A successful public read verifies the URL and remote branch, while authorized write access is demonstrated by the earlier push.

For `Authentication failed`, confirm the login, expiry, repository selection and token permissions. For a non-fast-forward error, fetch and review branch history before deciding how to integrate it. For an SSH workflow, verify the GitHub host fingerprint and use a separate passphrase-protected key. [GitHub authentication](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github) · [Git credential handling](https://git-scm.com/docs/gitcredentials)

## Module 5 - GitHub Actions, CI/CD and deployment support

Continue in the same `$HOME/sre-module45/ops` clone after finishing the Git mini-exercises and pushing `v1.0.0`. Use a new empty public repository for this combined walkthrough if you have already completed the separate guides. This keeps the sample branches, tags and workflows predictable. A token that only has Contents access will be rejected when you push a workflow file. Add Workflows read/write or use the signed-in GitHub editor.

```bash
cd "$HOME/sre-module45/ops"
git switch main
git pull --ff-only
git ls-remote --exit-code --tags origin refs/tags/v1.0.0
bash scripts/check-config.sh
```

**Command notes**

- `cd` enters the working clone. `git switch main` selects the base branch, and `git pull --ff-only` syncs it without creating a local merge. `ls-remote --tags` checks the exact remote tag. `--exit-code` returns an error when no ref matches. Run the validator and confirm the baseline is `8` before adding the workflow.

### 1. CI/CD concepts and benefits

CI validates small changes quickly and records their results. A pipeline gives every proposed change the same source inputs, checks and output. In production, repeatable evidence helps a reviewer decide whether an inventory default can be released. Find the Module 4 file and predict which values pass before writing the pipeline.

```bash
cat config/inventory.env
bash scripts/check-config.sh
printf 'validator exit=%s\n' "$?"
```

**Command notes**

- `cat` reads the current configuration and `bash` invokes the validator. `printf` prints `$?`, the previous command's exit status, immediately. Expect `0` for healthy data. This is the same pass/fail contract the CI runner uses.

### 2. Continuous Integration, Delivery and Deployment

| Concept | In this guide | Production example |
| --- | --- | --- |
| Continuous Integration | A pull request runs syntax and configuration checks. | Catch an invalid setting while the change is still under review. |
| Continuous Delivery | A passing run creates a named, verified release bundle. | Keep a deployable artifact ready for a controlled promotion. |
| Continuous Deployment | A successful push to `main` promotes into simulated staging automatically unless an environment gate pauses it. | Promote every verified revision into a test environment. |

Open your repo's **Actions** tab and make sure Actions is enabled. The CI run appears after opening the workflow pull request. In production, the choice of gate is made per environment and change risk.

### 3. Source, build, test, package, deploy and verify

| Stage | Evidence to find |
| --- | --- |
| Source | Checkout records the source commit. |
| Build | Bash syntax validation checks the interpreted script before tests. |
| Test | The config validator returns an exit code. |
| Package | The run produces a commit-specific archive and checksum. |
| Deploy | A separate job downloads that artifact, verifies it and switches a simulated staging release. |
| Verify | The smoke check validates the configuration from the active deployment path. |

The shell-based fixture has no compilation stage. Build here means a syntax and input-shape validation before testing and packaging. Successful staging exists only on the hosted runner for that job. No EC2 SSH credential or cloud deployment is needed.

### 4. Pipeline as code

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
      - name: Check validator rejection behavior
        shell: bash
        run: |
          bad=$(mktemp)
          printf 'REQUEST_TIMEOUT_SECONDS=99\n' > "$bad"
          result=0
          bash scripts/check-config.sh "$bad" || result=$?
          rm -- "$bad"
          test "$result" -eq 1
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
      - name: Checkout approved rollback tag
        uses: actions/checkout@v7
        with:
          ref: refs/tags/v1.0.0
          path: baseline
          persist-credentials: false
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
          cp -- baseline/config/inventory.env "$root/previous/config/inventory.env"
          printf 'Rollback tag=v1.0.0 commit=%s\n' "$(git -C baseline rev-parse HEAD)"
          bash baseline/scripts/check-config.sh "$root/previous/config/inventory.env"

          validator="$root/candidate/scripts/check-config.sh"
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
            bash baseline/scripts/check-config.sh "$root/current/config/inventory.env"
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
- `sha256sum --check` verifies the downloaded files, and `test ... =` verifies the revision. `mktemp -d` creates a temporary staging directory. `tar -xzf ... -C PATH` extracts the compressed archive into the candidate directory. Staging checks out the reviewed `v1.0.0` tag into `baseline`. `cp --` copies its config into the previous-release directory, `git -C baseline rev-parse HEAD` records the tag commit, and the tagged validator confirms the rollback configuration before promotion.
- `ln -s` creates a symbolic link and `mv -Tf --` replaces the active link without treating its target directory as a destination (`-T`), forcing replacement (`-f`). The shell function reuses that operation for promotion and rollback. `exit 1` keeps the run red after rollback, so the incident remains visible.
- The rejection step uses `mktemp` to create a disposable fixture. `|| result=$?` captures the validator status, `rm --` removes the file and `test "$result" -eq 1` requires the specific invalid-config result.
- The artifact actions upload and download the same named release bundle. `if-no-files-found: error` fails packaging when no files match, and `retention-days` controls lab retention.

Open and merge the workflow PR after the CI job succeeds. Review the CI run and the `main` push run under **Actions**. The PR run should show a skipped staging job. The `main` run should show `SMOKE PASS` after deployment. These are the expected outcomes if you have no unfulfilled environment gate.

### 5. Build artifacts and version management

Open the successful `main` run, download `inventory-<SHA>` from **Artifacts**, and inspect the filenames. The archive carries only the files that passed the checks. Run the following from the folder where you extracted the outer artifact ZIP.

```bash
cat revision.txt
sha256sum --check SHA256SUMS
tar -tzf inventory.tgz
```

**Command notes**

- `cat` displays the source revision. `sha256sum --check` compares the current files with the manifest. `tar -tzf` lists members (`-t`) from a gzip archive (`-z`) using the supplied filename (`-f`). Use the archive and SHA together when correlating releases, deployments and rollbacks.

The run SHA identifies the exact build input. Merge method can affect the commit SHA, so use the artifact from the run tied to the deployed event. [GitHub Actions artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)

### 6. Environment variables, secrets and configuration

Under **Settings → Environments → lab-staging**, add an environment **variable** `LAB_SITE` with value `training-use1`. Run the workflow from `main` with the manual input off. Look for `Site=training-use1` in the staging log. The workflow passes the GitHub `vars` expression to Bash through `env`, and `printf` displays only the non-secret label. If the variable is absent, the workflow displays `training`.

A deployment credential belongs in the approved secrets store. GitHub makes environment secrets available to that job after any configured protection rules pass. This simulator needs no target credential. Do not put secrets in public files, URLs, logs or artifacts. [GitHub Actions environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)

### 7. Rolling, blue-green and canary strategies

| Strategy | Traffic change | Typical rollback |
| --- | --- | --- |
| Rolling | Replace a few instances at a time. Old and new instances may serve together. | Stop the rollout and restore the previous version in batches. |
| Blue-green | Prepare a separate candidate environment, then switch traffic. | Switch back while the old environment remains usable. |
| Canary | Send a small traffic share to the candidate and increase it based on evidence. | Return candidate traffic to zero and investigate. |

The active symlink models a blue-green switch in one filesystem. Review where actual traffic switching, monitoring and state compatibility would fit when using a load balancer. A database schema change may need its own forward-compatible recovery plan.

### 8. Approvals, gates and rollback planning

Open the `lab-staging` environment and inspect protection rules. With a collaborator, optionally add them as a required reviewer and run from `main` again. Expect the staging job to wait for review, then run after approval. Keep the solo path ungated if no eligible reviewer is available.

Identify three controls in the workflow: the configuration validation in CI, the default-branch deployment condition, and the post-switch check with a rollback path. In production, define rollback criteria before release. For this lab, any failure in the active configuration check reactivates the configuration from the reviewed `v1.0.0` tag. [Review deployments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)

### 9. Pipeline logs and troubleshooting

In a successful workflow run, expand **Checkout source**, **Test inventory configuration** and **Upload release bundle**. Match each log to the associated commit and artifact. In the shared demo, use the same view to find the first failed test before packaging. For a failed checkout, check source access and the action version. If a staging download fails, check the artifact name and the status of the dependent CI job.

### 10. Post-deployment validation and smoke testing

The **Check validator rejection behavior** step exercises the invalid-input branch of the validator. The **Verify the bundle and promote candidate** step validates the configuration read through the simulated staging link after promotion. Open that staging step in a successful `main` run and find the rollback baseline check and `SMOKE PASS`. These checks answer separate questions about the validator and the active configuration. The shared demo shows what happens when each layer fails.

## Shared end-to-end demo - inventory timeout change through Git and GitHub Actions

**Scenario.** The inventory timeout is `8` seconds in the published `v1.0.0` baseline. A request comes in to raise it to `12`. Demonstrate how a bad proposed value is caught before merge, how the approved value reaches staging, and how GitHub Actions rolls back a separate deployment-time fault. Use the same public repository, clone, workflow and environment from the earlier sections.

This is one change from proposal through recovery. The deployment is a simulation on a GitHub-hosted runner. Its files exist only for that job. The `v1.0.0` Git tag is the approved rollback source throughout the demo.

### A. Identify the baseline and propose the change

Run from the working clone created in the Git section. Confirm `git status` shows a clean worktree before changing the configuration.

```bash
git switch main
git pull --ff-only
git status --short --branch
git fetch origin tag v1.0.0
git show v1.0.0:config/inventory.env
git switch -c feature/inventory-timeout-release
printf 'REQUEST_TIMEOUT_SECONDS=0\n' > config/inventory.env
git diff -- config/inventory.env
git add -- config/inventory.env
git commit -m "Propose inventory timeout change"
git push -u origin feature/inventory-timeout-release
```

**Command notes**

- `git pull --ff-only` advances the local `main` only if its history can move forward cleanly. `fetch origin tag v1.0.0` fetches the named baseline, and `git show TAG:PATH` reads the committed config without changing the worktree. Expect `8`.
- `git switch -c` isolates the change. `printf ... > FILE` writes the intentional bad proposal. `git diff -- PATH` shows the edit, `git add --` stages the path and `git commit -m` records the proposal. `push -u` sends the branch to GitHub and sets its upstream.

Open a pull request with base `main` and compare `feature/inventory-timeout-release`. In **Checks**, open **Test inventory configuration** and identify the rejected value. The CI job should fail before artifacts are published. Staging should be skipped for the PR. Keep the PR open for the correction.

### B. Review the diff, correct the change, and merge

```bash
printf 'REQUEST_TIMEOUT_SECONDS=12\n' > config/inventory.env
bash scripts/check-config.sh config/inventory.env
git diff -- config/inventory.env
git add -- config/inventory.env
git commit -m "Use approved inventory timeout of 12 seconds"
git push
```

**Command notes**

- The correction writes `12`, then invokes the same validator used by GitHub Actions. Expect `Config OK: REQUEST_TIMEOUT_SECONDS=12`. `git push` updates the existing PR branch through its upstream. Use the final PR diff and the new check run as review evidence.

Compare the old and new check results. **Files changed** should show a single configuration line changing from `8` to `12`. Review the artifact and required checks according to your repository rules, then merge. If you work alone, record the review as a comment.

On the resulting `main` push run, observe the checkout, build, test, package, deployment and smoke steps. Record the commit SHA and the artifact name `inventory-<SHA>`. Verify the job logged the rollback baseline timeout of `8` and the successful staging candidate timeout of `12`.

### C. Publish the candidate release and inspect the evidence

After staging passes, record the exact successful `main` push run SHA. Replace the placeholder below with that SHA. Verify that `git show` prints `12` before creating the tag.

```bash
git switch main
git pull --ff-only
CANDIDATE_SHA="REPLACE_WITH_SUCCESSFUL_MAIN_RUN_SHA"
git show "$CANDIDATE_SHA:config/inventory.env"
git log --oneline -6
git tag -a v1.1.0 -m "Validated inventory timeout change" "$CANDIDATE_SHA"
git push origin v1.1.0
git diff v1.0.0 v1.1.0 -- config/inventory.env
```

**Command notes**

- The SHA identifies the successful run even if `main` has moved. `git tag -a` creates an annotated tag, `-m` supplies the message, and the SHA selects the exact commit. `push origin v1.1.0` publishes the candidate tag. The tag-to-tag diff proves the intended release change. You can attach notes to `v1.1.0` from the GitHub Releases page.

### D. Reproduce a deployment-only failure and verify rollback

In **Actions → Inventory CI and staging rehearsal → Run workflow**, select `main` and enable `simulate_smoke_failure`. Run this while `main` still points to the candidate commit from step C. If an environment protection rule pauses staging, have the configured reviewer approve the lab run.

1. Confirm CI still passes and produces an artifact. Its source configuration remains `12`.
2. In **Verify the bundle and promote candidate**, find the checksum and SHA verification, the rollback tag evidence, and the invalid test value injected into the temporary candidate.
3. Find `SMOKE FAIL`, the successful verification of `REQUEST_TIMEOUT_SECONDS=8`, and `ROLLBACK VERIFIED`. The workflow stays failed so the rejected deployment is visible.
4. Run again with `simulate_smoke_failure` off. Confirm a clean deployment and smoke result of `12`. The Git tags still identify the original baseline and approved candidate.

| Event | Expected evidence |
| --- | --- |
| Initial PR | Validation failed for timeout `0`. Packaging and staging did not run. |
| Corrected PR | CI passed for timeout `12`. The final diff changed one setting. |
| Approved `main` run | SHA-specific artifact and staging smoke check passed. |
| Injected staging fault | CI passed, staging smoke failed, rollback validated timeout `8`, and run stayed red. |
| Clean rerun | Staging smoke passed with timeout `12`. |

For a real configuration regression committed to `main`, open a new PR that reverts the change using `git revert COMMIT_ID`. The revert records an inverse commit and preserves the audit trail. In this exercise the bad runtime setting was only injected into the staging rehearsal, so the source remains the approved `12`.

## Cleanup and handoff

Keep the repo, tags and workflow for review. In the local clone, use `git switch main` and `git status --short --branch` to return to the base and confirm a clean working tree. Close any unmerged lab PRs and delete temporary branches if appropriate. Revoke a lab token when it is no longer needed.
