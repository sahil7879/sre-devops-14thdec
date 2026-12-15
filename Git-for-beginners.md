# Git Fundamentals, Architecture and Administration — A Complete Guide for DevOps and SRE

Git is one of the most important tools in modern software development, DevOps, Infrastructure as Code, CI/CD and GitOps.

Learning Git is not just about remembering `git add`, `git commit` and `git push`. You should understand:

- How Git stores files and tracks changes internally.
- What happens when you commit or push code.
- How local and remote repositories communicate.
- How multiple developers work on the same application.
- How branches, merging, rebasing and conflicts work.
- How authentication and repository permissions work.
- How to recover deleted files and incorrect commits.
- How Git integrates with Terraform, Ansible, Docker, Kubernetes and CI/CD.

For the practical examples, we will primarily use **Git on Ubuntu 24.04, Bash and GitHub as a remote repository provider**. Most commands will also work in Git Bash on Windows.

---

# Part 1 — Git Fundamentals

## 1. What is version control?

Imagine that you are developing a banking application.

On Monday, you create the first version:

```text
banking-app.py
```

On Tuesday, you add authentication:

```text
banking-app-v2.py
```

On Wednesday, you add transaction functionality:

```text
banking-app-v3.py
```

On Thursday, you fix a bug:

```text
banking-app-v3-fixed.py
```

Eventually, you have:

```text
banking-app-final.py
banking-app-final-v2.py
banking-app-final-working.py
banking-app-final-working-latest.py
```

This creates several problems.

| Problem | Impact |
|---|---|
| Multiple copies | Difficult to identify the correct version |
| Accidental deletion | Previous work may be lost |
| Multiple developers | Developers may overwrite each other's changes |
| No change history | Difficult to identify who changed something |
| Production failure | Difficult to recover a previous working version |
| No accountability | Difficult to understand why a change was made |

A Version Control System (VCS) solves these problems by maintaining a history of changes.

```text
Version 1 → Version 2 → Version 3 → Version 4
    │           │           │           │
 Initial       Login     Payments     Bug fix
```

Git allows you to navigate this history, compare versions and recover previous states.

---

## 2. What is Git?

Git is a **distributed version control system** that tracks changes to files and maintains their version history.

Git can track:

| File type | Example |
|---|---|
| Application code | Python, Java, JavaScript |
| Shell scripts | `.sh` |
| Infrastructure code | Terraform `.tf` files |
| Configuration | YAML, JSON, TOML |
| Container configuration | Dockerfile, Compose files |
| Kubernetes resources | Deployment and Service YAML |
| Documentation | Markdown files |
| Automation | Ansible playbooks |
| CI/CD pipelines | GitHub Actions workflows |

Git is particularly effective with text-based files.

It can also track binary files, but comparing and storing repeated versions of large binary files is generally less efficient.

---

## 3. Centralized vs distributed version control

### Centralized Version Control System

Examples include SVN and CVS.

```text
              Central Server
              Complete History
               /     |     \
              /      |      \
        Developer A  B   Developer C
```

The central server maintains the main repository and its history.

Developers generally work with checked-out working copies.

### Distributed Version Control System

Git follows a distributed model.

```text
               Remote Repository
                Complete History
                 /      |      \
                /       |       \
        Developer A    B    Developer C
        Local Repo  Local Repo  Local Repo
        History     History     History
```

Each normal Git clone contains its own local repository and history for the fetched references.

| Feature | Centralized VCS | Distributed VCS |
|---|---|---|
| Example | SVN | Git |
| Repository history | Primarily central server | Local and remote repositories |
| Offline commits | Generally unavailable | Supported |
| Branching | Implementation dependent | Lightweight |
| Server dependency | Higher | Lower |
| Collaboration | Centralized | Distributed |
| Recovery | Depends heavily on central backups | Other clones may help recover history |

Shallow and partial Git clones are exceptions because they may not contain the complete history or all objects.

### Real-world benefit

If your internet connection stops working, you can still:

```bash
git add .
git commit -m "Fix application configuration"
git log
git diff
git branch
```

You only need network connectivity when communicating with a remote repository.

---

## 4. Git vs GitHub vs GitLab vs Bitbucket

Git and GitHub are not the same thing.

| Technology | What it is |
|---|---|
| Git | Distributed version control software |
| GitHub | Git repository hosting and collaboration platform |
| GitLab | Git hosting and integrated DevSecOps platform |
| Bitbucket | Git hosting and collaboration platform |
| Azure Repos | Git hosting within Azure DevOps |
| Gitea | Lightweight self-hosted Git service |
| Forgejo | Community-driven self-hosted Git service |

Think of it this way:

```text
Git
 └── Technology for version control

GitHub / GitLab / Bitbucket
 └── Platforms that host Git repositories
```

Git works without GitHub.

For example:

```bash
mkdir banking-app
cd banking-app
git init
```

You now have a Git repository even without an internet connection or GitHub account.

### Platform comparison

| Feature | GitHub | GitLab | Bitbucket | Azure Repos |
|---|---|---|---|---|
| Git hosting | Yes | Yes | Yes | Yes |
| Pull/Merge requests | Yes | Yes | Yes | Yes |
| CI/CD integration | GitHub Actions | GitLab CI/CD | Pipelines | Azure Pipelines |
| Self-hosted options | Enterprise Server | Yes | Data Center | Azure DevOps Server |
| Enterprise access control | Yes | Yes | Yes | Yes |
| Common use | General DevOps and open source | Integrated DevSecOps | Atlassian environments | Microsoft enterprise environments |

For DevOps training, GitHub is a convenient starting point because it integrates directly with GitHub Actions.

---

# Part 2 — Installing and Configuring Git

## 5. Install Git on Ubuntu

```bash
sudo apt update
sudo apt install -y git
```

Verify:

```bash
git --version
```

Example:

```text
git version 2.x.x
```

The actual version depends on your installed package and repository.

### Windows

You can install Git using Git for Windows or Windows Package Manager:

```powershell
winget install --id Git.Git -e
```

Git for Windows also provides Git Bash.

| Environment | Shell |
|---|---|
| Ubuntu | Bash |
| Windows Git Bash | Bash-like environment |
| Windows PowerShell | PowerShell |
| WSL | Linux shell |
| VS Code | Depends on configured terminal |

---

## 6. Configure Git identity

Git needs identity information to record who created a commit.

```bash
git config --global user.name "Sahil"
git config --global user.email "your-email@example.com"
```

Verify:

```bash
git config --global --list
```

Example:

```text
user.name=Sahil
user.email=your-email@example.com
```

### Important distinction

These commands do not authenticate you with GitHub.

```text
Git identity
    └── Information recorded in commits

GitHub authentication
    └── Determines whether you can access a remote repository
```

A user can configure any name and email locally. Therefore, commit author information alone is not strong proof of identity.

Organizations can use signed commits and repository policies to strengthen verification.

---

## 7. Git configuration levels

Git supports multiple configuration scopes.

| Level | Command option | Applies to | Common location |
|---|---|---|---|
| System | `--system` | All users | `/etc/gitconfig` |
| Global | `--global` | Current user | `~/.gitconfig` |
| Local | `--local` | Current repository | `.git/config` |
| Worktree | `--worktree` | Specific worktree, when enabled | Worktree configuration |

Configuration precedence generally follows:

```text
System
   ↓
Global
   ↓
Local
   ↓
Worktree
   ↓
Command-specific configuration
```

Higher-priority settings override lower-priority settings.

### Real-world scenario

You work on personal and company projects.

Global identity:

```bash
git config --global user.email "personal@example.com"
```

Inside a company repository:

```bash
git config --local user.email "employee@company.example"
```

Commits in that repository use the local identity.

Check where settings originate:

```bash
git config --list --show-origin
```

### Configure the default branch

```bash
git config --global init.defaultBranch main
```

New repositories will normally use `main` as their initial branch.

---

# Part 3 — Git Architecture

## 8. Understanding the four major areas of Git

This is the most important Git concept for beginners.

```text
┌──────────────────────┐
│  Working Directory   │
│  Files you modify    │
└──────────┬───────────┘
           │
        git add
           │
           ▼
┌──────────────────────┐
│     Staging Area     │
│     Git Index        │
└──────────┬───────────┘
           │
       git commit
           │
           ▼
┌──────────────────────┐
│   Local Repository   │
│   Commit History     │
└──────────┬───────────┘
           │
        git push
           │
           ▼
┌──────────────────────┐
│  Remote Repository   │
│  GitHub / GitLab     │
└──────────────────────┘
```

| Area | Responsibility |
|---|---|
| Working directory | Actual files you create and modify |
| Staging area | Prepared snapshot for the next commit |
| Local repository | Stores Git objects and commit history |
| Remote repository | Repository hosted on another system |

### Example

You modify three files:

```text
app.py
database.py
README.md
```

But only `app.py` is ready.

You execute:

```bash
git add app.py
git commit -m "Fix application startup"
```

Only the staged version of `app.py` is included in the new commit.

Your other modifications remain in the working directory.

This is why Git has a staging area instead of automatically committing every modified file.

---

## 9. Understanding Git file states

Git files can exist in several states.

```text
New File
   │
   ▼
Untracked
   │
   │ git add
   ▼
Staged
   │
   │ git commit
   ▼
Tracked and Unmodified
   │
   │ Edit file
   ▼
Modified
   │
   │ git add
   ▼
Staged
```

| State | Meaning |
|---|---|
| Untracked | Git is not currently tracking the file |
| Unmodified | Working file matches the relevant committed/index state |
| Modified | Tracked file has unstaged changes |
| Staged | Changes are prepared for the next commit |
| Ignored | Untracked file matches an ignore rule |

A file can have staged and unstaged changes simultaneously.

For example:

```bash
git add app.py
```

Then modify `app.py` again.

The staging area contains the earlier version, while the working directory contains the newer version.

---

# Part 4 — Creating Your First Repository

## 10. Practical Lab — Initialize a Git repository

Create a directory:

```bash
mkdir -p ~/git-training/banking-app
cd ~/git-training/banking-app
```

Initialize Git:

```bash
git init -b main
```

| Component | Meaning |
|---|---|
| `git init` | Initializes a Git repository |
| `-b main` | Specifies the initial branch name |

Check:

```bash
ls -la
```

Expected:

```text
.
..
.git
```

The `.git` directory contains the repository's internal data.

Your working directory and repository are conceptually different:

```text
banking-app/
├── .git/          ← Git repository
├── app.py         ← Working directory file
├── README.md
└── config.yaml
```

Deleting `.git` from an ordinary standalone repository removes its local Git metadata and history but does not normally delete the working files.

---

## 11. Create and track a file

```bash
echo "# Banking Application" > README.md
```

Check status:

```bash
git status
```

Expected:

```text
On branch main

No commits yet

Untracked files:
    README.md
```

Add the file:

```bash
git add README.md
```

Check again:

```bash
git status
```

Expected:

