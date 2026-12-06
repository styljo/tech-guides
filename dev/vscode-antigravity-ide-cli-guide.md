# VS Code, Antigravity IDE & Antigravity CLI (`agy`) Guide

**Last Reviewed:** 2026-12-06

A practical Windows reference covering **VS Code**, **Antigravity IDE**, **Antigravity CLI (`agy`)**, Joplin `Ctrl+E` Markdown editing, extension syncing, and daily PowerShell workflows.

---

## 1. Quick Overview & Default Windows Paths

| Tool | Executable / CLI Command | User Settings File | Extensions / Plugins Location | Best Used For |
| :--- | :--- | :--- | :--- | :--- |
| **VS Code** | `%LOCALAPPDATA%\Programs\Microsoft VS Code\Code.exe`<br>CLI: `code` *(in `PATH`)* | `%APPDATA%\Code\User\settings.json` | `%USERPROFILE%\.vscode\extensions` | Lightweight coding, fast Joplin `Ctrl+E` editing, classic editor workflow |
| **Antigravity IDE** | `%LOCALAPPDATA%\Programs\Antigravity IDE\Antigravity IDE.exe`<br>CLI: `antigravity-ide` *(in `PATH`)* | `%APPDATA%\Antigravity IDE\User\settings.json` | `%USERPROFILE%\.antigravity-ide\extensions` | AI-first IDE coding with Tab autocomplete, Inline Command (`Ctrl+I`), Sidebar Agent, and inline diffs |
| **Antigravity CLI (`agy`)** | `agy.exe`<br>CLI: `agy` *(in `PATH`)* | `%USERPROFILE%\.gemini\antigravity-cli\settings.json` | Plugins via `agy plugin` & skills in `~/.agents/` / `.agents/` | Fast terminal-first agent tasks, automation/scripting (`-p`), headless workflows, MCP & plugin management |

---

## 2. VS Code Guide

### Opening Settings
- **JSON settings (fastest):** Press `Ctrl+Shift+P` → type `Preferences: Open User Settings (JSON)` → **Enter**.
- **Settings UI:** Press `Ctrl+,` (then click the **Open Settings (JSON)** page icon in the top-right corner to view raw JSON).

### Essential VS Code CLI Commands (`code`)
```powershell
# Open current folder or specific file
code .
code .\notes.md

# Open a file as a tab in your existing VS Code window
code --reuse-window .\notes.md

# Open side-by-side diff between two files
code --diff fileA.md fileB.md

# Manage extensions
code --list-extensions --show-versions
code --install-extension yzhang.markdown-all-in-one
code --uninstall-extension <publisher.extension>
```

### Joplin `Ctrl+E` Setup in VS Code
1. In Joplin: **Tools → Options → General → Text editor command**:
   - **Path:** Click **Browse** and select `Code.exe` inside `%LOCALAPPDATA%\Programs\Microsoft VS Code\` *(Joplin requires an expanded full path rather than `%LOCALAPPDATA%`; point directly to `Code.exe`, not `code.cmd`, to avoid flashing terminal windows)*.
   - **Arguments:** `--reuse-window`
2. Press **`Ctrl+E`** on any Joplin note to open it in VS Code.
3. Press **`Ctrl+S`** to push changes live back into Joplin; click **Stop watching** (or press `Ctrl+E` again) in Joplin when finished.
   - *Gotcha:* Don't rename/move the temporary `.md` file or edit the note inside Joplin while the yellow *"Watching file..."* bar is active, or your edits can overwrite each other.

### Useful Markdown & Table Extensions + `settings.json` Tuning
- **Markdown All in One (`yzhang.markdown-all-in-one`):**
  - `Ctrl+B` / `Ctrl+I` — Bold / Italic
  - `Alt+C` — Toggle task checkbox (`- [ ]` ↔ `- [x]`)
  - `Enter` inside a list or checklist — Auto-continues the next item
  - `Ctrl+Shift+P` → `Markdown All in One: Create Table of Contents`
- **Markdown Table (`TakumiI.markdowntable`):**
  - `Tab` / `Shift+Tab` — Jump to next/previous cell and auto-align pipes (`|`)
  - `Enter` inside a table — Insert a new aligned row below
  - `Ctrl+Shift+P` → `Markdown Table: Format` — Align an entire existing table cleanly
- **Why tuning `markdownlint.config` + `[markdown]` helps for Joplin notes:**
  - `"editor.formatOnSave": false` prevents Prettier from silently rewriting Joplin notes on save.
  - `"editor.wordWrap": "on"` wraps long paragraphs cleanly.
  - Disabling `MD012`, `MD013`, `MD033`, and `MD041` stops `markdownlint` + `Error Lens` from flagging casual note formatting (blank lines, >80-char lines, inline HTML, and notes without a top `#` heading).

  Portable snippet for any fresh VS Code or Antigravity IDE `settings.json`:
  ```json
  "markdownlint.config": {
    "MD012": false,
    "MD013": false,
    "MD033": false,
    "MD041": false
  },
  "[markdown]": {
    "editor.defaultFormatter": "vscode.markdown-language-features",
    "editor.formatOnSave": false,
    "editor.wordWrap": "on"
  }
  ```

