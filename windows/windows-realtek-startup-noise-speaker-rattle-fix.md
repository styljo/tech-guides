# Windows 10/11 — Fix Realtek Startup Noise & Laptop Speaker Rattle (HD Audio & FxSound)

**Last Reviewed:** 2027-01-01

Practical troubleshooting runbook for two common audio problems on aging Windows 10/11 laptops:
1. **1–2 second static, pop, or crackle at boot/login** (even through 3.5 mm headsets) caused by legacy OEM **Realtek HDA** drivers initializing on modern Windows 11 builds.
2. **Rattling or buzzing built-in laptop speakers during videos** (while headsets and external speakers sound clean) caused by worn speaker cones/surrounds receiving raw low-bass frequencies.

> **Prerequisites & Scope:**
> - **OS:** Windows 10 or Windows 11 (requires **Administrator** privileges for Device Manager driver switching and `Set-Service`). Includes a short **Linux (PipeWire + EasyEffects)** section for the physical speaker rattle fix.
> - **Non-Destructive & Reversible:** Keep the OEM Realtek driver inactive in Windows DriverStore — do **not** delete it. Leaving it installed has no resident background overhead and gives you a 10-second rollback in Device Manager.
> - **Headset-Friendly:** **FxSound** (`[FOSS]`, AGPL-3.0) runs as an optional toggleable layer — turn it **ON** for built-in laptop speakers and **OFF** (1 click) for headsets or external speakers.

---

## 1. Symptom Triage

