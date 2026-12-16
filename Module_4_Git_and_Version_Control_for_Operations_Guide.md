# Module 4 - Git and Version Control for Operations

**Platform:** Ubuntu Server 24.04 LTS on EC2, Bash, Git, and a browser signed in to GitHub.  
**Outcome:** Clone a public operations repository, review and merge a configuration change, and recover from a bad deployment commit.

## Prepare the environment

Run terminal blocks on the EC2 instance as your regular user. Use `sudo` only for package setup. The labs use a new **public GitHub repository** and synthetic inventory data. Anyone can read a public repository and its history, so keep passwords, keys, real hostnames and production configuration out of it. No earlier module is required.

Create a public repository named `sre-module4-ops` on GitHub under your own account. Choose a different unused name if needed. Leave the README, license and `.gitignore` options unselected so the first push can initialize `main`. Use your own repo for all changes.

For pushes over HTTPS, create a fine-grained personal access token in **Settings → Developer settings → Personal access tokens → Fine-grained tokens**. Choose your account as resource owner, restrict access to the new repository, set a short expiry, and grant **Repository permissions → Contents → Read and write**. When Git prompts for credentials, use your GitHub username and paste the token at the password prompt. Public clones and reads do not require that token. Open, review and merge pull requests in the browser using your signed-in session.

```bash
sudo apt-get update
sudo apt-get install -y git
git --version

LAB="$HOME/sre-module4"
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
REPO_URL='https://github.com/YOUR_GITHUB_OWNER/sre-module4-ops.git'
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

## Topics and mini exercises

Labs 1–9 use a working clone of the seed repository. Run Lab 1 before the others. Recreate it from the setup above if you are starting from a fresh instance. If you reconnect, run `LAB="$HOME/sre-module4"` and `cd "$LAB/ops"` in the new session.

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
- `git reflog -5 --oneline` shows five recent local reference movements in compact form. To recover lost work, first identify the commit in that output, then use `git branch RECOVERY_NAME COMMIT_ID` to give it a new branch reference. The end-to-end demo uses `git revert` for committed work.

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

## End-to-end demo - configuration rollout and rollback

Simulate a configuration rollout in a private local branch of the public repo's clone. Treat the validator as the deployment check. The known-good config is `v1.0.0` with a timeout of `8`. A later edit introduces an out-of-range value, and recovery should preserve the failed commit in the audit trail.

### A. Establish the known-good baseline and reproduce the fault

Requires the working clone and tag from Labs 1, 5 and 6. Use the same EC2 shell. If starting later, re-establish `LAB="$HOME/sre-module4"` and enter `$LAB/ops`.

```bash
git status --short
git switch -c lab/rollout-rollback v1.0.0
bash scripts/check-config.sh | tee "$LAB/evidence/rollout-baseline.txt"

printf 'REQUEST_TIMEOUT_SECONDS=0\n' > config/inventory.env
git add -- config/inventory.env
git commit -m "Simulate an invalid inventory timeout"

bash scripts/check-config.sh 2>&1 | tee "$LAB/evidence/rollout-failure.txt"
printf 'validator exit=%s\n' "${PIPESTATUS[0]}"
git log --oneline -3
git diff v1.0.0 HEAD -- config/inventory.env
```

**Command notes**

- `git switch -c BRANCH v1.0.0` starts the incident simulation from the tagged snapshot. The known-good command should print `Config OK`. `tee` saves it.
- The new commit records the bad lab value. `2>&1` routes the validator error into the captured output. `${PIPESTATUS[0]}` reads the validator's exit code before another Bash command overwrites the array. It should be `1`.
- `git log --oneline -3` shows recent commit IDs. `git diff v1.0.0 HEAD -- PATH` pinpoints the release-to-incident config difference. Use the diff alongside the failing check to identify the scoped rollback.

### B. Revert and verify

Confirm that `HEAD` is the simulated invalid-timeout commit before reverting.

```bash
git show --no-patch --oneline HEAD
git revert --no-edit HEAD
bash scripts/check-config.sh | tee "$LAB/evidence/rollout-recovery.txt"
printf 'validator exit=%s\n' "${PIPESTATUS[0]}"
git diff --exit-code v1.0.0 HEAD -- config/inventory.env
printf 'tag comparison exit=%s\n' "$?"
git log --oneline -3
git status --short --branch
```

**Command notes**

- `git show --no-patch --oneline HEAD` identifies the target in compact form. `git revert --no-edit HEAD` makes an inverse commit using Git's default message. Use a revert for a shared change when you need to preserve the deployment and rollback history.
- Check the validator's pipeline exit and compare the recovered file to the release with `git diff --exit-code`. That comparison returns `0` for no difference and `1` for differences. `git log` should show both the faulty commit and its revert. `git status` checks for leftover changes.

Expect validator exit `0`, tag comparison exit `0`, and the original timeout of `8`. Record the release tag, faulty commit, revert commit, initial failure, and passing verification in a short incident note.

## Cleanup and handoff

```bash
git switch main
git status --short --branch
git branch --list 'lab/*'
```

**Command notes**

- `git switch main` leaves the clone on its normal branch. `git status --short --branch` checks worktree and tracking state. `git branch --list 'lab/*'` lists the local practice branches that hold the conflict, rebase and rollback evidence.

Keep the public GitHub repository and the validator for **Module 5**, where **GitHub Actions** will run the check from a workflow. Keep `$LAB/evidence` for review. Revoke the lab token when you no longer need to push over HTTPS.