```text
Changes to be committed:
    new file: README.md
```

Create the first commit:

```bash
git commit -m "Initialize banking application"
```

| Component | Purpose |
|---|---|
| `git commit` | Creates a commit from the staged snapshot |
| `-m` | Supplies the commit message |

Verify:

```bash
git log
```

---

## 12. Understanding git add

| Command | Purpose |
|---|---|
| `git add app.py` | Stages a specific file |
| `git add app.py config.yaml` | Stages multiple files |
| `git add .` | Stages eligible changes under the current directory |
| `git add -A` | Stages additions, modifications and deletions across the repository |
| `git add -u` | Stages modifications and deletions of tracked files |
| `git add -p` | Interactively stages selected change hunks |
| `git add -n .` | Previews eligible staging operations |
| `git add -f file` | Forces staging of an ignored file |

### Why use selective staging?

Suppose you modify:

```text
app.py
database.py
debug.log
.env
```

You should not automatically stage everything without checking.

Instead:

```bash
git add app.py database.py
git diff --staged
git commit -m "Update transaction processing"
```

This reduces the risk of committing credentials, logs or unfinished changes.

---

## 13. Understanding git status

```bash
git status
```

Short format:

```bash
git status -sb
```

| Flag | Purpose |
|---|---|
| `-s` | Short status format |
| `-b` | Includes branch information |

Example:

```text
## main
 M app.py
M  database.py
?? debug.log
A  config.yaml
```

Git short status uses two columns.

```text
XY filename

X = Index / staged status
Y = Working directory status
```

| Output | Meaning |
|---|---|
| ` M app.py` | Modified but not staged |
| `M  app.py` | Modified and staged |
| `MM app.py` | Staged and modified again |
| `A  app.py` | New file staged |
| ` D app.py` | Deleted but deletion not staged |
| `D  app.py` | Deletion staged |
| `?? app.py` | Untracked |
| `UU app.py` | Unresolved merge conflict |
| `!! app.py` | Ignored, when ignored files are requested |

---

# Part 5 — How Git Works Internally

## 14. Understanding the `.git` directory

Execute:

```bash
ls -la .git
```

A typical repository contains:

```text
.git/
├── HEAD
├── config
├── description
├── hooks/
├── index
├── info/
├── logs/
├── objects/
└── refs/
    ├── heads/
    ├── remotes/
    └── tags/
```

Some files and directories appear only after relevant Git operations.

| Component | Responsibility |
|---|---|
| `HEAD` | Identifies the currently checked-out reference or commit |
| `config` | Repository-specific configuration |
| `index` | Staging area metadata |
| `objects/` | Git object database |
| `refs/heads/` | Local branch references |
| `refs/remotes/` | Remote-tracking references |
| `refs/tags/` | Tag references |
| `logs/` | Reflog history |
| `hooks/` | Local Git event scripts |
| `info/` | Additional repository metadata |
| `packed-refs` | Packed reference storage, when present |

Git can use different reference storage formats, so not every reference necessarily appears as an individual file.

Use Git commands rather than manually modifying internal files.

---

## 15. Does Git store differences or complete files?

Conceptually, Git stores **snapshots**.

Other version control systems may be explained using a difference-based model.

```text
Difference-based model

Version 1
   + Changes A
   + Changes B
   + Changes C
```

Git's conceptual model:

```text
Commit 1          Commit 2          Commit 3
────────          ────────          ────────
app.py v1         app.py v2         app.py v2
config v1         config v1         config v2
README v1         README v1         README v1
```

If a file has not changed, Git can reference the same existing content object rather than storing another identical object.

Internally, Git also uses compression and delta compression in packfiles to improve storage efficiency.

Therefore:

**Git represents history as snapshots, while its storage engine can use compression and deltas.**

---

## 16. Git objects

Git primarily uses four object types.

| Object | Responsibility |
|---|---|
| Blob | Stores file content |
| Tree | Represents directory entries and references |
| Commit | Represents a snapshot and its history metadata |
| Tag | Annotated tag metadata and target reference |

### Blob object

A blob contains file content.

```text
Blob
└── print("Hello Banking")
```

The blob does not normally store the filename.

### Tree object

A tree connects filenames with blobs or other trees.

```text
Tree
├── app.py       → Blob A
├── README.md    → Blob B
└── config/      → Tree C
```

### Commit object

```text
Commit
├── Root tree reference
├── Parent commit reference(s)
├── Author
├── Committer
├── Timestamps
└── Commit message
```

### Complete architecture

```text
Commit C2
├── Parent → Commit C1
└── Tree
    ├── app.py → Blob A
    ├── README.md → Blob B
    └── config/
        └── database.yaml → Blob C
```

---

## 17. Understanding Git hashes

Git identifies objects using content-derived hashes.

Traditional Git repositories use SHA-1 object identifiers, which are represented using 40 hexadecimal characters. Git also supports SHA-256 repositories, though compatibility with hosting platforms and other tools must be checked.

Example abbreviated commit identifier:

```text
a7b3c91
```

A commit hash depends on the commit object's contents, including:

- Tree reference.
- Parent references.
- Author and committer information.
- Timestamps.
- Commit message.

Changing the commit message can create a different commit hash even if the application files remain unchanged.

### Practical demonstration

```bash
printf 'Hello Git\n' > message.txt
git hash-object message.txt
```

Modify the file:

```bash
printf 'Hello DevOps\n' > message.txt
git hash-object message.txt
```

The resulting object identifier changes.

`git hash-object` calculates the Git object identifier. It does not write the object unless requested with `-w`.

---

## 18. Inspect Git objects

View the current commit identifier:

```bash
git rev-parse HEAD
```

Inspect its object type:

```bash
git cat-file -t HEAD
```

Expected:

```text
commit
```

Display commit object contents:

```bash
git cat-file -p HEAD
```

Illustrative output:

```text
tree 8f21c2...
author Sahil <your-email@example.com> ...
committer Sahil <your-email@example.com> ...

Initialize banking application
```

Inspect the root tree:

```bash
git ls-tree HEAD
```

Example:

```text
100644 blob a7b32c... README.md
```

| Command | Purpose |
|---|---|
| `git rev-parse HEAD` | Resolves HEAD to an object identifier |
| `git cat-file -t` | Displays object type |
| `git cat-file -p` | Displays object contents |
| `git cat-file -s` | Displays object size |
| `git ls-tree HEAD` | Lists committed tree entries |
| `git count-objects -vH` | Displays object storage statistics |

These are particularly useful when learning how Git works internally.

---

## 19. How Git stores Linux file permissions

Git does not preserve the complete Linux permission model.

Common Git file modes include:

| Git mode | Meaning |
|---|---|
| `100644` | Regular non-executable file |
| `100755` | Regular executable file |
| `120000` | Symbolic link |
| `160000` | Git submodule reference |
| `040000` | Tree/directory object |

Git generally does not preserve:

- Linux owner UID.
- Group GID.
- Complete `chmod` permission combinations.
- ACLs.
- SUID and SGID permissions.
- SELinux labels.

### Practical example

```bash
echo '#!/usr/bin/env bash' > deploy.sh
echo 'echo "Deploying application"' >> deploy.sh

git add deploy.sh
git commit -m "Add deployment script"
```

Make the script executable:

```bash
chmod +x deploy.sh
git diff
```

Example:

```text
old mode 100644
new mode 100755
```

Commit the change:

```bash
git add deploy.sh
git commit -m "Make deployment script executable"
```

On Windows, where executable permission detection may behave differently, you can explicitly update the index:

```bash
git update-index --chmod=+x deploy.sh
```

### DevOps implication

If a configuration file must have permission `600` in production, configure it during deployment using Ansible, shell scripting or another configuration management mechanism.

Do not assume Git will preserve that permission.

---

# Part 6 — Commit History and Comparing Changes

## 20. Understanding git log

```bash
git log
```

Example:

```text
commit a7b3c91...
Author: Sahil
Date: ...

    Add deployment script
```

### Useful flags

| Command | Purpose |
|---|---|
| `git log --oneline` | Compact commit history |
| `git log -5` | Last five commits |
| `git log --graph` | Visualizes commit relationships |
| `git log --all` | Includes all relevant references |
| `git log --decorate` | Displays branch and tag names |
| `git log -p` | Includes commit patches |
| `git log --stat` | Shows change statistics |
| `git log --author="Sahil"` | Filters by author |
| `git log --since="7 days ago"` | Filters by date |
| `git log -- app.py` | History affecting a particular path |
| `git log --follow -- app.py` | Follows history across detected renames |

Recommended command:

```bash
git log --oneline --graph --decorate --all
```

Example:

```text
* a7b3c91 (HEAD -> main) Add deployment script
* b2f19c4 Update database configuration
* d6e81a2 Initialize application
```

---

## 21. Understanding git diff

Suppose the committed file contains:

```python
timeout = 10
```

You change it to:

```python
timeout = 30
```

Execute:

```bash
git diff
```

Example:

```diff
-timeout = 10
+timeout = 30
```

### Different types of comparison

```text
Working Directory
       │
       │ git diff
       ▼
Staging Area
       │
       │ git diff --staged
       ▼
Latest Commit (HEAD)
```

| Command | Comparison |
|---|---|
| `git diff` | Working directory vs staging area |
| `git diff --staged` | Staging area vs HEAD |
| `git diff --cached` | Same as `--staged` |
| `git diff HEAD` | Tracked working state vs HEAD |
| `git diff main feature` | Snapshots at two references |
| `git diff main...feature` | Merge base vs feature tip |
| `git diff --stat` | Change statistics |
| `git diff --name-only` | Changed filenames |
| `git diff --name-status` | Filenames and change types |
| `git diff --check` | Certain whitespace errors and conflict markers |

Untracked files are not included in ordinary `git diff` output.

### Real-world use

Before committing Terraform changes:

```bash
git diff
git add infrastructure/
git diff --staged
git commit -m "Update EC2 infrastructure"
```

Reviewing the staged changes helps ensure that only intended infrastructure modifications are committed.

---

## 22. Understanding git show and git blame

Display a specific commit:

```bash
git show HEAD
```

Display an earlier commit:

```bash
git show COMMIT_ID
```

Display a file from a previous commit:

```bash
git show HEAD~1:README.md
```

### Git blame

```bash
git blame app.py
```

Illustrative output:

```text
a7b3c91 (Sahil 2026-12-15) timeout = 30
b2f19c4 (Alice 2026-12-14) retries = 3
```

This identifies the commits associated with the current lines of a file.

| Flag | Purpose |
|---|---|
| `-L 10,20` | Examines lines 10 through 20 |
| `-w` | Ignores whitespace differences |
| `-C` | Helps detect lines moved or copied from other files |

Example:

```bash
git blame -L 10,20 app.py
```

Git blame should be used to understand the history and reasoning behind changes, not to assign personal blame during incidents.

---

# Part 7 — Branches and HEAD

## 23. What is a branch?

Imagine the production banking application is working correctly.