| Symptom | Most Likely Cause | Go To |
| :--- | :--- | :--- |
| **1–2s noise/pop at startup on both speakers & 3.5 mm headset**, often returning after a major Windows update | Legacy OEM **Realtek HDA** driver boot & combo-jack pin initialization on Windows 11 | **Section 3:** Switch to Microsoft inbox **`High Definition Audio Device`** + disable leftover Realtek services |
| **Built-in speakers buzz/rattle on videos (especially bass & high volume)** while headsets/external speakers sound clean | Physical cone/surround wear on aging internal speakers (or OEM B&O/Waves/Nahimic APO clipping — simply toggling Enhancements off inside OEM apps often doesn't stick, with crackling returning after some time, new video streams, reboots, or Windows updates) | **Section 4:** Use **`[FOSS]` FxSound** with a low-bass cut EQ (`< 250 Hz`) + sweep tuning *(inspect speaker mounts/foam if hardware rattle persists across all volumes)* |
| **Both headsets & speakers distort during playback** | Corrupt OEM APO enhancement DLL or sample-rate mismatch | Turn **Audio enhancements → Off** in Sound Settings & switch to `High Definition Audio Device` |

---

## 2. Quick Read-Only Diagnostics (PowerShell)

Run these read-only checks in a normal **PowerShell** window to capture your baseline audio driver versions, endpoints, and leftover Realtek services/processes:

```powershell
# 1. Check active audio drivers, versions, and install dates
Get-PnpDevice -Class MEDIA | Where-Object { $_.Status -eq 'OK' -and $_.FriendlyName -match 'Audio|Realtek' } | ForEach-Object {
  $id = $_.InstanceId
  [PSCustomObject]@{
    Device        = $_.FriendlyName
    DriverVersion = (Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_DriverVersion').Data
    DriverDate    = (Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_DriverDate').Data
    InstallDate   = (Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_InstallDate').Data
  }
} | Format-Table -AutoSize

# 2. Check active audio endpoints (Speakers / Headphones / Mics)
Get-PnpDevice -Class AudioEndpoint | Where-Object { $_.Status -eq 'OK' } |
  Select-Object FriendlyName, Status | Format-Table -AutoSize

# 3. Check for Realtek background services or tray apps
# Note: exact names vary by OEM package (e.g., RtkAudioService on legacy HDA vs. RtkAudioUniversalService on UAD)
Get-Service | Where-Object { $_.Name -match 'RtkAudio|Realtek' } | Select-Object Name, Status, StartType
Get-Process | Where-Object { $_.ProcessName -match '^(RtkAudio|RtkNGUI|RAVBg|RAVCpl)' } | Select-Object ProcessName, Id
```

---

## 3. Eliminate Startup Noise (Switch to Microsoft `High Definition Audio Device`)

### Step 1 — Switch the Driver in Device Manager (Keep Realtek Installed)
1. Press **`Win + X`** → **Device Manager**.
2. Expand **Sound, video and game controllers**.
3. Right-click **Realtek High Definition Audio** → **Update driver**.
4. Click **Browse my computer for drivers** → **Let me pick from a list of available drivers on my computer**.
5. With **Show compatible hardware** checked, select **`High Definition Audio Device`** *(Microsoft inbox driver)* → click **Next**. *(If it does not appear on strict OEM `.inf` packages, uncheck **Show compatible hardware** and pick **Microsoft → High Definition Audio Device**.)*
6. Click **Yes** on the **"Update Driver Warning"** dialog → **Close**.

> **Why keep the old Realtek driver in DriverStore?** Leaving it inactive has no resident background overhead and gives you an instant rollback in Device Manager. *(Major Windows feature updates or OEM driver tools can still occasionally restore Realtek — repeat this section or configure Windows driver-update policy if it recurs.)*

### Step 2 — Disable Leftover Realtek Startup & Service
Microsoft's `High Definition Audio Device` does not use Realtek's tray utility or background service:
1. Open **Task Manager → Startup apps** → disable **`Realtek HD Audio Manager`** (`RtkNGUI64.exe`) or any OEM Realtek audio control utility.
2. Run **PowerShell as Administrator** to stop and disable the orphaned Realtek service discovered in Section 2 *(replace `RtkAudioService` with `RtkAudioUniversalService` if your laptop uses UAD)*:
   ```powershell
   Stop-Service -Name 'RtkAudioService' -Force -ErrorAction SilentlyContinue
   Set-Service -Name 'RtkAudioService' -StartupType Disabled
   ```
3. **Restart Windows** (keep your 3.5 mm headset plugged in if that is how you normally boot).

### Step 3 — Verify Driver Switch Before Moving On
- Confirm the **1–2s startup noise is gone** on both internal speakers and headsets.
- Plug and unplug your **3.5 mm headset** once to verify automatic speaker ↔ headset output switching.
- Check **Settings → System → Sound → Input** to confirm the microphone meter moves normally *(switching away from Realtek HDA can drop OEM array-mic tuning or jack retasking on some laptops — verify mic gain and default communications device)*.
- On laptops with newer **Realtek UAD + OEM DSP apps** (Waves MaxxAudio, Nahimic, DTS, Dolby), if audio stays muted or distorted after switching drivers, set **Audio enhancements → Off** under the new `Speakers (High Definition Audio Device)` properties in Windows Sound Settings.

---

## 4. Eliminate Laptop Speaker Bass Rattle with FxSound (`[FOSS]`)

Microsoft's generic `High Definition Audio Device` outputs full-range raw audio (down to `20 Hz`) without OEM speaker high-pass filtering, which can make worn laptop speaker cones rattle on deep bass and high volume. **FxSound** (`fxsound2/fxsound-app`, AGPL-3.0) adds a clean, toggleable 10-band EQ without replacing your hardware audio driver.

> **How FxSound Routing Works:** FxSound installs a virtual playback endpoint (**`FxSound Speakers`**) and sets it as Windows' default output, then forwards processed audio to the hardware target you pick inside FxSound's top-right dropdown (e.g., `Speakers (High Definition Audio Device)`). Apps that pin a specific hardware output instead of **Windows Default** (such as Discord or some games) will bypass FxSound unless pointed to Windows Default or `FxSound Speakers`.

### Step 1 — Install FxSound
Install via **WinGet** (or a WinGet GUI like UniGetUI):

```powershell
winget install --id FxSound.FxSound -e
```

*(Skip optional "Bonus Presets" during setup to keep the preset dropdown clean.)*

### Step 2 — Dial In a Bass-Cut Anti-Rattle Preset (Reference Curve)
1. In FxSound's **top-right output dropdown**, select your built-in speaker endpoint (e.g., **`Speakers (High Definition Audio Device)`**).
2. Set the **left-side Effects** so nothing overdrives worn cones:
   - `Clarity`: **`2`**
   - `Ambience`: **`0`** · `Surround Sound`: **`0`** · `Dynamic Boost`: **`0`** · `Bass Boost`: **`0`**
3. Set the **10-Band EQ** *(vertical dots = loudness in dB; bottom circular knobs = center frequency in Hz)* using this tested starting curve:
   - **Low bass cut:** `62 Hz = -12` · `86 Hz = -12` · `200 Hz = -12` *(blocks cone-rattling low bass)*
   - **Mid-bass transition:** `450 Hz = -2` · `630 Hz = 0` *(avoids boxy voice resonance)*
   - **Vocal clarity lift:** `1.01 kHz = +1` · `2.00 kHz = +2` *(boosts speech intelligibility without heavy cone excursion)*
   - **Treble:** `3.44 kHz = 0` · `6.36 kHz = 0` · `13.00 kHz = 0`
4. Save it under a device-specific preset name (e.g., `Laptop Speakers (Anti-Rattle)`) and export the `.fac` backup file via `☰ → Export Presets`.

### Step 3 — Tune to Your Exact Speakers (30-Second Sweep Test)
Every laptop chassis resonates slightly differently:
1. Play a **`20Hz to 20kHz frequency sweep`** video starting at **~50–70% volume** *(step up cautiously only if needed so a deep sub-bass tone doesn't further damage a weakened speaker surround)* and watch the Hz readout on screen.
2. Wherever buzzing/rattling starts, pull the nearest EQ band down (or adjust the bottom frequency knob to center on the rattle frequency). If `200 Hz = -12 dB` sounds too thin on your speakers and they don't rattle above `120 Hz`, raise `200 Hz` back toward `-4` to `-6 dB`.
3. Validate with a deep bass build-up track (e.g., *Hans Zimmer – "Time"*) and a deep-voiced podcast/video.

### Everyday Usage Rule
- **Built-in laptop speakers:** Toggle FxSound's top-right **Power button ON** with your anti-rattle preset selected.
- **Headsets or external speakers:** Toggle FxSound's **Power button OFF** so they receive full, untouched bass.

### Linux Equivalent (PipeWire + EasyEffects)
- **Startup noise (Section 3):** Typically Windows-only; Linux uses the upstream kernel `snd_hda_intel` driver rather than legacy OEM Realtek HDA packages.
- **Physical speaker rattle (Section 4):** Still applies on Linux since worn speaker cones are hardware. Install **`[FOSS]` EasyEffects** (Flatpak bundles all required LSP equalizer plugins):
  ```bash
  flatpak install flathub com.github.wwmm.easyeffects
  ```
- Recreate the same `< 250 Hz` bass-cut EQ (or add a `200–250 Hz` High-Pass Filter) inside EasyEffects' **Output → Equalizer**, save the preset, and configure **Presets → Autoloading** so it activates automatically *only* on built-in speakers and stays bypassed on headphones.

---

## 5. Rollback & After-Update Notes

- **If a major Windows feature update restores Realtek:** Repeat **Section 3** (~30 seconds) and re-confirm the Realtek service is `Disabled`.
- **Full rollback to Realtek (if ever needed):**
  1. Open **Device Manager → Sound, video and game controllers → High Definition Audio Device → Update driver → Browse my computer → Let me pick**, and select **`Realtek High Definition Audio`**.
  2. Re-enable **`Realtek HD Audio Manager`** in **Task Manager → Startup apps**.
  3. Re-enable your Realtek service in **PowerShell (Admin)** *(substitute your service name if UAD)*:
     ```powershell
     Set-Service -Name 'RtkAudioService' -StartupType Automatic
     Start-Service -Name 'RtkAudioService'
     ```
  4. **Restart Windows.**
- **Remove the EQ layer (if no longer needed):** Run `winget uninstall --id FxSound.FxSound -e` on Windows (Windows automatically reverts default playback to your hardware speakers), or `flatpak uninstall com.github.wwmm.easyeffects` on Linux.