---

## 3. Antigravity IDE Guide

Antigravity IDE is built on VS Code (so your shortcuts, extensions, and `settings.json` conventions carry right over) and adds native AI-first workflows.

### Opening Settings & Using Its CLI
- **Open `settings.json`:** Press `Ctrl+Shift+P` → `Preferences: Open User Settings (JSON)`, or `Ctrl+,` → click **Open Settings (JSON)** in the top right.
- **File path:** `%APPDATA%\Antigravity IDE\User\settings.json`
- **CLI command:** `antigravity-ide` *(resolving to `%LOCALAPPDATA%\Programs\Antigravity IDE\bin\antigravity-ide.cmd`)*
  ```powershell
  antigravity-ide .
  antigravity-ide --reuse-window .\file.md
  antigravity-ide --list-extensions --show-versions
  ```

### Core AI Modalities in Antigravity IDE
1. **Antigravity Tab (Passive Autocomplete)**
   - Context-aware insertions, deletions, multi-line **Supercomplete** diffs, **Tab to Jump** (next edit location), and **Tab to Import**.
   - **Controls:** `Tab` to accept, `Esc` to dismiss, `Ctrl+→` to accept word-by-word.
2. **Inline Command (`Ctrl+I`)**
   - Highlight code and press **`Ctrl+I`** to refactor, fix, explain, or document only that selection.
   - Press **`Ctrl+I`** without a selection to generate new code at the cursor.
3. **Sidebar Chat & Agent Mode**
   - Use **Chat** for Q&A and architecture discussion, **Planning Mode** to review a step-by-step plan before edits, and **Agent Mode** for multi-file edits, terminal commands, web search, and MCP tools.
4. **Editor UI Helpers**
   - **Inline Code Lenses** above functions/classes for quick actions (*Refactor*, *Write Tests*, *Explain*).
   - **Visual Diff Overlays** to accept/reject proposed edits directly in the editor.
   - **Diagnostic Auto-Fix** from inline errors or the Problems pane.
5. **Workspace Customizations**
   - Place project-specific rules, skills, and plugins inside `<project-root>\.agents\` — Antigravity IDE discovers them automatically.

### Using Antigravity IDE as Joplin's External Editor (`Ctrl+E`)
If you prefer Joplin notes to open in Antigravity IDE instead of VS Code:
- **Path:** Browse to `Antigravity IDE.exe` inside `%LOCALAPPDATA%\Programs\Antigravity IDE\` *(use the full expanded path in Joplin)*.
- **Arguments:** `--reuse-window`
- Keep the same `markdownlint.config` and `[markdown]` (`"editor.formatOnSave": false`) block from Section 2 in Antigravity IDE's `settings.json` so Joplin notes aren't auto-formatted on save.

---

## 4. Antigravity CLI (`agy`) Guide

`agy` is the terminal-first interface for Antigravity — ideal for quick tasks, headless scripting, and managing models, MCP servers, and plugins.

### Daily Usage
```powershell
# Start an interactive TUI session in the current directory
agy

# Continue your most recent conversation
agy -c
# (or resume a specific conversation ID)
agy --conversation <conversation-id>

# Start an interactive session with an initial prompt
agy -i "Audit this repo's dependencies and summarize risks"

# One-shot non-interactive print mode (great for scripts/pipes)
git diff --staged | agy -p "Summarize these changes in 5 bullets"