You want to develop a new payment feature without affecting production code.

```text
main

C1 ─── C2 ─── C3
                \
                 C4 ─── C5
                 feature/payment
```

The feature branch allows development to continue independently.

A Git branch is fundamentally a movable reference to a commit.

Creating a branch does not immediately create another physical copy of every project file.

---

## 24. Understanding HEAD

`HEAD` identifies your current checked-out branch or commit.

```text
HEAD
  │
  ▼
main
  │
  ▼
Commit C3
```

Inspect:

```bash
cat .git/HEAD
```

Typical output:

```text
ref: refs/heads/main
```

Safer Git command:

```bash
git symbolic-ref --short HEAD
```

When you create a new commit:

```text
Before:

HEAD → main → C3

After:

HEAD → main → C4
              │
              └── Parent C3
```

The branch reference moves to the new commit.

---

## 25. Branch management commands

Create a branch:

```bash
git branch feature/payment
```

Switch to it:

```bash
git switch feature/payment
```

Create and switch in one command:

```bash
git switch -c feature/payment
```

### Common branch commands

| Command | Purpose |
|---|---|
| `git branch` | Lists local branches |
| `git branch -a` | Lists local and remote-tracking branches |
| `git branch -r` | Lists remote-tracking branches |
| `git branch -v` | Displays branch tips |
| `git branch -vv` | Displays additional upstream information |
| `git branch -d feature` | Deletes a branch subject to merged-history checks |
| `git branch -D feature` | Force-deletes a local branch |
| `git branch -m old new` | Renames a branch |
| `git branch --merged` | Lists branches merged into the selected commit |
| `git branch --no-merged` | Lists branches not merged |
| `git switch main` | Switches to main |
| `git switch -` | Switches to previous branch |

### Modern vs traditional commands

| Traditional | More focused modern command |
|---|---|
| `git checkout main` | `git switch main` |
| `git checkout -b feature` | `git switch -c feature` |
| `git checkout -- app.py` | `git restore app.py` |

`git checkout` remains supported, but `switch` and `restore` make the intended operation clearer.

---

## 26. Practical Lab — Feature branch

Create a branch:

```bash
git switch -c feature/payment
```

Create a Python file:

```bash
cat > payment.py <<'EOF'
def process_payment():
    print("Payment processing started")


process_payment()
EOF
```

Commit:

```bash
git add payment.py
git commit -m "Add payment processing feature"
```

Check:

```bash
ls
```

Switch to main:

```bash
git switch main
ls
```

The committed `payment.py` file is not present in `main` because it belongs to the feature branch's snapshot.

Switch back:

```bash
git switch feature/payment
ls
```

The file becomes available again.

Git updates the working directory to match the selected branch, subject to preserving or protecting local changes.

---

## 27. Detached HEAD

Normally:

```text
HEAD → Branch → Commit
```

In detached HEAD state:

```text
HEAD → Commit
```

For example:

```bash
git switch --detach HEAD~1
```

This checks out a previous commit directly.

Useful scenarios include:

| Scenario | Benefit |
|---|---|
| Production troubleshooting | Inspect an earlier application version |
| Testing | Reproduce historical behaviour |
| Security investigation | Examine previous configuration |
| Build systems | Build a specific immutable commit |

If you make changes and commit while detached, no normal branch automatically follows those new commits.

Preserve the work by creating a branch:

```bash
git switch -c investigation/previous-version
```

Return to main:

```bash
git switch main
```

---

# Part 8 — Merging, Rebasing and Conflicts

## 28. What is merging?

Merging integrates changes from different lines of development.

```text
Before:

main       C1 ─── C2
                   \
feature             C3 ─── C4
```

Execute:

```bash
git switch main
git merge feature/payment
```

Git integrates the feature into the current branch.

There are several possible outcomes.

---

## 29. Fast-forward merge

Suppose `main` has not received new commits since the feature branch was created.

```text
Before:

main       C1 ─── C2
                   \
feature             C3 ─── C4
```

After:

```text
C1 ─── C2 ─── C3 ─── C4
                       ↑
                 main, feature
```

Git simply moves the `main` reference forward.

No merge commit is required.

Force Git to allow only fast-forward integration:

```bash
git merge --ff-only feature/payment
```

This fails if a fast-forward merge is not possible.

---

## 30. Three-way merge

Suppose two developers work independently.

```text
                 C3 ─── C4    main
                /
C1 ─── C2
                \
                 C5 ─── C6    feature
```

Git considers three snapshots:

| Snapshot | Meaning |
|---|---|
| Base | Common ancestor |
| Ours | Current branch |
| Theirs | Branch being merged |

After merging:

```text
                 C3 ─── C4 ─── C7    main
                /              /
C1 ─── C2                      /
                \             /
                 C5 ─── C6 ──┘
```

`C7` is a merge commit with two parents.

Modern Git normally uses the `ort` merge strategy for ordinary two-head merges.

### Merge flags

| Flag | Purpose |
|---|---|
| `--ff-only` | Allows only fast-forward merge |
| `--no-ff` | Creates a merge commit even when fast-forward is possible |
| `--no-commit` | Stops before creating a merge commit, when applicable |
| `--abort` | Attempts to cancel an in-progress merge |
| `--squash` | Prepares combined changes without recording normal merge ancestry |

---

## 31. What is a merge conflict?

A conflict occurs when Git cannot automatically reconcile changes.

For example, two developers modify the same configuration.

Developer A:

```yaml
timeout: 30
```

Developer B:

```yaml
timeout: 60
```

Git cannot know which value is correct.

It may produce:

```text
<<<<<<< HEAD
timeout: 30
=======
timeout: 60
>>>>>>> feature/timeout
```

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Beginning of current branch content |
| `=======` | Separator |
| `>>>>>>> feature/timeout` | End of incoming branch content |

You must determine the intended final configuration.

---

## 32. Practical Lab — Create and resolve a merge conflict

Use a separate repository.

```bash
mkdir -p ~/git-training/conflict-lab
cd ~/git-training/conflict-lab

git init -b main

echo "timeout: 10" > config.yaml

git add config.yaml
git commit -m "Add default timeout"
```

Create a feature branch:

```bash
git switch -c feature/timeout

echo "timeout: 60" > config.yaml

git add config.yaml
git commit -m "Increase timeout to 60 seconds"
```

Switch to main and make a conflicting change:

```bash
git switch main

echo "timeout: 30" > config.yaml

git add config.yaml
git commit -m "Increase timeout to 30 seconds"
```

Merge:

```bash
git merge feature/timeout
```

Expected:

```text
CONFLICT (content): Merge conflict in config.yaml
Automatic merge failed
```

Inspect:

```bash
git status
cat config.yaml
```

Resolve the conflict by selecting the agreed value:

```bash
echo "timeout: 45" > config.yaml
```

Stage and complete:

```bash
git add config.yaml
git commit -m "Resolve timeout configuration conflict"
```

Verify:

```bash
git log --oneline --graph --all
```

### Cancel an unresolved merge

Instead of resolving it, you could have used:

```bash
git merge --abort
```

This attempts to restore the pre-merge state. Starting merges with a clean working directory makes recovery more predictable.

---

## 33. Understanding Git rebase

Rebase reapplies commits onto another base commit.

Before:

```text
                 C3 ─── C4    main
                /
C1 ─── C2
                \
                 C5 ─── C6    feature
```

Execute:

```bash
git switch feature
git rebase main
```

After:

```text
C1 ─── C2 ─── C3 ─── C4 ─── C5' ─── C6'
                       ↑              ↑
                      main          feature
```

Git reapplies the feature changes on top of the latest main branch.

`C5'` and `C6'` are new commits with new identifiers because their parent history has changed.

### Rebase conflict management

```bash
git status
```

Resolve conflicting files, then:

```bash
git add config.yaml
git rebase --continue
```

Cancel:

```bash
git rebase --abort
```

Skip a problematic commit only when you deliberately intend to omit its changes:

```bash
git rebase --skip
```

---

## 34. Merge vs rebase vs squash

| Feature | Merge | Rebase | Squash merge |
|---|---|---|---|
| Preserves original feature commits | Yes | Creates replacement commits | Not in target branch history |
| Rewrites existing feature commit IDs | No | Yes | Creates a new combined commit |
| History | Can show branching | More linear | Compact |
| Merge commit | Sometimes | Normally no | No normal merge ancestry |
| Conflict resolution | During merge | Potentially for each replayed commit | During integration |
| Shared branch safety | Generally safer | Requires coordination | Generally safe for target branch |
| Best use | Integrating shared development | Updating private feature branches | Combining small feature commits |

### Recommended enterprise workflow

Use rebase on your own unpublished feature branch when you want to incorporate recent changes.

Use the repository's approved pull request merge strategy when integrating into protected branches.

Avoid rebasing a shared branch that other developers are actively using unless everyone coordinates the history rewrite.

---

## 35. Interactive rebase

Interactive rebase allows you to reorganize recent commits.

```bash
git rebase -i HEAD~3
```

Example editor contents:

```text
pick a123456 Add payment functionality
pick b123456 Fix typo
pick c123456 Fix another typo
```

Change to:

```text
pick a123456 Add payment functionality
fixup b123456 Fix typo
fixup c123456 Fix another typo
```

The three commits can become one combined commit.

| Action | Purpose |
|---|---|
| `pick` | Retains commit |
| `reword` | Changes commit message |
| `edit` | Stops to allow commit modification |
| `squash` | Combines commit and allows message editing |
| `fixup` | Combines commit, normally discarding its message |
| `drop` | Removes commit from rewritten history |

This is useful for cleaning up private development history before opening a pull request.

It is not appropriate to rewrite protected production history casually.

---

# Part 9 — Remote Repositories and Network Communication

## 36. What is a remote repository?

A remote repository is another Git repository that your local repository communicates with.

```text
Developer Laptop
┌──────────────────┐
│ Working files    │
│ Staging area     │
│ Local repository │
└────────┬─────────┘
         │
    HTTPS / SSH
         │
         ▼
Git Hosting Server
┌──────────────────┐
│ Remote Git repo  │
│ Access control   │
│ Repository data  │
└──────────────────┘
```

The remote repository is not normally executing your application.

It stores Git objects, references and related repository data.

A CI/CD system may separately build or deploy the application when repository events occur.

---

## 37. Understanding origin

When you clone a repository, Git normally creates a remote named `origin`.

```bash
git remote -v
```

Example:

```text
origin  git@github.com:organization/banking-app.git (fetch)
origin  git@github.com:organization/banking-app.git (push)
```

`origin` is just a conventional remote name.

It is not a reserved server or special Git protocol.

You can configure multiple remotes.

```text
Local Repository
├── origin   → Your repository
├── upstream → Original project
└── backup   → Another Git repository
```

### Remote commands

