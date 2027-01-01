# Windows 10/11 — Fix Random Browser & Video Black Screens (MPO & Hybrid GPU)

**Last Reviewed:** 2027-01-01

Troubleshooting runbook for **intermittent 1–3 second black screens** in Chromium-based browsers (**Chrome**, **Brave**, **Edge**) during video playback, thumbnail hover previews, or heavy multi-tab sessions — especially on Windows 10/11 **hybrid laptops (Intel iGPU + NVIDIA/AMD dGPU)** or **mixed refresh-rate multi-monitor setups** (e.g., `60 Hz` internal panel + `144 Hz` external monitor).

> **Prerequisites & Scope:**
> - **OS:** Windows 10 or Windows 11 (requires **PowerShell as Administrator** for the `HKLM` registry fix, followed by a reboot).
> - **Keeps full GPU acceleration ON:** You do *not* need to permanently disable browser hardware acceleration.
> - **Safe & Reversible:** The primary fix sets a single `HKLM` registry DWORD (`OverlayTestMode = 5`, officially documented by NVIDIA as a workaround) and reverts cleanly in one command.
> - **Hardware sanity check:** Occasional blackouts that happen mainly in browsers/videos (with healthy RAM and no BSODs) are almost always a **Windows Multi-Plane Overlay (MPO) / compositor / driver handoff** issue, not failing GPU hardware.

---

## 1. Symptom Triage (Pinpoint Which Pipeline Is Failing)

Before changing settings, note **which screen(s)** actually go black during a flicker:

| What Goes Black | Most Likely Cause | Start With |
| :--- | :--- | :--- |
| **Only the internal laptop screen** *(external monitor stays fine)* | **Windows MPO** on the Intel iGPU, or **Intel Panel Self Refresh (PSR)** on the internal eDP panel | **Section 3 (Disable MPO)** → **Fallback #1 (Intel PSR)** |
| **Both screens for 1–3 seconds** | GPU driver timeout & recovery (**`Kernel_141` / TDR**), MPO plane deadlock, or cross-GPU contention | **Section 3 (Disable MPO)** → **Fallback #2 (Pin GPU)** |
| **Only the external HDMI monitor** | HDMI 2.0 bandwidth ceiling (e.g., `1440p @ 144 Hz`) or **HDCP** handshake drop during DRM video | **Section 3 (Disable MPO)** → **Fallback #5 (`120 Hz` / DP)** |
| **Only inside the browser window** | Browser GPU process reset / Chromium renderer (`Skia Graphite` / ANGLE) | **Fallback #3 (`#skia-graphite`)** → **Fallback #6 (Accel test)** |

---

## 2. Quick Diagnostics (Read-Only PowerShell Checks)

Run these read-only checks in a normal **PowerShell** window to look for silent GPU driver resets (`Kernel_141`), inspect mixed refresh rates, and check whether Windows MPO is currently enabled:

```powershell
# 1. Check Windows Error Reporting & LiveKernelReports for GPU driver timeout resets (Kernel_141 / WATCHDOG)
Get-ChildItem 'C:\ProgramData\Microsoft\Windows\WER\ReportArchive' -Directory -ErrorAction SilentlyContinue |
  Where-Object { $_.Name -match '^Kernel_(141|117|1a8)|LiveKernel' } |
  Sort-Object LastWriteTime -Descending |
  Select-Object -First 10 LastWriteTime, Name | Format-Table -AutoSize

Get-ChildItem 'C:\Windows\LiveKernelReports\WATCHDOG' -File -ErrorAction SilentlyContinue |
  Sort-Object LastWriteTime -Descending |
  Select-Object -First 10 LastWriteTime, Name | Format-Table -AutoSize

# 2. Check System Event Log for Display driver TDR recoveries (Event ID 4101)
Get-WinEvent -FilterHashtable @{LogName='System'; Id=4101} -MaxEvents 10 -ErrorAction SilentlyContinue |
  Select-Object TimeCreated, Id, ProviderName | Format-Table -AutoSize

# 3. List active GPUs, driver versions, resolutions & refresh rates
Get-CimInstance Win32_VideoController |
  Select-Object Name, DriverVersion, CurrentHorizontalResolution, CurrentVerticalResolution, CurrentRefreshRate |
  Format-Table -AutoSize

# 4. Check current DWM MPO override keys
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\Dwm' -Name OverlayTestMode, OverlayMinFPS -ErrorAction SilentlyContinue |
  Select-Object OverlayTestMode, OverlayMinFPS
```

