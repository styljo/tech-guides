# Google Antigravity Rules & Workspace Architecture Guide

**Last Reviewed:** 2026-12-29

A practical guide for configuring workspace rules in **Google Antigravity** agents, establishing project isolation boundaries, and managing Windows NTFS directory junctions safely.

> **Filename Standard (`AGENTS.md` vs. `GEMINI.md`):** Antigravity natively supports both **`AGENTS.md`** (the universal cross-agent standard) and **`GEMINI.md`**. Prefer **`AGENTS.md`** for new repositories so the same rules file works across Antigravity and other coding agents.

---

## 1. Chosen Strategy: Direct Root `AGENTS.md` / `GEMINI.md` Deployment

The cleanest pattern is **placing `AGENTS.md` (or `GEMINI.md`) directly inside each project root** rather than linking a shared file via filesystem junctions.

### Why This Approach?
- **Zero Filesystem Risk:** Avoids the danger of Windows PowerShell 5.1 `Remove-Item -Recurse` or legacy `del /s` traversing a junction link and destroying source targets.
- **Portability:** Clean Git commits without `.gitignore` link-handling or broken paths across different development machines.
- **Simplicity:** Active unconditionally for the directory and its subdirectories, with no nested folder hierarchy required.
- **Complete Workspace Scoping:** Antigravity isolates workspace rules to the active repository/workspace, keeping unrelated directories (such as note vaults) unpolluted.

---

## 2. Standalone Root File Template (`AGENTS.md` / `GEMINI.md`)

Standalone root rule files work cleanly as **plain Markdown** *(YAML frontmatter is optional — Antigravity only extracts a leading `description` or `summary` field if present and leaves the rest of the file intact)*.

```markdown
# Workspace Project Rules

## 1. Persona & Tone
- Direct, concise, technical output first.
- Provide actionable code and solutions with minimal conversational filler.

## 2. Privacy & Scope Isolation
- Never log, commit, or echo PII, API tokens, passwords, or live environment secrets.
- Restrict file modifications strictly to the current workspace root.

## 3. Code Standards & Practices
- Follow idiomatic conventions for the active project stack.
- Write modular, readable, and self-documenting code with clear error handling.
- Avoid introducing unnecessary dependencies or bloat.
```

### Deployment Checklist for New Repositories
1. Initialize or clone the repository under your code directory (e.g., `C:\path\to\projects\<ProjectName>`).
2. Copy your template into `<ProjectName>\AGENTS.md` *(or `GEMINI.md`)*.
3. Customize project-specific instructions (testing framework, language version, formatting tools) directly in that copy.

---

## 3. Antigravity Architecture, Discovery Order & Limits

### 3.1 Rule Discovery Hierarchy (Highest to Lowest Priority)
Antigravity discovers customizations in descending priority order and automatically **deduplicates** rules by resolved file path:

1. **Workspace Project (Hierarchical):** Walks upward from your current working directory (CWD) to the repository root (e.g., the directory containing `.git`), loading rules from each ancestor directory along that path:
   - Root/directory `AGENTS.md` or `GEMINI.md`
   - `.agents/rules/*.md` and `.agents/rules.json`