| Command | Purpose |
|---|---|
| `git remote` | Lists remote names |
| `git remote -v` | Displays remote URLs |
| `git remote add origin URL` | Adds a remote |
| `git remote remove origin` | Removes remote configuration |
| `git remote rename old new` | Renames a remote |
| `git remote set-url origin URL` | Changes remote URL |
| `git remote show origin` | Displays remote information |
| `git remote prune origin` | Removes stale remote-tracking references |

Removing a remote from local configuration does not delete the repository on the remote server.

---

## 38. How Git communicates with a server

Git supports several transport mechanisms.

| Protocol | Common port | Authentication | Typical use |
|---|---:|---|---|
| HTTPS | 443 | Token or credential helper | General Git hosting |
| SSH | 22 | SSH keys | Developers and automation |
| Git protocol | 9418 | Normally unauthenticated | Public read-only distribution |
| Local filesystem | None | OS permissions | Local repositories and backups |

HTTPS and SSH are the most common secure choices.

### HTTPS communication

```text
Git Client
    │
    ├── DNS resolution
    ├── TCP connection to port 443
    ├── TLS encryption
    ├── Authentication when required
    ├── Reference negotiation
    └── Git object transfer
             │
             ▼
        Git Server
```

### SSH communication

```text
Git Client
    │
    ├── DNS resolution
    ├── TCP connection to port 22
    ├── Server host-key verification
    ├── SSH key authentication
    ├── Git protocol communication
    └── Git object transfer
             │
             ▼
        Git Server
```

Git can transfer compressed packs containing the objects required by the receiving repository.

It does not necessarily upload every file again on each push.

---

## 39. What happens internally during git push?

Suppose your local branch contains:

```text
Local main:   C1 ─── C2 ─── C3
Remote main:  C1 ─── C2
```

Execute:

```bash
git push origin main
```

Conceptually:

```text
1. Git connects to remote server.
2. Authentication and authorization are evaluated.
3. Git determines relevant remote references.
4. Required Git objects are prepared and transferred.
5. Server validates objects and requested reference updates.
6. Repository policies and hooks are evaluated.
7. Remote branch reference is updated if accepted.
```

Result:

```text
Local main:   C1 ─── C2 ─── C3
Remote main:  C1 ─── C2 ─── C3
```

Git servers commonly use these internal services:

| Service | Purpose |
|---|---|
| `git-upload-pack` | Serves objects for clone and fetch |
| `git-receive-pack` | Receives pushed objects and reference updates |
| `git-upload-archive` | Serves archive requests where supported |

These services are normally invoked automatically through the Git transport.

---

## 40. Understanding git clone

```bash
git clone git@github.com:ORGANIZATION/REPOSITORY.git
```

A normal clone generally performs:

```text
1. Creates a local repository.
2. Configures the origin remote.
3. Fetches Git objects and relevant references.
4. Creates an initial local branch.
5. Checks out the selected branch into the working directory.
```

### Common clone flags

| Flag | Purpose |
|---|---|
| `--branch main` | Selects initial branch |
| `--single-branch` | Limits fetched branch history |
| `--depth 1` | Creates a shallow clone |
| `--filter=blob:none` | Requests a partial clone without initial blob contents |
| `--recurse-submodules` | Initializes and clones submodules |
| `--bare` | Creates repository without ordinary working directory |
| `--mirror` | Creates a mirror with broad reference mapping |

### CI/CD example

```bash
git clone --depth 1 --branch main REPOSITORY_URL
```

This can reduce download time and storage consumption.

However, shallow clones may cause problems for release automation, historical analysis, merge-base operations or tools requiring full history.

Convert a shallow repository to a complete one where supported:

```bash
git fetch --unshallow
```

---

## 41. Local branches vs remote-tracking branches

Suppose you have:

```text
main
origin/main
```

These are different references.

| Reference | Meaning |
|---|---|
| `main` | Local branch |
| `origin/main` | Local record of the remote main branch |
| Remote `main` | Actual branch on the server |

```text
Local Computer

main         → C3
origin/main  → C2

Remote Server

main         → C4
```

Your `origin/main` may be outdated until you communicate with the remote.

Execute:

```bash
git fetch origin
```

Result:

```text
Local Computer

main         → C3
origin/main  → C4

Remote Server

main         → C4
```

Your local branch has not automatically been merged with the remote changes.

---

## 42. Understanding git fetch

```bash
git fetch origin
```

Fetch downloads relevant objects and updates remote-tracking references without automatically integrating them into your current branch.

```text
Remote Repository
        │
        │ git fetch
        ▼
Remote-tracking references
        │
        │ No automatic merge
        ▼
Current local branch remains unchanged
```

| Command | Purpose |
|---|---|
| `git fetch origin` | Fetches configured references from origin |
| `git fetch --all` | Fetches configured remotes |
| `git fetch --prune` | Removes stale remote-tracking references |
| `git fetch --tags` | Fetches tags |
| `git fetch --dry-run` | Previews fetch operations |

### Real-world use

Before incorporating someone else's changes:

```bash
git fetch origin
git log HEAD..origin/main --oneline
git diff HEAD origin/main
```

This lets you inspect incoming changes before integrating them.

---

## 43. Understanding git pull

```bash
git pull origin main
```

Conceptually:

```text
git pull
    │
    ├── git fetch
    │
    └── Integrate fetched changes
         ├── Merge
         ├── Rebase
         └── Fast-forward only
```

The integration behaviour depends on options and configuration.

### Common commands

```bash
git pull --ff-only
```

Allows only fast-forward updates.

```bash
git pull --rebase
```

Fetches changes and rebases local commits as appropriate.

```bash
git pull --no-rebase
```

Requests merge-based integration.

### Fetch vs pull vs push

| Command | Direction | Downloads objects | Changes current branch |
|---|---|---|---|
| `git fetch` | Remote → Local | Yes | Not normally |
| `git pull` | Remote → Local | Yes | Usually integrates changes |
| `git push` | Local → Remote | Not its primary purpose | Updates remote references if accepted |

For production troubleshooting and careful code review, `git fetch` followed by inspection is often preferable to immediately running `git pull`.

---

## 44. Understanding upstream tracking

When you execute:

```bash
git push -u origin main
```

The `-u` flag establishes upstream tracking information after a successful or up-to-date push.

```text
Local main
    │
    └── Upstream: origin/main
```

Afterward, ordinary commands can often be simplified:

```bash
git push
git pull
```

Check tracking:

```bash
git branch -vv
```

Configure manually:

```bash
git branch --set-upstream-to=origin/main main
```

### Understanding ahead and behind

```text
Your branch is ahead of 'origin/main' by 2 commits.
```

You have two commits not reachable from the recorded upstream tip.

```text
Your branch is behind 'origin/main' by 3 commits.
```

The recorded upstream contains three commits not reachable from your branch.

```text
Your branch and 'origin/main' have diverged.
```

Both branches contain independent commits.

These comparisons use your locally recorded upstream information, which may be stale until fetched.

---

# Part 10 — Git Authentication and Permissions

## 45. Authentication vs authorization

These are different concepts.

```text
Authentication
    └── Who are you?

Authorization
    └── What are you allowed to do?
```

Example:

Alice successfully authenticates with GitHub.

However, she may have only read access to the banking repository.

```text
git clone  → Allowed
git fetch  → Allowed
git push   → Denied
```

Authentication succeeded, but authorization prevented the write operation.

---

## 46. HTTPS authentication

Public repositories can generally be cloned without authentication.

Private repositories require appropriate credentials.

GitHub does not support normal account passwords for Git HTTPS authentication.

Common alternatives include:

| Method | Use case |
|---|---|
| Personal access token | User-based HTTPS authentication |
| Git Credential Manager | Secure interactive credential management |
| GitHub CLI authentication | Developer convenience |
| GitHub App installation token | Scoped application automation |
| CI workflow token | Workflow-specific operations |

A fine-grained personal access token can be restricted to selected repositories and permissions.

Avoid embedding tokens in repository URLs or scripts because they may appear in shell history, logs or configuration files.

### Check credential helper

```bash
git config --show-origin --get-all credential.helper
```

Git Credential Manager or an operating-system-backed credential helper is generally preferable to storing credentials in plaintext.

Be careful with:

```bash
git config --global credential.helper store
```

This helper can store credentials unencrypted on disk.

---

## 47. SSH authentication

SSH authentication uses a key pair.

```text
Developer Computer
├── Private key
└── Public key

GitHub
└── Registered public key
```

The private key remains with the developer.

The public key is registered with the Git hosting platform.

### Generate an SSH key

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

| Flag | Purpose |
|---|---|
| `-t ed25519` | Specifies key algorithm |
| `-C` | Adds a descriptive comment |

Use a strong passphrase where appropriate.

Default files:

```text
~/.ssh/id_ed25519       ← Private key
~/.ssh/id_ed25519.pub   ← Public key
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to your GitHub account's SSH key settings.

Never upload the private key to GitHub or commit it to a repository.

---

## 48. SSH file permissions

SSH relies on secure file permissions.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

| File | Permission | Reason |
|---|---|---|
| `.ssh` directory | `700` | Restricts directory access |
| Private key | `600` | Prevents access by other ordinary users |
| Public key | `644` | Public information |
| SSH configuration | `600` | Restricts modification and reading |

Start an SSH agent:

```bash
eval "$(ssh-agent -s)"
```

Add the key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Check loaded identities:

```bash
ssh-add -l
```

Test authentication:

```bash
ssh -T git@github.com
```

On the first connection, verify the server's host-key fingerprint against GitHub's published fingerprints before accepting it.

GitHub normally confirms successful authentication while stating that it does not provide shell access.

### Why is the username `git`?

```bash
ssh -T git@github.com
```

The SSH transport account is `git`.

GitHub identifies the actual user based on the registered SSH key.

You do not normally replace `git` with your personal GitHub username.

---

## 49. Repository roles and permissions

Git itself does not provide a universal repository user management system comparable to Linux users or Oracle Database users.

Authorization is generally implemented by the hosting platform or server configuration.

GitHub organization repositories commonly support roles such as:

| Role | Typical responsibility |
|---|---|
| Read | View and clone repository |
| Triage | Manage issues and pull requests without ordinary code write access |
| Write | Contribute code |
| Maintain | Manage repository operations without full administrative access |
| Admin | Manage repository settings and access |

Actual operations also depend on organization policies, repository rules and custom roles.

### Banking application example

| Team | Access model |
|---|---|
| Developers | Write access to feature branches |
| SRE team | Infrastructure repository access |
| Security team | Security review and approval |
| Database team | Database migration repository access |
| Release managers | Controlled release and deployment approval |
| Auditors | Read-only access |
| CI/CD system | Minimum required automation permissions |

A developer with write access may still be prohibited from pushing directly to `main`.

---

## 50. Branch protection and repository rulesets

Production branches should generally be protected.

```text
Developer
    │
    ▼
Feature branch
    │
    ▼
Pull request
    │
    ├── Code review
    ├── Unit tests
    ├── Security scanning
    ├── Infrastructure validation
    └── Required approvals
    │
    ▼