> **Note:** `Kernel_141` (`VIDEO_ENGINE_TIMEOUT_DETECTED`) and System Event ID `4101` corroborate a >2-second GPU engine hang and silent driver reset (TDR) without a full blue screen — though driver regressions, unstable overclocks, or bad cables/docks can trigger the same events. To check adapter MPO capability, run `dxdiag`, click **Save All Information**, and inspect **`MPO MaxPlanes`** under each display adapter *(capability reporting, not live proof that `OverlayTestMode` took effect)*.

---

## 3. Primary Fix — Disable Windows MPO (`OverlayTestMode = 5`)

### Why This Works
By default, Windows uses **Multi-Plane Overlay (MPO)** to assign videos and certain browser elements their own dedicated hardware "layers" directly on the GPU instead of letting Desktop Window Manager (DWM) blend everything into one frame. When you start/pause videos, hover over previews, or switch between heavy tabs across mismatched GPUs or refresh rates, Windows rapidly promotes and demotes those overlay layers — frequently stalling or desyncing on older NVIDIA/Intel drivers and hybrid Optimus laptops.

Setting `OverlayTestMode = 5` instructs Windows DWM to skip separate hardware overlay layers and composite everything normally. The trade-off is negligible (~1–2% extra GPU work during video playback, with full hardware acceleration and gaming FPS preserved).

### Option A — PowerShell (Run as Administrator)

```powershell
# 1. Back up the current Dwm key to Desktop first
$backup = Join-Path ([Environment]::GetFolderPath('Desktop')) 'hklm-dwm-backup.reg'
reg export "HKLM\SOFTWARE\Microsoft\Windows\Dwm" $backup /y

# 2. Apply (requires Administrator, then REBOOT):
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Dwm" -Name "OverlayTestMode" -Value 5 -PropertyType DWord -Force

# 3. Verify value is set to 5:
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Dwm" -Name "OverlayTestMode"
```

**Revert / Undo (Run PowerShell as Administrator, then reboot):**

```powershell
Remove-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Dwm" -Name "OverlayTestMode", "OverlayMinFPS" -ErrorAction SilentlyContinue
```

> **Windows 11 `24H2` / `25H2+` Caveat:** On newer Windows 11 builds (WDDM 3.2+), `OverlayTestMode = 5` resolves many browser/video blackouts, though major feature updates or clean driver reinstalls can change DWM behavior — re-verify the key if flickers ever return. If `OverlayTestMode = 5` alone is inconsistent on `24H2+`, try toggling **Optimizations for windowed games** OFF (*Settings → System → Display → Graphics → Default graphics settings*) or pairing `OverlayMinFPS = 0` (`DWORD`) in the same `Dwm` key before moving to Section 5. Avoid more aggressive `GraphicsDrivers` overlay-disable registry hacks (`DisableOverlays`) unless strictly necessary, as they carry higher DX12/game compatibility risk.

### Option B — Manual Registry Editor (`regedit`)
1. Press `Win + R`, type `regedit`, and accept the UAC prompt.
2. Navigate to `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Dwm`.
3. Right-click empty space → **New → DWORD (32-bit) Value** → name it `OverlayTestMode`.
4. Double-click `OverlayTestMode`, set **Value data** to **`5`** (Hexadecimal or Decimal), and click **OK**.
5. **Restart Windows** so DWM loads without MPO.

### Post-Reboot 2-Minute Stress Test
1. Open your browser on your high-refresh monitor with **15–20+ tabs**.
2. Play a `1080p60` / `1440p60` video (YouTube/Twitch), scrub the timeline, hover over video previews, and toggle **Fullscreen ↔ Windowed** several times.
3. Drag a playing video tab between monitors and `Alt + Tab` rapidly between your browser, chat apps, and the desktop.

