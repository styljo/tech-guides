# Git & GitHub Daily Workflow & Reference

**Last Reviewed:** 2026-12-14

## 1. Mental Model: What Git vs. GitHub Is

- **Git** is a version-control program that runs **on your PC**. It tracks snapshots ("commits") of your files and lets you inspect history or roll back mistakes.
- **GitHub** is a website that hosts copies of your Git repositories **in the cloud** (`origin`), so your code is backed up, shared, or used by automation (like GitHub Actions).
- **Working tree vs. Staging area vs. Local repo vs. Remote (`origin`):**
  1. **Working tree:** The actual files in your folder (e.g., `C:\path\to\projects\my-project`).
  2. **Staging area (Index):** The draft box of changes you selected with `git add` for the next snapshot.
  3. **Local repository:** The saved snapshot history inside the hidden `.git` folder on your PC.
  4. **Remote (`origin`) & `origin/main`:** `origin` is the repo on GitHub. `origin/main` is your PC's **last-known cached snapshot** of GitHub's `main` branch (it only updates when you run `fetch`, `pull`, or `push`).

---

## 2. One-Time Setup on a New PC

**Prerequisites:** Install [Git for Windows](https://git-scm.com/downloads) (Git 2.28+) and have a GitHub account.

Run once in PowerShell when setting up Git on Windows:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --global core.editor "notepad"   # Or "code --wait" if you use VS Code
git config --list
```

- **`user.name` / `user.email`:** Sets the author identity attached to every commit you create. Use the email linked to your GitHub account — or your GitHub `noreply` address (`<id>+<username>@users.noreply.github.com` from GitHub **Settings → Emails**). *Note:* If **Block command line pushes that expose my email** is enabled on GitHub and you configure a private email here, pushes will fail with error **`GH007: Your push would publish a private email address`** until you switch to your `noreply` address.
- **`init.defaultBranch main`:** Ensures new local repos start on `main` (matching GitHub) instead of `master`.
- **`pull.rebase false`:** Sets merge as your default `git pull` behavior so you don't hit divergent-branch errors later *(full merge vs. rebase breakdown in Section 5)*.
- **`core.editor`:** Sets a familiar text editor if Git ever needs you to type a commit message (prevents getting trapped in Vim if you forget `-m`).
- **GitHub Login (Authentication):** `user.name` and `user.email` only label commits — they do not log you in. The first time you push to GitHub over HTTPS on Windows, **Git Credential Manager** will open a browser window to sign into GitHub (GitHub no longer accepts account passwords in the terminal).

---

## 3. Getting a Repo onto Your PC (`clone` vs. `init`)

### Option A: Clone an existing GitHub repo (easiest for beginners)

```powershell
cd C:\path\to\projects
git clone https://github.com/OWNER/REPO.git
cd REPO
```

- **What `git clone` does:** Downloads the repository and its full history into a new folder, wires up `origin` pointing to GitHub, and checks out the default branch (`main`).
- **Tip for brand-new projects:** The easiest workflow is to create the new repo on GitHub first (with a README or `.gitignore`), then `git clone` it onto your PC.

### Option B: Put an existing local folder onto GitHub (`init` + `remote`)

First, create a **completely empty** repo on GitHub (do **not** check "Add a README" or `.gitignore`), copy its HTTPS URL, and run:

```powershell
cd C:\path\to\projects\my-existing-project
git init -b main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/OWNER/REPO.git
git push -u origin main
```

- **`git init -b main`:** Turns the folder into a local Git repo (creates the hidden `.git` folder) and names the initial branch `main` in one step *(Git 2.28+)*.
- **`git remote add origin <url>`:** Connects your local repo to the empty GitHub repo.
- **`git push -u origin main`:** Uploads your first commit and links (`-u`) local `main` to `origin/main` so future `git push` / `git pull` commands work cleanly.

---

## 4. The Core Daily Loop (`status` → edit → `diff` → `add` → `commit` → `push`)

### Check what changed (`status`, `diff`, and `log`)

```powershell
git status
git diff
git diff --staged
git log -n 5 --oneline
```

- **`git status`:** Shows your current branch (check this first — older repos may use `master` instead of `main`), ahead/behind status vs. your local `origin/main` cache, and every changed or new file.
- **What typical `git status` output looks like:**

  ```text
  On branch main
  Your branch is up to date with 'origin/main'.

  Changes to be committed:
    modified:   README.md

  Changes not staged for commit:
    modified:   scrape.py

  Untracked files:
    notes.txt
  ```

  - **Changes to be committed (green):** Staged — will go into the next commit.
  - **Changes not staged for commit (red):** Tracked and edited, not staged yet.
  - **Untracked files (red):** Brand-new files Git isn't tracking yet.
  - *(When everything is saved and clean, Git prints `nothing to commit, working tree clean`.)*

- **`git diff` / `git diff --staged`:** Shows exact line-by-line edits (unstaged vs. staged):

  ```diff
  @@ -10,3 +10,3 @@
   url = "https://example.com"
  -limit = 10
  +limit = 25
  ```

  - `@@ ... @@` shows the line numbers where the edit starts, `-` (red) is a removed line, and `+` (green) is an added line.

- **`git log -n 5 --oneline`:** Shows the last 5 commits with short IDs and messages.

### Stage files for the next commit (`add`)

```powershell
git add path/to/file.md          # Stage ONLY this one file
git add "file with spaces.md"    # Wrap paths containing spaces in quotes
git add file1.py file2.md        # Stage ONLY these specific files
git add .                        # Stage EVERYTHING in this folder & subfolders
```

- **What it does:** Copies the current state of **only the file(s) you specify** into the **staging area** ("packing the box" for your next commit). Any other edited or new files stay unstaged until you add them.
- **`git add <file>` vs. `git add .`:** Naming files stages only what you chose; the dot (`.`) stages **all** new, modified, and deleted files at once. Prefer naming files (or check `git status` before `git add .`) so build folders, secrets, or stray files don't slip in.
- **Snapshot tip:** `git add` stages the file as it looks *right now*. If you edit the file again after running `git add`, run `git add <file>` again to stage the newer edits.
- **`.gitignore` & Accidentally Committed Secrets:** Add a `.gitignore` file in the repo root (listing patterns like `.env`, `.venv/`, `__pycache__/`, `node_modules/`) so Git ignores secrets and generated files automatically — even if you run `git add .`.
  - **Already tracked?** `.gitignore` only ignores *untracked* files. To stop tracking a file you already committed (while keeping it on your disk), run `git rm --cached <file>` and commit.
  - **Already pushed a real secret (API key/password/token)?** Deleting or reverting it in a later commit **does not** remove it from Git history — **revoke and rotate the secret immediately**.

### Save a snapshot locally (`commit`)

```powershell
git commit -m "Short summary of what changed"
```

- **What it does:** Records the staged changes as a new commit in your **local** Git history. Nothing goes to GitHub yet.
- **Forgot `-m` and stuck in Vim?** Press `Esc`, type `:q!`, and press `Enter` to exit without committing, then run `git commit -m "..."`.

### Upload commits to GitHub (`push`)

```powershell
git push origin main
```

- **What it does:** Sends your local commits on `main` up to the `origin` remote on GitHub. *(After cloning or `git push -u`, plain `git push` also works because `main` already tracks `origin/main`.)*

---

## 5. Pulling Updates from GitHub (`pull`)

If you edited files on GitHub in the browser or on another machine:

```powershell
git status
git pull origin main
```

- **What `git pull` does:** Fetches new commits from GitHub (updating `origin/main`) and combines them into your local `main` branch. *(Plain `git pull` also works once tracking is set up.)*
- **Rule of thumb:** Check `git status` first so you know if you have uncommitted local edits before pulling.
- **Want to check without changing files?** Run `git fetch` first, then `git status` to see if `origin/main` has new commits.

### Merge vs. Rebase on `git pull` (`pull.rebase`)

When **both** your PC and GitHub have new commits ("divergent branches"), modern Git asks how to combine them unless `pull.rebase` is configured:

- **`pull.rebase false` (Merge — recommended for beginners):** Keeps both histories as-is and joins them with a new merge commit. Safer, never rewrites commits, and conflicts are resolved once.
- **`pull.rebase true` (Rebase):** Replays your local commits on top of GitHub's commits for a cleaner straight-line `git log`, but rewrites local commits and can make conflicts trickier to resolve.
- **Change your mind anytime:** Changing this setting never touches existing commits — only future pulls. Switch with `git config --global pull.rebase true`, remove it with `git config --global --unset pull.rebase`, or override for a single pull with `git pull --rebase` / `git pull --no-rebase`.

---

## 6. Basic Fixes When Something Goes Wrong

### Fix A: "Author identity unknown" on `git commit`

Git refuses to commit until `user.name` and `user.email` are set.

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git commit -m "Your commit message"
```

*(Your staged files stay staged; running `git commit` again completes the snapshot.)*

### Fix B: Unstage a file before committing (`restore --staged`)

You ran `git add` on a file you didn't mean to stage yet, but want to keep your edits in the file.

```powershell
git restore --staged path/to/file.md
git status
```

- **What it does:** Removes the file from the staging area without deleting your edits from the working tree.

### Fix C: Discard edits in a modified file (`restore`)

You broke a tracked file in your working tree and want to throw away uncommitted edits.

```powershell
git restore path/to/file.md
```

- **Warning:** Permanently discards unstaged edits in that file (restoring it from the staging area if staged, or from the last commit if not).
- **Note:** This only applies to **tracked** files. To remove a brand-new untracked file, delete it normally.

### Fix D: Fix or undo a commit (`amend`, `reset`, and `revert`)

**Before pushing** (local-only commits):

```powershell
# Fix a typo in the last commit message (check `git status` first — any currently staged files are also folded into the amended commit):
git commit --amend -m "Better commit message"

# Undo the last commit, keeping your file edits staged (requires at least 2 commits in the repo):
git reset --soft HEAD~1
```

**After pushing** (already on GitHub):

```powershell
# Find the short commit ID with `git log -n 5 --oneline`, then:
git revert <commit-id>
git push origin main
```

- **Rule of thumb:** Don't rewrite commits already on GitHub (`amend`/`reset`). Use `git revert` instead — it safely creates a **new** commit that undoes the old one without breaking shared history.

### Fix E: `git push` rejected & handling merge conflicts

Someone (or you on GitHub) pushed commits that your local `main` doesn't have yet.

```powershell
git pull origin main
git push origin main
```

- **What it does:** Brings GitHub's new commits down and merges them with yours, then pushes the result.
- **If Git reports a merge conflict:** Open the conflicted file — you will see markers showing both versions (`HEAD` is your local version; the bottom marker shows the incoming commit hash or `origin/main` from GitHub):

  ```text
  <<<<<<< HEAD
  limit = 25
  =======
  limit = 50
  >>>>>>> origin/main
  ```

  1. Delete the `<<<<<<<`, `=======`, and `>>>>>>>` lines and keep the code you actually want (e.g., `limit = 50`).
  2. Save the file, then finish the merge:
     ```powershell
     git add path/to/conflicted-file
     git commit -m "Resolve merge conflict"
     git push origin main
     ```
  3. **Panic button (while the merge is still in progress, before `git commit`):** Run `git merge --abort` to cancel the merge and return to how everything looked before the pull. *(If you already committed a bad merge, undo it safely with `git revert -m 1 <merge-commit-id>`.)*

### Fix F: Pause unfinished work before pulling or switching branches (`stash`)

You are halfway through edits (not ready to commit) and need a clean working tree to `git pull` or switch branches.

```powershell
git stash          # Temporarily tuck away uncommitted tracked changes
# ...run git pull or switch branches...
git stash pop      # Bring your stashed edits back
```

- **Note:** `git stash` saves modified tracked files by default. Use `git stash -u` if you also want to include brand-new untracked files.
- **If `git stash pop` hits a conflict:** Resolve the conflict markers just like Fix E — note that when a conflict occurs, Git keeps the entry in your stash list instead of dropping it automatically *(run `git stash drop` once resolved if you want to clean it up)*.

### Fix G: Quick sanity check at the end of a session

```powershell
git fetch
git status
git log -n 2 --oneline
```

- Running `git fetch` refreshes your local `origin/main` cache from GitHub first; `git status` then confirms a clean working tree (`nothing to commit, working tree clean`) and `Your branch is up to date with 'origin/main'`.

---

## 7. Next Steps: Safe Experiments with Branches

When you want to try a bigger change without risking your main branch (`main`, or `master` on older repos):

```powershell
git switch -c my-experiment       # Create and switch to a new branch
# ...edit, git add, git commit as usual...
git push -u origin my-experiment  # Optional: push branch to GitHub (backup or Pull Request)
git switch main                   # Switch back (or `git switch -` for the previous branch)

# If you want to KEEP the experiment:
git merge my-experiment
git branch -d my-experiment       # Clean up the merged local branch
# git push origin --delete my-experiment   # Optional: also delete the branch on GitHub if pushed

# Or if you want to THROW AWAY the experiment:
git branch -D my-experiment       # Force-deletes unmerged local commits permanently
```

---

## 8. Quick Reference Cheat Sheet

| Goal | Command |
| :--- | :--- |
| Turn an existing folder into a Git repo | `git init -b main` |
| Download an existing GitHub repo | `git clone <url>` |
| Check current state & branch name | `git status` |
| View unstaged / staged line changes | `git diff` / `git diff --staged` |
| View recent commits | `git log -n 5 --oneline` |
| Stage one file / all files | `git add <file>` / `git add .` |
| Untrack a committed file (keep on disk) | `git rm --cached <file>` |
| Unstage a file (keep edits) | `git restore --staged <file>` |
| Discard unstaged edits in a tracked file | `git restore <file>` |
| Save staged changes locally | `git commit -m "Message"` |
| Upload / download commits | `git push` / `git pull` |
| Check GitHub without changing files | `git fetch` then `git status` |
| Cancel an in-progress merge conflict | `git merge --abort` |
| Pause / restore unfinished edits | `git stash` / `git stash pop` |
| Undo last unpushed commit (keep edits) | `git reset --soft HEAD~1` |
| Safely undo an already-pushed commit | `git revert <commit-id>` |
| Create / switch / merge a branch | `git switch -c <name>` / `git switch main` / `git merge <name>` |