Protected main branch
```

Common protections include:

| Protection | Purpose |
|---|---|
| Require pull request | Prevent uncontrolled direct changes |
| Required reviewers | Enforce code review |
| Required status checks | Ensure CI validations pass |
| Restrict force pushes | Protect commit history |
| Restrict branch deletion | Protect important references |
| Require signed commits | Improve commit verification |
| CODEOWNERS review | Require designated team approval when configured |
| Require linear history | Restrict allowed integration history |

### CODEOWNERS example

Create:

```text
.github/CODEOWNERS
```

Contents:

```text
/infrastructure/  @organization/sre-team
/database/        @organization/database-team
/security/        @organization/security-team
/.github/         @organization/devops-team
```

When combined with appropriate repository rules, this helps enforce ownership-based review.

CODEOWNERS alone is not a filesystem or repository access-control mechanism.

---

# Part 11 — Creating Your Own Git Server

## 51. What is a bare repository?

A normal repository contains:

```text
banking-app/
├── .git/
├── app.py
└── README.md
```

A bare repository contains repository data directly, without an ordinary checked-out working directory.

```text
banking-app.git/
├── HEAD
├── config
├── objects/
├── refs/
└── hooks/
```

Bare repositories are commonly used as central Git repositories.

Developers push and fetch from them rather than editing application files directly on the server.

---

## 52. Practical Lab — Create a local Git server

This lab simulates a remote repository without GitHub.

Create a bare repository:

```bash
mkdir -p ~/git-training/server

git init --bare --initial-branch=main \
    ~/git-training/server/banking-app.git
```

Create Developer A's repository:

```bash
mkdir -p ~/git-training/developer-a

cd ~/git-training/developer-a

git clone ~/git-training/server/banking-app.git

cd banking-app
```

An empty repository warning is expected.

Create application code:

```bash
echo "# Banking Application" > README.md

git add README.md
git commit -m "Initialize application"

git push -u origin main
```

Create Developer B's repository:

```bash
mkdir -p ~/git-training/developer-b

cd ~/git-training/developer-b

git clone ~/git-training/server/banking-app.git

cd banking-app
```

Verify:

```bash
cat README.md
git log --oneline
```

### Architecture

```text
Developer A
~/git-training/developer-a/banking-app
           │
           │ Push / Fetch
           ▼
Bare Repository
~/git-training/server/banking-app.git
           ▲
           │ Push / Fetch
           │
Developer B
~/git-training/developer-b/banking-app
```

This demonstrates the underlying repository model used by hosted Git services.

---

## 53. Hosting a Git repository on EC2 using SSH

For a real network-based Git server:

```text
Developer Laptop
        │
        │ SSH :22
        ▼
Ubuntu EC2 Git Server
        │
        ▼
/srv/git/banking-app.git
```

Install Git and SSH server if needed:

```bash
sudo apt update
sudo apt install -y git openssh-server
```

Create a dedicated Git service account:

```bash
sudo adduser --disabled-password --gecos "" git
```

Create repository storage:

```bash
sudo install -d -o git -g git -m 750 /srv/git
```

Initialize a bare repository:

```bash
sudo -u git git init --bare --initial-branch=main \
    /srv/git/banking-app.git
```

Configure authorized SSH public keys for the Git account and use a restricted Git shell:

```bash
command -v git-shell
```

If the returned path is `/usr/bin/git-shell`:

```bash
sudo usermod -s /usr/bin/git-shell git
```

An authorized client can then use:

```bash
git clone git@SERVER_PRIVATE_IP:/srv/git/banking-app.git
```

### How permissions work here

```text
SSH public key
      │
      ▼
Linux git service account
      │
      ▼
Linux filesystem permissions
      │
      ▼
Bare Git repository
```

This is a simplified single-account Git server demonstration.

Anyone authenticated as that shared account may have access to repositories available to it. For enterprise use, a platform such as GitLab, Gitea or Forgejo provides better per-user authorization, auditing and repository management.

---

# Part 12 — Ignoring Files and Protecting Secrets

## 54. Understanding `.gitignore`

Not every file belongs in a Git repository.

Examples:

```text
.env
application.log
private-key.pem
node_modules/
.venv/
terraform.tfstate
```

Create:

```bash
nano .gitignore
```

Example:

```gitignore
# Environment and credentials
.env
.env.*
!.env.example
*.pem
*.key

# Application logs
*.log
logs/

# Python
__pycache__/
*.pyc
.venv/

# Node.js
node_modules/

# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
*.tfvars
!example.tfvars

# Operating system files
.DS_Store
Thumbs.db
```

### Understanding patterns

| Pattern | Meaning |
|---|---|
| `*.log` | Matches filenames ending in `.log` |
| `logs/` | Matches directories named logs |
| `/config.yaml` | Matches config.yaml at the ignore file's root level |
| `!example.tfvars` | Negates a matching ignore rule where applicable |
| `**/temp/` | Matches temp directories at different levels |
| `# comment` | Comment |

For Terraform, the `.terraform.lock.hcl` dependency lock file should normally be committed for root configurations.

Do not confuse it with the `.terraform/` working directory.

---

## 55. Why `.gitignore` sometimes does not work

Suppose you already committed:

```text
.env
```

Then add `.env` to `.gitignore`.

Git continues tracking it.

Why?

`.gitignore` primarily affects untracked files. It does not automatically remove existing tracked files.

Stop tracking while preserving the local file:

```bash
git rm --cached .env
```

Commit:

```bash
git add .gitignore
git commit -m "Stop tracking local environment configuration"
```

### Verify ignore rules

```bash
git check-ignore -v .env
```

List ignored files:

```bash
git status --ignored
```

List tracked files:

```bash
git ls-files
```

**Important:** Removing a secret from the latest commit does not remove it from earlier commits.

---

## 56. What if credentials are committed accidentally?

Suppose a developer commits an AWS access key.

```text
Commit C1 → Commit C2 → Commit C3
               │
               └── AWS credentials
```

Even if the developer deletes the credentials in C3, they may remain accessible through C2.

### Correct incident response

| Step | Action |
|---|---|
| 1 | Revoke or rotate the exposed credential immediately |
| 2 | Investigate possible unauthorized use |
| 3 | Remove the secret from current files |
| 4 | Coordinate repository history cleanup |
| 5 | Review forks, clones, caches and CI artifacts |
| 6 | Implement secret scanning and prevention |

Tools such as `git-filter-repo` can help remove sensitive files from history.

Illustrative command:

```bash
git filter-repo --path .env --invert-paths
```

This rewrites history and requires careful coordination, backups, appropriate tooling and updated remote references.

It does not revoke the exposed credential or guarantee that every external copy has been removed.

### Better secret management

| Technology | Purpose |
|---|---|
| AWS Secrets Manager | Managed application secrets |
| AWS Systems Manager Parameter Store | Configuration and secure parameters |
| Azure Key Vault | Keys and secrets |
| HashiCorp Vault | Centralized secrets management |
| GitHub Actions secrets | CI/CD secrets |
| Gitleaks | Secret detection |
| TruffleHog | Secret discovery |

For AWS CI/CD authentication, short-lived credentials obtained through OIDC federation are generally preferable to permanent AWS access keys.

---

# Part 13 — Undoing Changes and Recovering Files

## 57. Understanding Git undo operations

Different commands affect different Git areas.

| Command | Working directory | Staging area | Commit history |
|---|---|---|---|
| `git restore FILE` | Changes | No | No |
| `git restore --staged FILE` | No | Changes | No |
| `git reset --soft` | No | No | Moves branch/HEAD |
| `git reset --mixed` | No | Changes | Moves branch/HEAD |
| `git reset --hard` | Changes | Changes | Moves branch/HEAD |
| `git revert` | Applies inverse changes | Updates as needed | Creates new commit |
| `git clean` | Removes untracked files | No | No |
| `git commit --amend` | Normally no | Uses staged state | Replaces latest commit |

Understanding these differences is essential before using destructive Git commands.

---

## 58. Undo unstaged modifications

Suppose you modify a tracked file incorrectly.

```bash
git diff app.py
```

Restore it from the staging area:

```bash
git restore app.py
```

This discards unstaged modifications to the file.

Restore explicitly from the latest commit:

```bash
git restore --source=HEAD -- app.py
```

The `--` separates options and references from the file path.

---

## 59. Unstage a file

Suppose you accidentally stage:

```bash
git add config.yaml
```

Undo staging:

```bash
git restore --staged config.yaml
```

The working file remains unchanged.

```text
Before:

Working Directory → Staged

After:

Working Directory → Modified but unstaged
```

This is useful when a file should not be included in the next commit.

---

## 60. Understanding git reset

Suppose:

```text
C1 ─── C2 ─── C3
                ↑
              HEAD
```

You want to move back to C2.

### Soft reset

```bash
git reset --soft HEAD~1
```

```text
HEAD moves to C2
Staging area remains unchanged
Working files remain unchanged
```

Useful for reorganizing unpublished commits.

### Mixed reset

```bash
git reset --mixed HEAD~1
```

```text
HEAD moves to C2
Staging area resets to C2
Working files remain unchanged
```

This is the default reset mode.

### Hard reset

```bash
git reset --hard HEAD~1
```

```text
HEAD moves to C2
Staging area resets to C2
Tracked working files reset to C2
```

Uncommitted tracked changes can be lost.

A hard reset can also remove untracked files or directories that obstruct writing tracked paths, although it does not generally remove all untracked files.

### Comparison

| Mode | Moves HEAD/branch | Resets index | Resets tracked working files |
|---|---|---|---|
| `--soft` | Yes | No | No |
| `--mixed` | Yes | Yes | No |
| `--hard` | Yes | Yes | Yes |

---

## 61. Understanding git revert

Suppose a bad commit is already in production.

```text
C1 ─── C2 ─── C3
                ↑
             Bad commit
```

Execute:

```bash
git revert HEAD
```

Result:

```text
C1 ─── C2 ─── C3 ─── C4
                       ↑
              Reverses C3 changes
```

Git creates a new commit that attempts to reverse the selected commit.

The original commit remains in history.

### Reset vs revert

| Feature | Reset | Revert |
|---|---|---|
| Moves branch backward | Yes, in common usage | No |
| Rewrites visible branch history | Can | No |
| Creates new undo commit | No | Yes |
| Appropriate for private unpublished history | Yes | Yes |
| Appropriate for shared production history | Generally avoid | Usually preferred |
| Audit trail | Can become less clear | Preserved |

For a banking application, reverting an incorrect production change generally provides a clearer audit trail than rewriting shared history.

---

## 62. Remove everything added after the last commit

This is a common requirement when you want to return a repository to its committed state.

First inspect:

```bash
git status
git diff
git diff --staged
```

Preview untracked files and directories:

```bash
git clean -nd
```

Discard staged and unstaged tracked changes:

```bash
git reset --hard HEAD
```

Remove untracked files and directories:

```bash
git clean -fd
```

