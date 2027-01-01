# Guide: Turning Personal Joplin Notes into Public GitHub Guides

**Last Reviewed:** 2026-12-28

A reusable checklist for taking a polished personal note from **Joplin** and turning it into a clean, safe, shareable Markdown guide for a public GitHub repository (e.g., `tech-guides`).

---

## 1. The Rule: Joplin vs. GitHub

- **Joplin (Private):** Your working notebook — real local paths, usernames, emails, private IPs, token labels, drafts, and older versions.
- **GitHub (Public):** Finished, generic guides with **zero personal identifiers** — organized in **one single repo** (e.g., `tech-guides` with an **MIT License**) rather than separate repos per guide.
  - *Specific tools, not vague theory:* "Generic" means scrubbing personal identifiers — **not** stripping out concrete tools or real multi-tool pipelines you actually tested. Keep the exact stack and battle-tested gotchas, and add a brief modularity note when readers can easily swap individual components.

### Recommended Public Repo Layout
```text
tech-guides/
├── README.md                              # Table of contents linking every guide
├── LICENSE                                # MIT License
├── docker/
│   ├── docker-sandbox-guide.md
│   ├── docker-compose-basics.md
│   └── docker-volume-backup-guide.md
├── note-apps/
│   ├── joplin-maintenance-health-check.md
│   └── joplin-pdf-export-print-stylesheet.md
├── rss/
│   └── rss-bridge-commafeed-guide.md
└── general/
    └── software-licenses-guide.md
```

---

## 2. Should This Note Go on GitHub? (The Publish Gate)

Before polishing or scrubbing a note, run it through this 3-step filter. Fewer high-signal guides always beat a cluttered repo.

### Instant Disqualifiers (Keep Private)
Stop immediately if **any** of these apply:
- **Broken, obsolete, or abandoned:** You no longer use the setup, it stopped working, or the tool added the feature natively.
- **Unbuilt core setup / pure theory:** Guides whose main workflow has not been deployed or tested yet (hardware buying plans, "might migrate someday" comparisons). *(Rule: deploy the core workflow, live with it, hit the real bugs — then publish; minor optional future TODOs in an otherwise tested guide can simply be omitted from the public copy.)*
- **Textbook basics or 1-liners:** Trivially covered by official quickstart docs, a 5-second web search, or a single CLI command.
- **Pure personal preference / inventory:** Bookmark lists, omnibox URLs, app inventories, hardware/warranty logs, or anything tied to personal accounts.

### The Value Test (Must Pass At Least One)
A note earns a public spot only if it delivers concrete value after stripping personal details:
- **Non-obvious gotchas & workarounds** that trip people up (e.g., encoding traps, undocumented limits, mutually exclusive settings).
- **Battle-tested multi-tool architecture or hardening** that you actually run (with real trade-offs and recovery steps).
- **Working, reusable code/configs** (scripts, XML/XPath queries, Compose files, stylesheets).
- **Timely technical/policy breakdown** with actionable workarounds *(always include a `Last Updated` date)*.

### Format Router (Standalone vs. Fold-In vs. Hold)

| Situation | Action |
| :--- | :--- |
| Self-contained, tested, passes the Value Test | **Publish as a standalone guide** |
| Short (~1–2k chars) and extends an already-published guide | **Fold into the existing guide** as a new section |
| Two small notes covering two sides of one workflow (e.g., PC + Mobile) | **Combine into one unified guide** once both are tested |
| Useful tiny fix or single snippet that doesn't fit any folder | **GitHub Gist** (or keep private in Joplin) |
| Core workflow is still untested / unbuilt | **Hold in Joplin** until deployed and verified |

### 30-Second Gut Check
1. *Did I actually test or run this myself recently?*
2. *Does it still provide real value once my personal setup/preferences are scrubbed?*
3. *Would another technical or privacy-minded user genuinely bookmark this?*

> **All 3 = Yes → Ready to polish and scrub.** Any **No** → Keep private (or hold until tested).

---

## 3. When to Stop Polishing (Avoiding Endless AI Review Loops)

AI graders almost always score a finished guide **95–98/100** and invent 3–4 tiny tweaks on every pass. Use this filter so you finish your personal guide cleanly *before* making the public GitHub copy:

