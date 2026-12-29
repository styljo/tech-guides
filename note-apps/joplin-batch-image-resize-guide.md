# Joplin Batch Image Resize Guide (PowerShell + Attaché plugin)

**Last Reviewed:** 2026-12-06

Safely batch-resize oversized images already stored in Joplin on **Windows** (using Windows PowerShell 5.1 / PowerShell on Windows + `System.Drawing`) without breaking links, losing tags/timestamps, or corrupting sync.

> **Golden Rules**
>
> - **Always make a `.jex` backup first.**
> - **Never edit or resize files directly inside `%USERPROFILE%\.config\joplin-desktop\resources\`.** Joplin caches file sizes in its database—editing files there directly causes sync errors.
> - **Keep exact filenames and extensions** (`.jpg` stays `.jpg`, `.jpeg` stays `.jpeg`, `.png` stays `.png`) so the **Attaché** plugin matches every Joplin resource ID cleanly.

---

## Step 1: Make a Safety Backup

1.  In Joplin desktop, go to **File > Export all > JEX - Joplin Export File**.
2.  Save the backup (e.g. `before_resize.jex`) somewhere safe outside Joplin.

---

## Step 2: Copy Oversized Images to a Staging Folder

This script is **read-only** on Joplin—it only _copies_ `.jpg`, `.jpeg`, and `.png` files `>= 1 MB` into a **non-cloud-synced, user-private local temp folder** (`%LOCALAPPDATA%\Temp\joplin_resize\staging_resize`) so private receipts/documents are neither uploaded in plaintext by OneDrive Desktop sync nor readable by other local Windows accounts.  
_(Change `1MB` to `500KB` if you want to include smaller images too.)_

```powershell
$src = "$env:USERPROFILE\.config\joplin-desktop\resources"
$dst = "$env:LOCALAPPDATA\Temp\joplin_resize\staging_resize"
New-Item -ItemType Directory -Force -Path $dst | Out-Null

$imgs = Get-ChildItem $src -File | Where-Object {
  $_.Extension -match '^\.(jpg|jpeg|png)$' -and $_.Length -ge 1MB
}
$imgs | Copy-Item -Destination $dst

Write-Output "Copied $($imgs.Count) images totaling $([math]::Round(($imgs | Measure-Object Length -Sum).Sum / 1MB, 1)) MB"
```

---

## Step 3: Batch-Resize Into `%LOCALAPPDATA%\Temp\joplin_resize\staging_resized`

What this script does:

- Reads from `%LOCALAPPDATA%\Temp\joplin_resize\staging_resize` and writes resized copies to `%LOCALAPPDATA%\Temp\joplin_resize\staging_resized` (originals remain untouched for side-by-side comparison).
- Applies all 8 EXIF orientation flags so vertical phone photos never flip sideways.
- Caps **JPG/JPEG** at max **`1920 px`** (longest side) at **Quality `82`**, and **PNG** at max **`1600 px`** (keeping `.png`) — smaller images are never upscaled.
- Uses `HighQualityBicubic` + `TileFlipXY` to prevent faint 1px edge halos.
- Uses `try / finally` so file handles are always released cleanly.
- Skips any file that doesn't shrink by at least **10%** _(tightly compressed lossless PNGs are often skipped automatically)_.

```powershell
Add-Type -AssemblyName System.Drawing
$inDir  = "$env:LOCALAPPDATA\Temp\joplin_resize\staging_resize"
$outDir = "$env:LOCALAPPDATA\Temp\joplin_resize\staging_resized"
New-Item -ItemType Directory -Force -Path $outDir | Out-Null
Remove-Item "$outDir\*" -Force -ErrorAction SilentlyContinue

$jpegCodec = [System.Drawing.Imaging.ImageCodecInfo]::GetImageEncoders() | Where-Object MimeType -eq 'image/jpeg'
$encParams = New-Object System.Drawing.Imaging.EncoderParameters(1)
$encParams.Param[0] = New-Object System.Drawing.Imaging.EncoderParameter([System.Drawing.Imaging.Encoder]::Quality, [long]82)

$beforeBytes = 0L; $afterBytes = 0L; $savedCount = 0; $skippedCount = 0
$validExts = @('.jpg', '.jpeg', '.png')

