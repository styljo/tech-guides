# Windows 10/11 Registry UI Colors Guide (Classic Windows & Inactive Title Bars)

**Last Reviewed:** 2026-12-05

Customize two classic Windows UI colors via `HKCU` Registry tweaks (no administrator rights required):
1. **Classic Win32 window & highlight backgrounds** (`HKCU\Control Panel\Colors`) — soften harsh pure-white classic panels for eye-strain relief.
2. **Inactive window title bar color** (`HKCU\SOFTWARE\Microsoft\Windows\DWM`) — keep unfocused title bars dark or accented instead of pale grey/white.

> **Important Scope & Caveats:**
> - **Limitations:** Both tweaks apply primarily to **classic Win32 apps, system dialogs, and standard DWM-framed windows**. Modern Windows 10/11 UWP/WinUI apps, Dark Mode XAML views, browsers with custom themes, and Electron apps draw their own palettes and may ignore these values.
> - **Windows Themes overwrite `Control Panel\Colors`:** Switching themes under **Settings → Personalization → Themes** resets Part 1 back to theme defaults.
> - **Safe & Reversible:** Both edits only touch your current user hive (`HKEY_CURRENT_USER`), and every script below backs up the key to your Desktop first.

---

## Part 1 — Classic Window & Highlight Background Colors (`Control Panel\Colors`)

All values inside `HKEY_CURRENT_USER\Control Panel\Colors` are **`REG_SZ` (String)** entries formatted as **space-separated decimal `R G B`** (`0`–`255` — **not** hex):

| Target Area | String Value Name | Default RGB | Notes |
| :--- | :--- | :---: | :--- |
| **Classic App / Window Backgrounds** | `Window` | `255 255 255` | Primary target for classic Win32 windows, dialogs & legacy panels *(text defaults to black via `WindowText = 0 0 0` — if you pick a dark custom `Window` color, also adjust `WindowText` to keep text readable)* |
| **Desktop Solid Background** | `Background` | `0 0 0` | Only visible when no wallpaper is active (Solid Color background) |
| **Selected Item Highlight** | `Hilight` *(note spelling!)* | `0 120 215` | Background color of selected text/items *(Microsoft spells both `Hilight` and `HilightText` with no `gh` — adjust `HilightText` too if using a light highlight background)* |

### Option 1A — Quick PowerShell Backup, Apply & Revert

Run in a normal PowerShell window *(no admin rights required; uses `[Environment]::GetFolderPath('Desktop')` so redirected/cloud-synced Desktop folders work cleanly)*:

```powershell
# 1. Back up current colors to Desktop first
$backup = Join-Path ([Environment]::GetFolderPath('Desktop')) 'colors-backup.reg'
reg export "HKCU\Control Panel\Colors" $backup /y

# 2. Apply Soft Sage/Grey eye-strain-relief background to classic Win32 windows
Set-ItemProperty -Path 'HKCU:\Control Panel\Colors' -Name 'Window' -Value '168 178 158'
```

**Revert `Window` back to standard Windows White:**

```powershell
Set-ItemProperty -Path 'HKCU:\Control Panel\Colors' -Name 'Window' -Value '255 255 255'
# Or restore the full backup created above:
# $backup = Join-Path ([Environment]::GetFolderPath('Desktop')) 'colors-backup.reg'
# reg import $backup
```

**Sign out and back in** (or restart Windows) for all classic apps and system dialogs to load the updated colors.

### Option 1B — Manual Registry Editor (`regedit`) Steps

1. Press `Win + R`, type `regedit`, and press **Enter**.
2. Paste into the address bar: `HKEY_CURRENT_USER\Control Panel\Colors`.
3. Right-click the `Colors` folder in the left pane → **Export** to save a quick `.reg` backup.
4. Double-click the target string value (e.g., **`Window`**), enter your space-separated **`R G B`** value from the table below, and click **OK**.
5. **Sign out and back in** (or restart Windows) to apply.

### Reference RGB Presets (`R G B` Decimal)