### The 2-Pass Rule
1. **Pass 1 (Accuracy & Missing Steps):** Always worth running — catches wrong flags, missing maintenance steps, and real gotchas.
2. **Pass 2 (Final Edge-Case Check):** Only worth running if Pass 1 added major sections — catches shell mismatches or cross-section inconsistencies.
3. **Pass 3+ → Stop and lock it in.** Save to Joplin, then run the **Personal → Public** scrub *once* (don't re-grade the scrubbed copy in another loop).

### The Keep-vs-Ignore Filter
Only edit a guide if a suggestion falls in the **Apply** column:

| Apply (Real Value) | Ignore (Stop Signal / Churn) |
| :--- | :--- |
| Fixes a wrong CLI flag, broken command, or `cmd` vs. PowerShell mismatch | Rephrasing sentences that are already clear |
| Prevents a security leak, lockout, or data loss (e.g., `.git/hooks`, secret in git history) | Stylistic nitpicks (quoting paths without spaces, replacing `mkdir` with verbose syntax) |
| Adds a genuinely missing lifecycle step (updates, token expiry, cold start) | Moving the same lines back and forth between sections |
| Fixes actual broken rendering (e.g., broken Joplin `:/` links, swallowed `<tag>` in Mermaid) | Micro-tweaking formatting or hardcoding endpoints that change over time |

> **Rule of thumb:** The moment a review only produces items from the right column, **stop editing** and move to Section 4.

---

## 4. Step-by-Step: Personal → Public Checklist

### Step 1 — Export & Clean Up Filenames
- Export the note from Joplin as **MD - Markdown** *(not JEX)*.
- Use **lowercase `kebab-case.md`** filenames (no spaces, parentheses, or numbering prefixes like `0)` or `4)`).
- Fix any **truncated Joplin export filenames** (Joplin caps long titles around 50 characters).
- Skip any `(OLDER VERSION)` or scratch copies.

### Step 2 — Scrub All Personal & Sensitive Info
Replace every personal value with clear placeholders **before** the file ever enters your public repo folder:

| Personal Info to Remove | Replace With |
| :--- | :--- |
| Windows username / paths (`C:\Users\<you>\...`, `C:\Github\...`) | `C:\path\to\project` (and `/c/path/to/project` in Linux/WSL/VM) |
| Full name & email (even GitHub `noreply` emails) | `<Your Name>`, `<your-email>` |
| GitHub username & private repo names | `<your-github-user>`, `<your-repo>` |
| API keys, PATs, passwords, webhooks, `.env` values | `<YOUR_API_KEY>` *(never commit real secrets!)* |
| Personal token labels, device/Wi-Fi names, hostnames | Generic names (e.g., `my-token`, `my-server`) |
| Private LAN IPs (`192.168.x.x`, `10.x.x.x`), Tailscale IPs, personal domains | `<SERVER_IP>` (or RFC 5737 dummy `203.0.113.10`), `example.com` |
| Hardware serial numbers, USB Device Instance IDs, MAC addresses | Generic placeholders (e.g., `SERIAL_PLACEHOLDER`, `00:11:22:33:44:55`) |
| Personal Cloud / Cryptomator companion pointers (`**Cloud Companion:**`, personal cloud folder paths, encrypted vault names) | Remove the entire companion line *(and any leftover `---` divider right above it)* |

#### Quick Leak Check (Run in Windows PowerShell Before Committing)
Edit the pattern list with your own username/name/email/folders and run this on the public file:

```powershell
Get-ChildItem -Recurse -Filter *.md | Select-String `
  -Pattern "yourname|yourusername|@hotmail|@gmail|noreply\.github|C:\\Users\\|\b10\.\d{1,3}\.\d{1,3}\.|172\.(1[6-9]|2\d|3[01])\.|192\.168\.|100\.(6[4-9]|[7-9]\d|1[01]\d|12[0-7])\.|ghp_|github_pat_|AIza|sk-|AKIA[0-9A-Z]{16}|xox[baprs]-|BEGIN .*PRIVATE KEY|feed=[0-9a-f]{20,}|api\.token|glpat-|Bearer |DATABASE_URL=|password=|\bf[cd][0-9a-f]{2}:|discord\.com/api/webhooks|Cloud Companion|my_vault|my_cloud_folder|:/[0-9a-f]{32}|_resources/"
```

- **Goal:** Zero matches returned.

### Step 3 — Adapt for First-Time Readers
- **Add a quick prerequisites callout at the top** (OS requirements, tools needed, and a reminder to replace `<placeholders>`).
- **Reorder for newcomers:** In personal runbooks, *Everyday Workflow* goes near the top; in public guides, put **First-Time Setup** before *Everyday Workflow* so readers can follow top-to-bottom.
- **Check shell consistency:** Clearly label blocks that require **PowerShell** vs. `cmd` vs. **Linux bash**.

### Step 4 — Verify GitHub Markdown & Rendering
- **Broken Joplin links:** Search for `:/` or `_resources/` (catches `_resources/`, `../_resources/`, and deeper nested exports) — Joplin internal note links and local image attachments won't work on GitHub unless you copy the images into an `assets/` folder or remove the links.
- **Mermaid diagrams:**
  - Use **forward slashes** inside quoted Windows paths (`"C:/path/to/folder"`) to avoid backslash escape bugs.
  - Escape angle-bracket placeholders inside Mermaid labels as `&lt;placeholder&gt;` so Mermaid doesn't swallow them as unknown HTML tags.
- **Nested lists under numbered steps:** Use **3 spaces** (`   - `) under `1. ` so GitHub renders sub-bullets properly.
- **Preview before pushing:** Preview in VS Code / Antigravity IDE (`Ctrl+Shift+V`) or check the rendered page on GitHub right after pushing.

### Step 5 — Add to Your Public Repo & Push
> [!CAUTION]
> **Never commit an unscrubbed personal file first and "clean it up in a second commit."** Git preserves every previous commit in history — anyone can still read the original version. Always scrub first, verify zero matches, *then* copy into the public repo and commit.

- **Repo guardrail (`.gitignore`):** Keep `*_private.md`, `*.jex`, `_resources/`, and `.env` in your repo's `.gitignore` so `git add .` can never stage raw Joplin exports or local secrets.

1. Copy the verified public file into the right category folder in `tech-guides/`.
2. Add a clickable link + 1-line description for it in `tech-guides/README.md`.
3. Verify your local Git commit identity doesn't expose your personal email (`git config user.email` — set your GitHub `noreply` email if you want privacy in public commit metadata), then review the exact diff before pushing:
   ```powershell
   git add .
   git status
   git diff --cached
   git commit -m "Add <guide-name> guide"
   git push
   ```

---

## 5. Using This File With an AI Agent (2-Stage Workflow)

Keep this file in your working folder and tell any AI agent: **"Follow `turn-personal-notes-into-public-github-guides.md`."**

### Stage 1 — Drafting & Polishing the Personal Guide
- Tell the agent to create/improve your **personal guide** (for Joplin).
- **Agent rules:**
  - Verify commands/flags against real CLI docs/help whenever possible.
  - When asked whether a note belongs in the public repo, evaluate it against the **Publish Gate** (Section 2) before polishing or scrubbing.
  - Apply at most **2 polish passes** using the **Keep-vs-Ignore Filter** (Section 3).
  - Actively call **🛑 Stop** if review feedback turns into nitpicks or churn.
  - **Wait** — do **not** generate the public GitHub copy until explicitly asked.

### Quick External AI Grading Prompts (Optional Pass 1 / Final Check)
*(OPSEC: Always scrub any sensitive personal details before pasting into an external AI chat.)*

**Personal guide:**
```text
Grade this tech guide (/100) strictly on technical accuracy, safety, and real missing gotchas. Skip style nitpicks — list only Must-Fix, Worth-Adding (write "None" if spotless), and a Verdict (Lock it in vs. Fix first).
```

**Public GitHub copy:**
```text
Grade this public GitHub guide (/100) strictly on technical accuracy, safety, real missing gotchas, and leaked secrets, PII, or local paths/hostnames. Skip style nitpicks — list only Must-Fix, Worth-Adding (write "None" if spotless), and a Verdict (Ready to push vs. Fix first).
```

### Stage 2 — Generating the Public Copy (One-Shot)
When you are happy with the personal guide, tell the agent: **"Make it ready for public."** *(Or paste the prompt below in any chat):*

```text
Convert this personal guide into a public, shareable GitHub Markdown guide (<name>_public.md):
1. Scrub all personal details (my name, email, GitHub username, local Windows paths,
   private repo/token/device names, IPs, personal cloud/vault companion pointers, and any
   secrets) into clear placeholders — or remove companion lines entirely.
2. Move First-Time Setup / Prerequisites near the top for new readers.
3. Clean up any Joplin export artifacts (broken internal links, truncated titles,
   Mermaid angle-bracket placeholders -> &lt;...&gt;, 3-space nested lists).
4. Keep every command technically accurate — do not invent flags or remove useful gotchas.
5. Run a leak-check scan on the output for any remaining personal names, usernames, emails,
   local Windows paths (`C:\Users\...`), private/Tailscale IPs (`10.x.x.x`, `192.168.*`,
   `100.64.0.0/10`), `Cloud Companion` / personal cloud or vault paths, broken Joplin links
   (`:/<32-hex-id>`, `_resources/`), or token prefixes (`ghp_`, `github_pat_`, `AIza`, `sk-`)
   and confirm zero matches.
6. Stop after this one-shot pass (no extra grading loop).
```