### Git clean flags

| Flag | Purpose |
|---|---|
| `-n` | Dry run |
| `-f` | Force removal |
| `-d` | Includes untracked directories |
| `-i` | Interactive cleanup |
| `-x` | Also includes ignored files |
| `-X` | Removes only ignored files |
| `-e PATTERN` | Excludes matching paths |

Preview ignored files as well:

```bash
git clean -ndx
```

Be extremely careful with:

```bash
git clean -fdx
```

This may delete `.env` files, virtual environments, local databases, downloaded dependencies and other ignored data.

Git generally cannot recover untracked files that were never added to its object database.

---

## 63. Make local main match remote main

Sometimes you want to discard local changes and restore the exact tracked state of the remote branch.

First fetch and inspect:

```bash
git fetch origin
git status
git log --oneline origin/main..HEAD
```

If necessary, preserve existing committed work:

```bash
git branch backup-before-reset
```

Then, only if you deliberately intend to discard local tracked changes and local branch divergence:

```bash
git switch main
git reset --hard origin/main
```

Preview untracked files:

```bash
git clean -nd
```

Remove them if appropriate:

```bash
git clean -fd
```

A backup branch preserves committed history, not uncommitted or untracked files. Preserve those separately before resetting.

---

## 64. Understanding git reflog

Git maintains a local history of many reference updates.

```bash
git reflog
```

Example:

```text
a123456 HEAD@{0}: reset: moving to HEAD~1
b123456 HEAD@{1}: commit: Add payment functionality
c123456 HEAD@{2}: commit: Initialize application
```

Suppose you accidentally execute:

```bash
git reset --hard HEAD~1
```

You may recover the previous commit using its reflog entry.

Create a recovery branch:

```bash
git branch recovery/payment b123456
```

Inspect:

```bash
git switch recovery/payment
```

### Reflog limitations

| Situation | Recovery possibility |
|---|---|
| Accidentally reset committed work | Often possible |
| Deleted local branch | Often possible if commit is discoverable |
| Incorrect rebase | Often possible |
| Untracked file deleted | Generally not |
| Never-staged modification discarded | Generally not |
| Objects removed by garbage collection | May not be possible |

Reflogs are local and subject to expiration. They are not a permanent backup system.

---

# Part 14 — Stash, Cherry-pick and Worktrees

## 65. Understanding git stash

Imagine you are working on a new feature, but a production incident requires an immediate hotfix.

Your feature is incomplete.

```text
Current work
├── Modified app.py
└── Modified database.py
```

Temporarily store the changes:

```bash
git stash push -m "Incomplete payment feature"
```

Switch branches:

```bash
git switch main
```

After resolving the incident:

```bash
git switch feature/payment
git stash pop
```

### Stash commands

| Command | Purpose |
|---|---|
| `git stash push` | Stores eligible tracked changes |
| `git stash push -u` | Also includes untracked files |
| `git stash push -a` | Also includes ignored files |
| `git stash list` | Lists stash entries |
| `git stash show -p` | Displays stash patch |
| `git stash apply` | Applies stash without removing it |
| `git stash pop` | Applies and removes stash if successful |
| `git stash drop` | Removes a stash entry |
| `git stash clear` | Removes all stash entries |

Stashes are normally local and are not pushed with ordinary branch pushes.

---

## 66. Understanding cherry-pick

Suppose a development branch contains:

```text
develop

C1 ─── C2 ─── C3 ─── C4
              │
              └── Critical security fix
```

You need only C3 in production, not all development changes.

```bash
git switch main
git cherry-pick COMMIT_ID
```

Git applies the selected commit's changes to the current branch and normally creates a new commit.

### Useful flags

| Flag | Purpose |
|---|---|
| `-x` | Records source commit identifier in the message |
| `--no-commit` | Applies changes without immediately committing |
| `--continue` | Continues after resolving conflicts |
| `--abort` | Cancels an in-progress cherry-pick |

Real-world example:

```bash
git cherry-pick -x COMMIT_ID
```

This is useful for backporting a bug fix to an older supported release branch.

---

## 67. Understanding git worktree

Normally, one working directory checks out one branch at a time.

Git worktrees allow multiple working directories to share a repository's object database.

```text
Shared Git Repository
├── Working directory 1 → main
├── Working directory 2 → feature/payment
└── Working directory 3 → hotfix/login
```

Create a separate hotfix working directory:

```bash
git worktree add -b hotfix/login ../banking-hotfix main
```

Check:

```bash
git worktree list
```

Work on the hotfix:

```bash
cd ../banking-hotfix
```

Remove the worktree after completing and preserving the work:

```bash
git worktree remove ../banking-hotfix
```

Worktrees are a useful alternative to stashing or maintaining multiple independent clones when working on parallel tasks.

---

# Part 15 — Tags, Releases and Versioning

## 68. What is a Git tag?

A tag identifies a particular point in repository history.

```text
C1 ─── C2 ─── C3 ─── C4 ─── C5
       ↑             ↑
     v1.0.0        v1.1.0
```

Unlike a branch, a release tag is normally treated as a fixed reference.

### Lightweight tag

```bash
git tag v1.0.0
```

### Annotated tag

```bash
git tag -a v1.1.0 -m "Banking application release 1.1.0"
```

| Feature | Lightweight | Annotated |
|---|---|---|
| Reference to commit | Yes | Through tag object |
| Tag message | No | Yes |
| Tagger metadata | No | Yes |
| Signing support | No separate tag object | Yes |
| Typical use | Temporary markers | Formal releases |

Annotated or signed tags are generally preferable for formal releases.

### Tag commands

| Command | Purpose |
|---|---|
| `git tag` | Lists tags |
| `git tag -l 'v1.*'` | Filters tag names |
| `git show v1.0.0` | Displays tag target and metadata |
| `git push origin v1.0.0` | Pushes specific tag |
| `git push origin --tags` | Pushes local tags |
| `git tag -d v1.0.0` | Deletes local tag |
| `git push origin --delete v1.0.0` | Requests remote tag deletion |

Production release tags should generally be protected against unauthorized deletion or modification.

---

## 69. Semantic versioning

A common release naming convention is:

```text
MAJOR.MINOR.PATCH

  2  .  4  .  1
```

| Component | Meaning |
|---|---|
| MAJOR | Incompatible public API changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Example:

| Version | Change |
|---|---|
| `1.0.0` | Initial stable release |
| `1.1.0` | Adds transaction history |
| `1.1.1` | Fixes transaction display bug |
| `2.0.0` | Introduces incompatible API changes |

Git does not automatically enforce semantic versioning. Release tooling and organizational policies implement it.

---

# Part 16 — Git Hooks and Automation

## 70. What are Git hooks?

Git hooks are scripts executed at particular Git events.

```text
Developer executes git commit
              │
              ▼
        pre-commit hook
              │
              ▼
       commit-msg hook
              │
              ▼
         Commit created
              │
              ▼
        post-commit hook
```

Common location:

```text
.git/hooks/
```

### Common hooks

| Hook | Execution point | Use case |
|---|---|---|
| `pre-commit` | Before commit creation | Linting and validation |
| `commit-msg` | Before accepting commit message | Message standards |
| `post-commit` | After commit | Notifications |
| `pre-push` | Before push | Local tests |
| `pre-receive` | Server before accepting updates | Security policies |
| `update` | Server per reference update | Branch restrictions |
| `post-receive` | Server after accepted updates | Trigger integrations |

---

## 71. Practical Lab — Create a pre-commit hook

Inside a disposable training repository:

```bash
cat > .git/hooks/pre-commit <<'EOF'
#!/usr/bin/env bash

echo "Running pre-commit validation..."

if ! git diff --cached --check; then
    echo "Commit blocked: validation failed."
    exit 1
fi

echo "Validation successful."
exit 0
EOF
```

Make executable:

```bash
chmod +x .git/hooks/pre-commit
```

Create a commit:

```bash
git add README.md
git commit -m "Update documentation"
```

Expected:

```text
Running pre-commit validation...
Validation successful.
```

### Understanding the script

| Component | Purpose |
|---|---|
| `#!/usr/bin/env bash` | Selects Bash interpreter |
| `git diff --cached --check` | Checks staged changes for certain errors |
| `if !` | Tests for command failure |
| `exit 1` | Returns failure and blocks commit |
| `exit 0` | Returns success |

### Limitations of local hooks

Local hooks are not normally transferred automatically when cloning.

Developers can modify or bypass certain local hooks.

Therefore, mandatory security checks should also be enforced on the server or through protected CI/CD workflows.

A shared `pre-commit` framework configuration is a better option for managing consistent local checks across teams.

---

# Part 17 — Git with CI/CD

## 72. How Git triggers CI/CD

Git itself does not automatically build or deploy your application.

A CI/CD platform responds to repository events.

```text
Developer
    │
    │ git push
    ▼
GitHub Repository
    │
    │ Push event / Pull request event
    ▼
GitHub Actions
    │
    ├── Checkout code
    ├── Install dependencies
    ├── Run tests
    ├── Scan code
    ├── Build Docker image
    └── Publish artifact
             │
             ▼
      Deployment System
```

Git provides version-controlled source code.

GitHub Actions provides workflow execution.

Docker packages the application.

Kubernetes runs the deployed application.

---

## 73. Practical GitHub Actions workflow

Create:

```text
.github/workflows/ci.yaml
```

Example:

```yaml
name: Banking Application CI

on:
  push:
    branches:
      - main
      - "feature/**"

  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-24.04

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Display commit information
        run: |
          git log -1 --oneline
          git rev-parse HEAD

      - name: Validate Python syntax
        run: |
          python3 -m compileall -q .
```

### Understanding the workflow

| Component | Purpose |
|---|---|
| `on.push` | Triggers workflow on matching branch pushes |
| `on.pull_request` | Triggers on relevant pull request events |
| `permissions` | Restricts workflow token permissions |
| `runs-on` | Selects runner operating system |
| `actions/checkout` | Retrieves repository contents |
| `persist-credentials: false` | Avoids retaining checkout credentials for subsequent Git commands |
| `git rev-parse HEAD` | Identifies checked-out commit |
| `compileall` | Performs Python syntax compilation checks |

The checkout action version is an illustrative compatible major version, not a live-verified latest release. For production, verify the current supported version and consider pinning third-party actions to reviewed full commit SHAs.

---

## 74. Git commit IDs as deployment identifiers

Suppose a developer pushes:

```text
Commit: a7b3c91
```

The CI/CD pipeline can build:

```text
banking-app:a7b3c91
```

Instead of relying only on:

```text
banking-app:latest
```

Example:

```bash
COMMIT_ID=$(git rev-parse --short HEAD)

docker build -t banking-app:"$COMMIT_ID" .
```

### Benefits

| Benefit | Explanation |
|---|---|
| Traceability | Identifies source commit associated with image |
| Troubleshooting | Helps locate deployed code |
| Rollback | Helps select previous artifact |
| Auditing | Links source history and deployment |
| Reproducibility | Supports repeatable build investigation |