| Preset Name | `R G B` Value | Use Case |
| :--- | :---: | :--- |
| **Standard White *(Default)*** | `255 255 255` | Factory Windows classic window background |
| **Light Grey** | `210 210 210` | Neutral muted grey (cuts glare without tint) |
| **Soft Grey / Sage *(Eye Strain Relief)*** | `168 178 158` | Deeper muted sage-grey for long reading/work sessions |
| **Light Green *(Eye Strain Relief)*** | `198 208 188` | Soft muted green eye-protection tint |
| **Classic Eye-Care Green (`#C7EDCC`)** | `199 237 204` | Brighter classic pea-green preset (high contrast with black text) |
| **Default Selection Blue** | `0 120 215` | Factory Windows `Hilight` value |

---

## Part 2 — Inactive Window Title Bar Color (`DWM`)

> **Required Windows Setting:** Windows only reads `AccentColorInactive` when **Settings → Personalization → Colors → Show accent color on title bars and window borders** is **ON** (`ColorPrevalence = 1` in the same DWM key). If that toggle is off, this value is ignored *(enabling it also applies your Windows Accent Color to active title bars instead of default Dark/Light Mica)*.

### Option 2A — Quick PowerShell Backup, Apply & Revert

Run in a normal PowerShell window *(no admin rights required)*:

```powershell
# 1. Back up current DWM settings to Desktop first (if the key already exists)
$dwm = 'HKCU:\SOFTWARE\Microsoft\Windows\DWM'
$backup = Join-Path ([Environment]::GetFolderPath('Desktop')) 'dwm-backup.reg'
if (Test-Path $dwm) { reg export "HKCU\SOFTWARE\Microsoft\Windows\DWM" $backup /y }

# 2. Enable title-bar accent colors and set inactive title bars to Black (0x000000)
New-Item -Path $dwm -Force | Out-Null
New-ItemProperty -Path $dwm -Name 'ColorPrevalence'     -PropertyType DWord -Value 1        -Force | Out-Null
New-ItemProperty -Path $dwm -Name 'AccentColorInactive' -PropertyType DWord -Value 0x000000 -Force | Out-Null
```

**Revert to Windows default:**

```powershell
Remove-ItemProperty -Path 'HKCU:\SOFTWARE\Microsoft\Windows\DWM' -Name 'AccentColorInactive' -ErrorAction SilentlyContinue
# Optional: also disable colored active title bars (full rollback)
# Set-ItemProperty -Path 'HKCU:\SOFTWARE\Microsoft\Windows\DWM' -Name 'ColorPrevalence' -Value 0
```

**Sign out and back in** (or restart Windows) for all open apps to pick up the change *(toggling the title-bar accent switch off and back on in Settings also previews the change immediately on standard Win32 windows)*.

### Option 2B — Manual Registry Editor (`regedit`) Steps

1. Press `Win + R`, type `regedit`, and press **Enter**.
2. Paste into the address bar: `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\DWM`.
3. Right-click the `DWM` folder → **Export** to save a `.reg` backup.
4. Right-click empty space in the right pane → **New → DWORD (32-bit) Value** → name it `AccentColorInactive`.
5. Double-click `AccentColorInactive`, set **Base** to **Hexadecimal**, and set **Value data** to **`0`** *(Black)* — or another `BBGGRR` hex color below.
6. Confirm **`ColorPrevalence`** in the same key is set to **`1`** *(or turn **Show accent color on title bars and window borders** ON in Windows Settings)*.
7. **Sign out and back in** (or restart) to apply cleanly across DWM.

### Choosing Custom DWM Colors (`BBGGRR` Byte Order)

Windows `DWM` stores colors in **reversed `BBGGRR` (Blue-Green-Red)** hex order rather than standard HTML **`RRGGBB`**:

| Desired Color | Standard HTML (`RRGGBB`) | Registry Hex (`BBGGRR`) |
| :--- | :---: | :---: |
| **Pure Black** | `000000` | `0` *(or `000000`)* |
| **Dark Charcoal** | `2B2B2B` | `2B2B2B` |
| **Dark Slate Blue** | `203048` | `483020` |
| **Pure Red** | `FF0000` | `0000FF` |
| **Pure Blue** | `0000FF` | `FF0000` |

**Conversion rule:** Take any 6-digit HTML hex color (`RR GG BB`), swap the first pair (`RR`) and last pair (`BB`), and enter the resulting `BBGGRR` value in Hexadecimal mode.