---

## 4. Note on Outdated Chromium `#use-angle` Guides

Many older troubleshooting threads recommend opening `chrome://flags/#use-angle` (or `brave://flags/#use-angle`) and changing the ANGLE backend to **`OpenGL`** or **`D3D9`**.

- Newer Chromium builds have **removed** `D3D9` (and `OpenGL` on Windows), typically leaving only **`Default`**, **`D3D11`**, and **`D3D11 WARP`** *(check your active backend and flags in `chrome://gpu` / `brave://gpu`)*.
- **Leave `#use-angle` on `Default`.** Do **not** switch to **`D3D11 WARP`** for everyday use — WARP is Microsoft's CPU software rasterizer and will make scrolling and video playback noticeably sluggish.

---

## 5. Ordered Fallback Steps (Only If Black Screens Recur After Reboot)

If disabling Windows MPO alone did not eliminate the blackouts, test these one at a time in order:

1. **Disable Intel Panel Self Refresh (PSR) *(top next try if only the internal laptop screen blacks out)*:**
   - Open **Intel Graphics Command Center** → **System → Power** → set **Panel Self Refresh** to **OFF** for both **Plugged In** and **On Battery**.
   - PSR caches static frames on internal eDP laptop panels; transitions back to live video/scrolling are a classic cause of 1–2s single-screen blackouts on Intel hybrid laptops in Windows 11.
2. **Pin the browser to the GPU wired to your main browsing monitor:**
   - Go to **Settings → System → Display → Graphics** → **Add desktop app** → select your browser executable (e.g., `C:\path\to\browser.exe`).
   - Match the GPU that physically drives the display you browse on (check in **Settings → System → Display → Advanced display** or NVIDIA Control Panel → *Configure Surround, PhysX*): many laptop HDMI/DP ports are wired directly to the **dGPU** (or controlled by a MUX switch), while internal screens and some USB-C docks route through the **iGPU**. Pinning to the *wrong* GPU can add extra cross-adapter copy overhead instead of removing it.
3. **Disable Skia Graphite in Chromium-based browsers *(flag availability varies by version)*:**
   - Open `chrome://flags/#skia-graphite` (or `brave://flags/#skia-graphite`) → if present, set to **`Disabled`** and relaunch *(verify in `chrome://gpu` / `brave://gpu`)*.
   - Keeps full hardware acceleration while falling back from the newer Dawn/Graphite renderer to the mature Ganesh D3D11 path.
4. **Reduce continuous background GPU compositor load:**
   - If you run animated desktop wallpaper software (e.g., Lively Wallpaper), enable **Pause on focused/fullscreen app** and set the multi-monitor pause rule to **All Screen(s)** so secondary displays stop decoding video while you work on your primary monitor.
   - Disable unused background screen-capture overlays (such as Instant Replay / Desktop Capture in GPU overlay software).
5. **External HDMI 2.0 / HDCP check *(only if just the external monitor blacks out)*:**
   - External-only blackouts during DRM video playback are frequently caused by **EDID / HDCP re-authentication**, a marginal cable/dock (or DSC quirk), or pushing **HDMI 2.0** near its bandwidth ceiling at `2560×1440 @ 144 Hz` (uncompressed 8-bit RGB, without DSC). Test dropping the monitor from **`144 Hz → 120 Hz`**, swapping to a **DisplayPort / Mini-DP** cable, or disabling Adaptive-Sync/FreeSync for windowed apps.
6. **Quick 1-minute isolation test & clean GPU driver reinstall:**
   - Temporarily turn **Use graphics acceleration when available** OFF in your browser's system settings. If black screens vanish completely, it confirms the issue is in the GPU/driver/browser pipeline rather than a failing panel or cable.
   - If `Kernel_141` / Event ID `4101` timeouts still persist after MPO, PSR, and browser checks, roll back a recent driver update or clean-reinstall both iGPU and dGPU drivers (e.g., via **DDU** in Safe Mode).