# Exit the interactive TUI
# Press Ctrl+D twice, or type /exit or /quit
```

### Key CLI Flags
| Flag | What It Does |
| :--- | :--- |
| `-c`, `--continue` | Resume the most recent conversation |
| `-p`, `--print` | Run a single prompt non-interactively and print the result |
| `-i`, `--prompt-interactive` | Run an initial prompt and stay in interactive mode |
| `--mode <mode>` | Execution mode: `plan`, `accept-edits`, or `auto` *(avoid `auto` on untrusted repos)* |
| `--model <name>` | Override the model for this session |
| `--effort <level>` | Reasoning effort: `low`, `medium`, `high`, `xhigh`, or `max` |
| `--add-dir <path>` | Add extra directories to the workspace (repeatable) |
| `--sandbox` | Run with terminal sandbox restrictions enabled |
| `--output-format <fmt>` | Output format in print mode: `text`, `json`, or `stream-json` |
| `--json-schema <schema>` | Enforce structured JSON output in print mode |
| `--settings <json\|path>` | Temporary session-only settings override (never saved) |
| `--remote-control` | Start with remote control enabled |

### Useful Subcommands
```powershell
agy models              # List available models
agy agents              # List available agents
agy mcp                 # Manage MCP servers (add, remove, list, enable, disable)
agy plugin              # Manage plugins (install, uninstall, list, enable, disable)
agy remote-control      # Manage remote-control daemon (start, status, stop)
agy update              # Update the agy CLI
agy changelog           # Show recent release notes
agy help                # Show subcommand help
```

### Useful Interactive Slash Commands (Inside `agy`)
Type `/help` inside `agy` to see all live commands. Common ones include:
- `/plan` — Enter careful step-by-step planning before execution
- `/compact` — Summarize conversation history to free up context window
- `/goal` — Thorough, persistent mode for long-running goals
- `/schedule` — Run recurring tasks or one-shot timers
- `/learn` — Persist corrections or workflow lessons for future tasks
- `/boost` — Deep thinking, multi-perspective planning, and rigorous verification
- `/exit` or `/quit` — Leave the CLI

### Common `agy` Configuration Options
Location: `%USERPROFILE%\.gemini\antigravity-cli\settings.json`

Commonly customized keys include:
- **`colorScheme`**: TUI color theme (e.g., `"tokyo night"`)
- **`model`**: Default model name for new sessions (list options via `agy models`)
- **`statusLine`**: Optional custom PowerShell/shell status bar script
- **`trustedWorkspaces`**: Pre-approved directories that skip workspace trust prompts on launch *(scope strictly to personal/vetted folders — never a broad parent like `C:\projects`)*

---

## 5. Syncing Extensions & Settings Between VS Code & Antigravity IDE

### Export, Batch-Install & Mirror Extensions (PowerShell)
*(Keep backed-up `settings.json` files out of public repos — third-party extensions occasionally write tokens or local paths into them.)*

```powershell
# 1. Save a BOM-free backup of your VS Code extensions & both settings.json files
code --list-extensions | Out-File -Encoding ascii .\extensions.txt
Copy-Item "$env:APPDATA\Code\User\settings.json" .\vscode-settings.json
Copy-Item "$env:APPDATA\Antigravity IDE\User\settings.json" .\agy-ide-settings.json

# 2. Batch-install from extensions.txt on a fresh PC (set $cli to "code" or "antigravity-ide")
$cli = "code"
Get-Content .\extensions.txt | Where-Object { $_.Trim() } | ForEach-Object {
  & $cli --install-extension $_.Trim()
}

# 3. Or mirror extensions from VS Code into Antigravity IDE
# (Security note: Antigravity uses Open VSX — review extensions.txt & verify publishers first
#  so you don't install squatted/unverified Open VSX namespaces; Microsoft-exclusive extensions
#  like Pylance or Remote-* will also fail on Open VSX)
code --list-extensions | ForEach-Object { antigravity-ide --install-extension $_ }
```

### Compare Installed Extensions Between VS Code & Antigravity IDE
```powershell
$vscode = @(code --list-extensions | Sort-Object)
$agyIde = @(antigravity-ide --list-extensions | Sort-Object)
Compare-Object $vscode $agyIde
```
- `<=` means installed only in **VS Code**
- `=>` means installed only in **Antigravity IDE**

### Diff Your Two `settings.json` Files Side-by-Side
```powershell
code --diff "$env:APPDATA\Code\User\settings.json" "$env:APPDATA\Antigravity IDE\User\settings.json"
```
*(Or replace `code` with `antigravity-ide` to open the diff inside Antigravity IDE.)*