foreach ($f in Get-ChildItem $inDir -File) {
  if ($validExts -notcontains $f.Extension.ToLowerInvariant()) {
    $skippedCount++
    continue
  }

  $img = $null; $bmp = $null; $g = $null; $attr = $null
  try {
    $img = [System.Drawing.Image]::FromFile($f.FullName)

    if ($img.PropertyIdList -contains 274) {
      $orient = [BitConverter]::ToUInt16($img.GetPropertyItem(274).Value, 0)
      $flipType = switch ($orient) {
        2 { [System.Drawing.RotateFlipType]::RotateNoneFlipX }
        3 { [System.Drawing.RotateFlipType]::Rotate180FlipNone }
        4 { [System.Drawing.RotateFlipType]::Rotate180FlipX }
        5 { [System.Drawing.RotateFlipType]::Rotate90FlipX }
        6 { [System.Drawing.RotateFlipType]::Rotate90FlipNone }
        7 { [System.Drawing.RotateFlipType]::Rotate270FlipX }
        8 { [System.Drawing.RotateFlipType]::Rotate270FlipNone }
        default { [System.Drawing.RotateFlipType]::RotateNoneFlipNone }
      }
      if ($flipType -ne [System.Drawing.RotateFlipType]::RotateNoneFlipNone) {
        $img.RotateFlip($flipType)
      }
    }

    $isPng  = ($f.Extension -ieq '.png')
    $maxDim = if ($isPng) { 1600 } else { 1920 }
    $w = $img.Width; $h = $img.Height

    if ($w -gt $maxDim -or $h -gt $maxDim) {
      $ratio = [Math]::Min($maxDim / $w, $maxDim / $h)
      $nw = [int][Math]::Round($w * $ratio)
      $nh = [int][Math]::Round($h * $ratio)
    } else {
      $nw = $w; $nh = $h
    }

    $bmp = New-Object System.Drawing.Bitmap($nw, $nh)
    $bmp.SetResolution($img.HorizontalResolution, $img.VerticalResolution)

    $g = [System.Drawing.Graphics]::FromImage($bmp)
    $g.InterpolationMode  = [System.Drawing.Drawing2D.InterpolationMode]::HighQualityBicubic
    $g.SmoothingMode      = [System.Drawing.Drawing2D.SmoothingMode]::HighQuality
    $g.PixelOffsetMode    = [System.Drawing.Drawing2D.PixelOffsetMode]::HighQuality
    $g.CompositingQuality = [System.Drawing.Drawing2D.CompositingQuality]::HighQuality

    $attr = New-Object System.Drawing.Imaging.ImageAttributes
    $attr.SetWrapMode([System.Drawing.Drawing2D.WrapMode]::TileFlipXY)
    $destRect = New-Object System.Drawing.Rectangle(0, 0, $nw, $nh)
    $g.DrawImage($img, $destRect, 0, 0, $w, $h, [System.Drawing.GraphicsUnit]::Pixel, $attr)

    $outPath = Join-Path $outDir $f.Name

    if ($isPng) {
      $bmp.Save($outPath, [System.Drawing.Imaging.ImageFormat]::Png)
    } else {
      $bmp.Save($outPath, $jpegCodec, $encParams)
    }

    $newLen = (Get-Item $outPath).Length
    if ($newLen -lt ($f.Length * 0.90)) {
      $beforeBytes += $f.Length
      $afterBytes  += $newLen
      $savedCount++
    } else {
      Remove-Item $outPath -Force
      $skippedCount++
    }
  } catch {
    Write-Warning "Skipped $($f.Name): $_"
    $skippedCount++
  } finally {
    if ($attr) { $attr.Dispose() }
    if ($g)    { $g.Dispose() }
    if ($bmp)  { $bmp.Dispose() }
    if ($img)  { $img.Dispose() }
  }
}

Write-Output "Resized: $savedCount files | Skipped (already optimal): $skippedCount"
Write-Output "Before: $([math]::Round($beforeBytes/1MB,1)) MB -> After: $([math]::Round($afterBytes/1MB,1)) MB (Saved: $([math]::Round(($beforeBytes-$afterBytes)/1MB,1)) MB)"
```

### Quality Check Before Replacing

Open 3–4 resized images in `%LOCALAPPDATA%\Temp\joplin_resize\staging_resized` (especially any receipts, slides, or documents with small text) and verify they look sharp and upright.

---

## Step 4: Replace Resources Safely Inside Joplin (**Attaché** Plugin)

### Setup (One Time)

1.  Go to **Tools > Options > Plugins**, search **`Attaché`**, install it, and restart Joplin.
2.  Go to **Tools > Options > Attaché**:
    - Set **Path** to an empty dedicated local folder (e.g., `%LOCALAPPDATA%\Temp\joplin_resize\attache_folder`).
    - Keep **Run on start and after sync** turned **OFF** so you control when it runs.
    - Restart Joplin once so Attaché creates its 2 tracking subfolders inside that folder. **Leave those 2 subfolders untouched.**

### Two-Round Replacement Workflow

_(Tip: Test with **1 non-critical photo** first before copying the full batch into Attaché's root folder — exact menu labels may vary slightly by Attaché version.)_

1.  Copy your resized image(s) from `%LOCALAPPDATA%\Temp\joplin_resize\staging_resized` into the **root** of your Attaché folder (not inside its 2 subfolders).
2.  **Round 1 (Delete old heavy versions):**
    - Click **Tools > Attaché - Replace/update attachments**.
    - Attaché removes the old attachments and moves your files into its Step 1 tracking subfolder _(notes will temporarily show missing-image placeholders—this is normal)_.
    - Click **Synchronise** in Joplin and wait for sync to finish completely.
3.  **Round 2 (Upload resized versions with the exact same IDs):**
    - Click **Tools > Attaché - Replace/update attachments** a **second time**.
    - Click **Synchronise** again and wait for sync to finish.
4.  **Verify:**
    - Open a few notes (switch to another note and back if preview needs refreshing) and confirm the photos render properly.
    - Open **Tools > Note attachments** and sort by **Size** to confirm the heavy images are now tiny.

---

## Step 5: Cleanup

1.  Once verified on desktop (and mobile, if used), uninstall **Attaché** under **Tools > Options > Plugins** (optional, keeps Joplin lean).
2.  Delete the temporary working folder (`%LOCALAPPDATA%\Temp\joplin_resize\`).
3.  Keep `before_resize.jex` safely in your backup folder until you're 100% happy with everything.