2. **Workspace Declared Configurations:** `.agents/skills.json` or `.agents/plugins.json`.
3. **Global Machine Discovery:** `~/.gemini/config/` (`%USERPROFILE%\.gemini\config\`, including `rules/`).
4. **Built-in Bundled Customizations (Lowest Priority):** Default system skills/rules mounted by the application.

```mermaid
flowchart TD
    subgraph WorkspaceContext["IDE / CLI Workspace Context"]
        A["Active Working Directory (CWD)"] --> B{"Walk Upward to Repo Root"}
        B -->|"Stops at .git / Workspace Root"| C["Project Root Boundary"]
    end

    subgraph ScopeIsolation["Scope Boundary Isolation"]
        C --> D["Workspace Rules: AGENTS.md, GEMINI.md, .agents/rules/*.md"]
        E["External Workspaces / Note Vault"] -.->|"No Traversal Link"| C
    end

    subgraph GlobalConfig["Global Config (Machine-Wide)"]
        F["~/.gemini/config/rules/*.md"] -->|"Applies to ALL sessions"| A
        F -->|"Applies to ALL sessions"| E
    end
```

### 3.2 Workspace Boundary & Vault Isolation
- **Repo/Workspace Boundary Stop:** When opening a project (e.g., `C:\path\to\projects\MyProject`), Antigravity walks upward only to the repository/workspace root (`MyProject`). It **never** crosses upward into parent container directories (such as `C:\path\to\projects\`).
- **Vault Isolation Principle:** Machine-global rules (`~/.gemini/config/rules/`) apply to **all** sessions machine-wide. To keep non-code workspaces (such as a Markdown note vault) free from software-engineering personas, **never place coding-only rules in the global config directory**.
- **Untrusted Repo Caution (Indirect Prompt Injection):** Because Antigravity automatically discovers `AGENTS.md`, `GEMINI.md`, and `.agents/` inside a workspace, always inspect those files before opening an untrusted third-party repository with an active agent.

### 3.3 Real Size & Context Budget Limits
- **Per-File Cap (`24,000` bytes / ~23.4 KiB):** Each individual rule file is capped at 24,000 bytes (after expanding any `@[label](path)` includes) and truncated on line boundaries if larger.
- **Aggregate Always-On Budget (`20,000` tokens):** Always-on workspace and global rules share a 20,000-token budget; if exceeded, lower-priority rules are demoted from inline text to file-path pointers the agent can read on demand.

---

## 4. Architectural Comparison: Deployment Patterns

| Parameter | Pattern A: Root `AGENTS.md` / `GEMINI.md` (Recommended) | Pattern B: Modular `.agents/rules/*.md` |
| :--- | :--- | :--- |
| **Path** | `<ProjectRoot>\AGENTS.md` *(or `GEMINI.md`)* | `<ProjectRoot>\.agents\rules\<name>.md` |
| **Trigger Mechanism** | Always active for its directory & subdirectories | Configurable (`always_on`, `glob`, `model_decision`, or `manual`) |
| **YAML Frontmatter** | Optional (`description`/`summary` only) | Used to declare `trigger`, `description`, and `globs` |
| **Maintenance** | Self-contained per repo | Modular per-language/per-concern files |
| **Ideal Use Case** | Clean, portable, single-stack or small-to-medium repos | Complex polyglot monorepos needing glob-scoped rules |

---

## 5. Alternative Reference: Modular `.agents/rules/*.md` Pattern

If you need filetype-scoped rules in a large polyglot repo:

### Example Glob Rule (`.agents/rules/coding-instructions.md`)
```markdown
---
trigger: glob
description: Coding instructions and quality standards for code files
globs: "**/{*.{py,js,jsx,ts,tsx,go,rs,java,kt,kts,c,cpp,h,hpp,cs,sh,bash,ps1,bat,cmd,sql,yaml,yml,json,toml,ini,cfg,conf,env,html,css,xml,proto,graphql,gql,prisma,tf},Dockerfile,Dockerfile.*,*.dockerfile}"
---

# Coding Instructions
[Insert technical rules, persona constraints, and verification protocols]
```

*(Notice `.md` is intentionally excluded from `globs` so documentation edits don't trigger code-only personas.)*

### Quick Comparison: Antigravity vs. VS Code Copilot Frontmatter & Paths

If a repository supports both **Antigravity** and **VS Code Copilot** instructions side by side:

| Scope | Antigravity | VS Code Copilot | YAML Frontmatter Required? |
| :--- | :--- | :--- | :--- |
| **Global (Machine-Wide)** | `~/.gemini/GEMINI.md` or `~/.gemini/config/rules/` | `~/.copilot/instructions/*.instructions.md` | Optional (`GEMINI.md`) / **Yes** (modular) |
| **Repo-Wide (Always On)** | `AGENTS.md` / `GEMINI.md` | `.github/copilot-instructions.md` | **No** (plain Markdown applies unconditionally) |
| **Modular / Scoped** | `.agents/rules/*.md` (`trigger` + `globs`) | `.github/instructions/*.instructions.md` (`applyTo`) | **Yes** |

#### Antigravity `.agents/rules/` Activation Modes

| Activation Mode | Frontmatter `trigger` | Behavior |
| :--- | :--- | :--- |
| **Always On** | `always_on` | Automatically loaded on every prompt in this workspace |
| **Glob** | `glob` | Applies automatically only on files matching `globs` *(max 250 chars — e.g., `*.js`, `src/**/*.ts`)* |
| **Model Decision** | `model_decision` | Agent decides when to apply based on `description` *(max 250 chars)* |
| **Manual** | `manual` | Activated only when explicitly referenced via `@mention` in the agent input |

```yaml
# .github/instructions/coding.instructions.md (VS Code scoped equivalent)
---
description: Enforces coding and security standards across matching project files.
applyTo: '**' # or scoped globs like '**/*.ts', 'src/api/**'
---
```

---

## 6. Reference Cheat Sheet: Windows NTFS Junctions (`mklink /J`)

Retain this reference for cases where directory-level linking is needed on Windows (separate from workspace rules).

### 6.1 Core Concepts

| Term | Strict Definition |
| :--- | :--- |
| **Directory Junction** | An NTFS filesystem reparse point mapping a local directory path to another local target directory. |
| **Windows Shortcut (`.lnk`)** | An application-level shell binary file containing a target path; unreadable as a directory by CLI tools. |
| **Transparency** | OS-level property ensuring compilers, Git, IDEs, and runtimes treat the junction as a native directory. |
| **Reparse Point** | An NTFS file-object attribute containing metadata processed by filesystem filter drivers. |

### 6.2 Comparison: Junction vs. Shell Shortcut

| Attribute | NTFS Junction (`mklink /J`) | Windows Shortcut (`.lnk`) |
| :--- | :--- | :--- |
| **Operating Layer** | Filesystem driver (NTFS kernel level) | Windows Explorer shell (User space) |
| **CLI / Tool Recognition** | Seen as a native directory (`cd`, `ls`, scripts work) | Seen as a static binary file (`.lnk` extension) |
| **Remote Network Targets** | Local NTFS volumes only (no UNC shares) | Supported (UNC paths and network shares) |
| **Disk Overhead** | Zero duplicate storage | Negligible (~1 KB pointer file) |

### 6.3 Command Reference

| Action | Environment | Command Syntax |
| :--- | :--- | :--- |
| **Create (CMD)** | Command Prompt | `mklink /J "<LinkPath>" "<TargetPath>"` |
| **Create (PowerShell)** | PowerShell 5.1+ | `New-Item -ItemType Junction -Path "<LinkPath>" -Target "<TargetPath>"` |
| **Safe Removal** | CMD or PowerShell | `cmd /c rmdir "<LinkPath>"` *(or native PowerShell: `[System.IO.Directory]::Delete("<LinkPath>")`)* |
| **Global Git Exclusion** | Git Bash / PowerShell | `git config --global core.excludesfile "$HOME/.gitignore_global"` |

### 6.4 Critical Operational Safety Rules
- **Destructive Deletion Risk:** **Never** run Windows PowerShell 5.1 `Remove-Item -Recurse` or legacy `del /s` on an NTFS junction — they can traverse the reparse point and delete the contents of your target directory. Always remove junctions safely using `cmd /c rmdir "<LinkPath>"` or `[System.IO.Directory]::Delete("<LinkPath>")` (which deletes only the junction itself).
- **Git Isolation:** If junctions are ever used inside a repo, add the linked folder name to `.gitignore` so Git doesn't commit duplicated external files.

---

## 7. Troubleshooting & Edge Cases

| Issue | Root Cause | Resolution |
| :--- | :--- | :--- |
| **Rule content cut off / truncated** | Rule file exceeded the **24,000-byte (~23.4 KiB)** per-file cap (or aggregate rules exceeded the 20k-token budget). | Trim verbose prose or split specialized workflows into on-demand **Skills** (`SKILL.md`). |
| **Non-code vault receives coding rules** | Coding rules were placed in global `~/.gemini/config/rules/`. | Remove coding rules from global config; keep them strictly inside project workspaces. |
| **Rules not inherited in a subfolder** | The subfolder is outside the repo (no `.git` ancestor linking it to the parent folder's `AGENTS.md`). | Open the workspace at the project root containing `AGENTS.md` / `GEMINI.md` (or ensure `.git` is at the repo root). |
| **Linter / Git indexing loops** | An NTFS junction points recursively back to an ancestor directory. | Remove the junction safely with `cmd /c rmdir "<LinkPath>"`. |
| **Glob rule triggers unexpectedly** | Broad or malformed glob pattern in `.agents/rules/*.md`. | Restrict `globs` to explicit file extensions (e.g., `**/*.{py,ts}`) and rely on `.gitignore` for excluded build folders. |