For production, image digests provide stronger immutable artifact identification than mutable image tags.

---

# Part 18 — Git Branching Strategies

## 75. GitHub Flow

```text
main
  │
  ├── feature/login
  │       └── Pull request → main
  │
  └── feature/payment
          └── Pull request → main
```

Characteristics include a protected main branch, short-lived feature branches, pull requests and frequent integration.

Suitable for web applications, cloud-native services and continuous delivery.

---

## 76. GitFlow

```text
main
  │
develop
  ├── feature/login
  ├── feature/payment
  └── release/2.0
          │
          ▼
         main

hotfix branches originate from production history.
```

Common branches:

| Branch | Purpose |
|---|---|
| `main` | Production release history |
| `develop` | Integration branch |
| `feature/*` | Feature development |
| `release/*` | Release preparation |
| `hotfix/*` | Urgent production fixes |

GitFlow can be useful for scheduled releases and multiple supported versions, but it introduces additional branch-management complexity.

---

## 77. Trunk-based development

```text
main ─── C1 ─── C2 ─── C3 ─── C4
          ▲      ▲      ▲
        Small  Small  Small
        change change change
```

Developers integrate small changes frequently into the trunk, often using very short-lived branches and feature flags.

| Strategy | Complexity | Integration frequency | Suitable scenario |
|---|---|---|---|
| GitHub Flow | Low | Frequent | General application development |
| GitFlow | Higher | Release-oriented | Scheduled or versioned releases |
| Trunk-based | Low branch complexity, high engineering discipline | Very frequent | Mature CI/CD environments |
| Release branches | Medium | Depends on release | Multiple maintained versions |

For DevOps training, GitHub Flow is a straightforward starting point. For mature continuous delivery environments, trunk-based development is often worth considering.

---

# Part 19 — GitOps and Infrastructure as Code

## 78. What is GitOps?

GitOps uses Git as a version-controlled source of desired infrastructure or application state.

```text
Git Repository
└── Kubernetes YAML
          │
          ▼
Argo CD / Flux
          │
          ▼
Kubernetes Cluster
          │
          ▼
Compare actual state with desired state
```

Suppose Git contains:

```yaml
spec:
  replicas: 3
```

But the cluster currently has:

```text
Replicas: 2
```

A GitOps controller detects the difference and can reconcile the cluster toward the desired state, depending on its configuration.

### Traditional deployment vs GitOps

| Feature | Traditional CI/CD | GitOps |
|---|---|---|
| Deployment model | Pipeline often pushes changes | Controller reconciles desired state |
| Desired state | May be distributed across tools | Declared in version-controlled configuration |
| Drift detection | Requires additional tooling | Core capability of GitOps controllers |
| Rollback | Pipeline or manual operation | Revert desired-state changes where appropriate |
| Kubernetes tools | kubectl, Helm, CI runners | Argo CD, Flux |

GitOps does not mean that Git directly communicates with Kubernetes. A controller or automation system performs the reconciliation.

---

## 79. Git repository structure for DevOps

A practical training repository could look like:

```text
banking-platform/
├── .gitignore
├── README.md
│
├── application/
│   ├── app.py
│   ├── database.py
│   └── requirements.txt
│
├── scripts/
│   ├── health-check.sh
│   ├── backup.sh
│   └── deploy.sh
│
├── docker/
│   ├── Dockerfile
│   └── compose.yaml
│
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── configmap.yaml
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── .terraform.lock.hcl
│
├── ansible/
│   ├── inventory.ini
│   └── playbook.yaml
│
├── monitoring/
│   ├── prometheus.yaml
│   └── alert-rules.yaml
│
└── .github/
    ├── CODEOWNERS
    └── workflows/
        └── ci.yaml
```

| Technology | Role of Git |
|---|---|
| Linux | Version-controls scripts and configuration templates |
| Terraform | Tracks infrastructure definitions |
| Ansible | Tracks playbooks and roles |
| Docker | Tracks image build definitions |
| Kubernetes | Tracks desired application state |
| Prometheus | Tracks monitoring configuration and rules |
| Grafana | Tracks provisioned dashboards and configuration |
| GitHub Actions | Tracks automation workflows |
| Oracle Database | Tracks SQL migration scripts and schema definitions |

Do not store live banking records, production database dumps, private keys or sensitive application logs in this repository.

---

# Part 20 — Advanced Git Storage and Repository Management

## 80. Understanding Git packfiles and garbage collection

Git initially may store objects individually as loose objects.

```text
.git/objects/
├── 12/
├── 3a/
├── 7f/
└── pack/
```

Over time, Git can combine objects into packfiles.

```text
Loose objects
      │
      ▼
Compression and delta compression
      │
      ▼
Packfiles
```

Inspect repository storage:

```bash
git count-objects -vH
```

Check repository size:

```bash
du -sh .git
```

Run normal maintenance:

```bash
git gc
```

Verify object database consistency:

```bash
git fsck --full
```

| Command | Purpose |
|---|---|
| `git gc` | Repository cleanup and optimization |
| `git maintenance run` | Runs configured maintenance tasks |
| `git fsck` | Checks repository object integrity |
| `git count-objects` | Reports object storage statistics |
| `git repack` | Reorganizes objects into packfiles |

Avoid aggressive pruning during recovery investigations because unreachable objects may still contain recoverable commits.

---

## 81. Git Large File Storage

Git is not always ideal for large binary assets.

Examples:

```text
model.bin
training-dataset.zip
database-backup.dmp
video.mp4
```

Git LFS stores pointer files in Git and large content in a separate LFS storage service.

```text
Git Repository
└── model.bin pointer
          │
          ▼
Git LFS Storage
└── Actual model.bin
```

Install on Ubuntu:

```bash
sudo apt install -y git-lfs
```

Initialize:

```bash
git lfs install
```

Track a file pattern:

```bash
git lfs track "*.bin"
```

Commit the tracking configuration:

```bash
git add .gitattributes
git commit -m "Configure Git LFS"
```

### Git LFS vs alternatives

| Storage | Suitable use |
|---|---|
| Git | Source code and text configuration |
| Git LFS | Versioned large binary assets |
| S3 | Large datasets and backups |
| Container registry | Docker and OCI images |
| Artifact repository | Build artifacts and packages |
| MLflow model registry | Machine learning model lifecycle |

For AI engineering, model registries, object storage and dataset versioning tools are often better suited to large model weights and training datasets than ordinary Git.

---

## 82. Git submodules

A submodule allows one repository to reference a specific commit of another repository.

```text
Main Repository
├── app.py
└── shared-library/
       └── Reference to another Git commit
```

Add:

```bash
git submodule add REPOSITORY_URL shared-library
```

Clone with submodules:

```bash
git clone --recurse-submodules REPOSITORY_URL
```

Initialize existing submodules:

```bash
git submodule update --init --recursive
```

| Benefit | Limitation |
|---|---|
| Pins dependency repository to a commit | Adds workflow complexity |
| Separates repository histories | Requires additional initialization |
| Supports independently maintained projects | Updating dependencies requires pointer commits |

Alternatives include Git subtree, language-specific package managers, Terraform modules and artifact repositories.

---

## 83. Git backup using bundles

Git can package repository objects and references into a portable bundle.

```bash
git bundle create banking-app.bundle --all
```

Verify:

```bash
git bundle verify banking-app.bundle
```

Restore by cloning:

```bash
git clone banking-app.bundle restored-banking-app
```

This is useful for offline transfer or supplemental repository backups.

A bundle does not automatically include uncommitted working files, ignored files, Git LFS objects, hosting-platform pull requests, issues or repository access settings.

A complete enterprise backup strategy must account for those separately.

---

# Part 21 — Git Troubleshooting for DevOps and SRE

## 84. Scenario 1 — Git push rejected

Error:

```text
! [rejected] main -> main (non-fast-forward)
```

Possible situation:

```text
Local main:   C1 ─── C2 ─── C3

Remote main:  C1 ─── C2 ─── C4
```

The remote contains changes that your local branch does not include.

Investigate:

```bash
git fetch origin
git status
git log --oneline --graph --all
```

Integrate using the appropriate merge or rebase strategy.

For a private feature branch, one option is:

```bash
git rebase origin/main
```

Then push the appropriate branch.

Do not automatically force-push to resolve a non-fast-forward error.

---

## 85. Understanding force push

```bash
git push --force
```

This can overwrite remote branch history, subject to server permissions and rules.

A safer alternative when rewriting your own branch is:

```bash
git push --force-with-lease origin feature/payment
```

`--force-with-lease` checks an expected remote reference value before overwriting it.

It reduces the risk of overwriting unexpected remote changes, but it is not an absolute guarantee against losing another person's work, particularly when background fetches update remote-tracking references.

Avoid force pushes on protected or shared production branches.

---

## 86. Scenario 2 — Permission denied (publickey)

Error:

```text
Permission denied (publickey).
```

Troubleshooting:

```bash
ls -la ~/.ssh
```

Check agent:

```bash
ssh-add -l
```

Check remote protocol:

```bash
git remote -v
```

Test SSH:

```bash
ssh -vT git@github.com
```

| Possible cause | Investigation |
|---|---|
| SSH key missing | Check `.ssh` directory |
| Key not loaded | Check SSH agent |
| Public key not registered | Check GitHub account settings |
| Incorrect key selected | Check SSH configuration |
| Incorrect permissions | Check private key permissions |
| Repository access missing | Check hosting authorization |
| Network port blocked | Test TCP connectivity |

For detailed network testing:

```bash
getent hosts github.com
nc -vz -w 5 github.com 22
```

Successful TCP connectivity does not prove SSH authentication or repository authorization.

---

## 87. Scenario 3 — Repository not found

Error:

```text
Repository not found.
```

Possible causes include an incorrect remote URL, missing repository permissions, an expired credential, a renamed repository or an incorrect authenticated account.

Check:

```bash
git remote -v
```

Test access to references:

```bash
git ls-remote origin
```

Update remote URL if required:

```bash
git remote set-url origin NEW_REPOSITORY_URL
```

Some hosting platforms intentionally return a not-found response for private repositories that the current user cannot access.

---

## 88. Scenario 4 — Git cannot connect to remote server

Apply the Linux networking troubleshooting approach.

```text
Git Client
    │
    ├── DNS
    ├── Routing
    ├── TCP connectivity
    ├── TLS / SSH
    ├── Authentication
    ├── Authorization
    └── Repository operation
```

Check DNS:

```bash
getent hosts github.com
```

Check HTTPS port:

```bash
nc -vz -w 5 github.com 443
```

Check HTTPS:

```bash
curl -I https://github.com
```

Check Git communication:

```bash
git ls-remote origin
```

Enable diagnostic tracing when necessary:

```bash
GIT_TRACE=1 git ls-remote origin
```

For HTTPS:

```bash
GIT_TRACE_CURL=1 GIT_TRACE_CURL_NO_DATA=1 git ls-remote origin
```

Diagnostic output can contain sensitive repository information or authentication-related metadata. Review and sanitize it before sharing.

---

## 89. Scenario 5 — Find which commit introduced a bug

Git provides binary-search-based troubleshooting using `git bisect`.

Suppose:

```text
C1 ─ C2 ─ C3 ─ C4 ─ C5 ─ C6 ─ C7
↑                              ↑
Working                       Broken
```

Start:

```bash
git bisect start
```

Mark current version as bad:

```bash
git bisect bad HEAD
```

Mark a known working commit:

```bash
git bisect good KNOWN_GOOD_COMMIT
```

Git checks out an intermediate commit.

Test the application.

If it works:

```bash
git bisect good
```

If it fails:

```bash
git bisect bad
```

Git progressively narrows the search.

Finish:

```bash
git bisect reset
```

### Automated bisect

```bash
git bisect run ./test-application.sh
```

The test script should return:

| Exit code | Meaning |
|---|---|
| `0` | Good |
| `1–127`, except 125 | Bad |
| `125` | Skip this commit |

This is extremely useful for SRE investigations involving application regressions, configuration changes and infrastructure automation failures.

---

## 90. Scenario 6 — Deleted repository files keep reappearing

Git itself does not normally continuously monitor and recreate deleted working files.

If a deleted file or repository directory reappears automatically, investigate:

| Possible cause | Explanation |
|---|---|
| OneDrive or synchronization software | Restores synchronized files |
| IDE automation | Regenerates project files |
| Build process | Recreates generated files |
| Git checkout/reset operation | Restores tracked files |
| Scheduled automation | Runs repository synchronization |
| Container bind mount | Application recreates host files |

Check Git state:

```bash
git status
git reflog
```

Check Linux processes:

```bash
ps -ef
```

Check scheduled jobs:

```bash
crontab -l
systemctl list-timers --all
```

On Windows, also inspect OneDrive synchronization, Task Scheduler and running development tools.

Deleting a file locally does not delete it from GitHub until its deletion is committed and successfully pushed to the relevant branch.

---

# Part 22 — Git Command Cheat Sheet

## 91. Repository and configuration

| Command | Purpose |
|---|---|
| `git init` | Initializes repository |
| `git clone` | Clones repository |
| `git config --list` | Displays configuration |
| `git status` | Displays repository state |
| `git remote -v` | Displays remote configuration |
| `git rev-parse HEAD` | Displays current commit ID |
| `git ls-files` | Lists tracked/index files |

## 92. Changes and commits

| Command | Purpose |
|---|---|
| `git add` | Stages changes |
| `git commit` | Creates commit |
| `git commit --amend` | Replaces latest commit |
| `git diff` | Displays unstaged differences |
| `git diff --staged` | Displays staged differences |
| `git log` | Displays history |
| `git show` | Inspects object or commit |
| `git blame` | Investigates line history |
| `git rm` | Removes tracked file and stages deletion |
| `git mv` | Moves file and stages corresponding changes |

## 93. Branching and integration

| Command | Purpose |
|---|---|
| `git branch` | Manages branches |
| `git switch` | Switches branches |
| `git merge` | Integrates histories |
| `git rebase` | Reapplies commits |
| `git cherry-pick` | Applies selected commits |
| `git worktree` | Manages parallel working directories |
| `git tag` | Manages tags |

## 94. Remote communication

| Command | Purpose |
|---|---|
| `git fetch` | Downloads remote objects and references |
| `git pull` | Fetches and integrates |
| `git push` | Transfers objects and updates remote references |
| `git ls-remote` | Inspects remote references |
| `git remote show` | Displays remote details |
| `git fetch --prune` | Removes stale remote-tracking references |

## 95. Recovery and troubleshooting

| Command | Purpose |
|---|---|
| `git restore` | Restores working or staged files |
| `git reset` | Resets branch, index or working state |
| `git revert` | Creates an inverse commit |
| `git reflog` | Displays reference update history |
| `git stash` | Temporarily stores changes |
| `git clean` | Removes untracked files |
| `git bisect` | Locates regression-introducing commits |
| `git fsck` | Checks object integrity |
| `git gc` | Performs repository maintenance |
| `git check-ignore` | Investigates ignore rules |

---

# Part 23 — Recommended Practical Learning Sequence

For your SRE and DevOps training, Git should be taught progressively.

| Lab | Topic | Practical outcome |
|---:|---|---|
| 1 | Installation and configuration | Configure Git identity |
| 2 | Repository initialization | Create first repository |
| 3 | Working directory and staging | Understand file states |
| 4 | Commits and history | Track application versions |
| 5 | Git internals | Inspect blobs, trees and commits |
| 6 | Git diff | Review configuration changes |
| 7 | Branching | Develop isolated features |
| 8 | Fast-forward and three-way merge | Integrate features |
| 9 | Merge conflicts | Resolve conflicting configuration |
| 10 | Rebase | Understand linear history |
| 11 | Bare repository | Simulate Git server locally |
| 12 | GitHub remote repository | Push and clone code |
| 13 | SSH authentication | Configure secure access |
| 14 | Fetch, pull and push | Understand synchronization |
| 15 | Repository permissions | Configure collaboration controls |
| 16 | Gitignore and secrets | Protect sensitive information |
| 17 | Reset, restore and revert | Undo incorrect changes |
| 18 | Reflog | Recover committed work |
| 19 | Stash and cherry-pick | Manage interruptions and hotfixes |
| 20 | Tags and releases | Implement versioning |
| 21 | Git hooks | Automate local validation |
| 22 | GitHub Actions | Trigger CI/CD |
| 23 | GitOps | Understand desired-state management |
| 24 | Git bisect | Investigate production regressions |

---

# Part 24 — How Git fits into a real banking application

```text
                      DEVELOPERS
                           │
                    Git feature branches
                           │
                           ▼
                    GIT REPOSITORY
                  ┌─────────────────┐
                  │ Application code│
                  │ SQL migrations  │
                  │ Terraform       │
                  │ Ansible         │
                  │ Dockerfile      │
                  │ Kubernetes YAML │
                  └────────┬────────┘
                           │
                     Pull Request
                           │
                           ▼
                    SECURITY & REVIEW
                  ┌─────────────────┐
                  │ Code review     │
                  │ Secret scanning │
                  │ Unit tests      │
                  │ Approval        │
                  └────────┬────────┘
                           │
                           ▼
                      CI PIPELINE
                           │
                      Docker Build
                           │
                           ▼
                    IMAGE REGISTRY
                           │
                           ▼
                     CD / GITOPS
                           │
                           ▼
                    KUBERNETES
                           │
                           ▼
                   BANKING APPLICATION
                           │
                           ▼
                    ORACLE DATABASE

             Prometheus + Grafana + Loki
                           │
                           ▼
                        SRE TEAM
```

## 96. Real-world production incident

Suppose the banking application starts failing after a deployment.

```text
Production version: 2.4.1
Previous version:   2.4.0
```

The SRE team identifies the deployed commit:

```bash
git show DEPLOYED_COMMIT
```

Compare versions:

```bash
git diff v2.4.0 v2.4.1
```

Inspect relevant history:

```bash
git log --oneline v2.4.0..v2.4.1
```

Find a problematic configuration change:

```diff
-database_timeout: 30
+database_timeout: 2
```

The team determines that database requests are timing out because of the new configuration.

An approved rollback can redeploy the previous application artifact, or the team can create a corrective commit:

```bash
git revert BAD_COMMIT_ID
```

The CI/CD pipeline validates the change and deploys the corrected version after required approvals.

The production incident can now be associated with:

| Information | Source |
|---|---|
| Application source version | Git commit |
| Change author | Git history |
| Change approval | Pull request |
| Test results | CI/CD system |
| Deployed artifact | Container registry |
| Deployment state | Kubernetes |
| Application symptoms | Prometheus and Grafana |
| Error details | Loki or another log platform |
| Corrective change | Git revert or hotfix |

This is why Git is fundamental to SRE: it provides the source-code and configuration history needed to investigate, reproduce and recover from production changes.

---

# Official Learning Resources

| Resource | Purpose |
|---|---|
| [Official Git Documentation](https://git-scm.com/docs?utm_source=chatgpt.com) | Git command reference |
| [Pro Git Book](https://git-scm.com/book/en/v2?utm_source=chatgpt.com) | Complete free Git learning resource |
| [GitHub Documentation](https://docs.github.com/?utm_source=chatgpt.com) | Repository hosting and collaboration |
| [GitHub Actions Documentation](https://docs.github.com/en/actions?utm_source=chatgpt.com) | CI/CD automation |
| [GitHub Skills](https://skills.github.com/?utm_source=chatgpt.com) | Interactive GitHub exercises |
| [Learn Git Branching](https://learngitbranching.js.org/?utm_source=chatgpt.com) | Interactive branching and rebasing |
| [GitLab Documentation](https://docs.gitlab.com/?utm_source=chatgpt.com) | Alternative DevSecOps platform |
| [Git LFS](https://git-lfs.com/?utm_source=chatgpt.com) | Large file management |
| [Pre-commit Framework](https://pre-commit.com/?utm_source=chatgpt.com) | Shared Git hook management |
| [Semantic Versioning](https://semver.org/?utm_source=chatgpt.com) | Release versioning standards |
| [Argo CD Documentation](https://argo-cd.readthedocs.io/?utm_source=chatgpt.com) | Kubernetes GitOps |
| [OpenGitOps Principles](https://opengitops.dev/?utm_source=chatgpt.com) | GitOps architecture and principles |

You can also access Git documentation directly from your Linux terminal:

```bash
git help commit
git help branch
git help merge
git help rebase
git help reset
git help restore
git help revert
git help fetch
git help pull
git help push
git help reflog
git help bisect
git help hooks
```

---

## The most important Git concepts to remember

```text
git add       → Prepare changes

git commit    → Save a local snapshot

git push      → Transfer changes to remote repository

git fetch     → Download remote changes without integration

git pull      → Download and integrate remote changes

git branch    → Create independent lines of development

git merge     → Integrate histories

git rebase    → Reapply commits onto another base

git restore   → Restore working or staged files

git reset     → Reset repository state

git revert    → Create a commit reversing another commit

git reflog    → Investigate previous reference positions

git stash     → Temporarily store unfinished changes

git tag       → Identify a release or historical point
```

**The fundamental skill of a Git user is not remembering commands. It is understanding which Git reference, snapshot, staging area or working directory a command will affect before executing it.**

**Lab assumptions and limitations:** This guide uses Ubuntu 24.04, Bash, modern Git commands and GitHub as the primary hosting platform. Repository names, commit IDs and application configurations are illustrative. The commands and workflows have not been executed against your actual repositories, and current package and GitHub Actions release versions have not been live-verified. Practice history rewriting, hard resets, force pushes, repository cleanup and server configuration in disposable training repositories before applying them to production.
