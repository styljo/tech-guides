# Joplin Maintenance & Health Check

## Monthly 1-Minute Routine

- **Tools > Note attachments** → sort by **Size** and check the top 5 rows for accidental large files (> 5–10 MB).
- Keep **Tools > Options > Note > Resize large images** on **Always resize**.
- Keep **Trash** & **Note History** at **14 days** and **Backup** at **24h / Keep 7 / Only on change**.
- Paste web pages with `Ctrl+Shift+V` (plain text) or **Clip simplified page**.

## Full Broken-Link & 0-Byte Resource Check (Windows PowerShell)

1. Run **File > Export all > MD - Markdown** into a temporary folder (e.g., `Desktop\export_check`).
2. Close `broken_links_full.csv` in Excel if it's open from a previous run (Excel locks open CSV files on Windows), then open **PowerShell**, update `$folder` if needed, and run:

```powershell
$folder = "$env:USERPROFILE\Desktop\export_check".TrimEnd('\')   # <-- change to your export folder
$root   = "\\?\$folder"
$resDir = "$root\_resources"
$csvOut = "$env:USERPROFILE\Desktop\broken_links_full.csv"

# Explicit case-insensitive dictionary (matches Windows NTFS) + supports nested _resources
$resSizes = New-Object 'System.Collections.Generic.Dictionary[string,long]' ([System.StringComparer]::OrdinalIgnoreCase)
if ([System.IO.Directory]::Exists($resDir)) {
  [System.IO.Directory]::EnumerateFiles($resDir, '*', 'AllDirectories') | ForEach-Object {
    $relRes = $_.Substring($resDir.Length + 1).Replace('\', '/')
    $resSizes[$relRes] = (New-Object System.IO.FileInfo $_).Length
  }
}

# Separate patterns so spaces and parentheses inside HTML quotes or Markdown links don't truncate
$htmlResRx = '(?:src|href)=["''][^"'']*_resources/([^"'']+)["'']'
$mdResRx   = '\]\([^)\r\n]*_resources/((?:[^()\r\n]|\([^()\r\n]*\))+)\)'

$results = [System.IO.Directory]::EnumerateFiles($root, '*.md', 'AllDirectories') | ForEach-Object {
  $relNote = $_.Substring($root.Length + 1)
  $i = 0
  foreach ($line in [System.IO.File]::ReadAllLines($_)) {
    $i++

    # 1. Unresolved Joplin internal IDs (broken/unmapped note or resource links Joplin couldn't rewrite on export)
    foreach ($m in [regex]::Matches($line, ':/[0-9a-f]{32}')) {
      [PSCustomObject]@{ Type = 'UnresolvedID'; Note = $relNote; Line = $i; Target = $m.Value }
    }

    # 2. Local _resources links (missing files or 0-byte files)
    $targets = New-Object System.Collections.Generic.List[string]
    foreach ($m in [regex]::Matches($line, $htmlResRx)) { $targets.Add($m.Groups[1].Value) }
    foreach ($m in [regex]::Matches($line, $mdResRx))   { $targets.Add($m.Groups[1].Value) }
    foreach ($raw in $targets) {
      $clean = (($raw -replace '\s+["''].*$', '') -split '[#?]', 2)[0]
      try { $fn = [System.Net.WebUtility]::HtmlDecode([uri]::UnescapeDataString($clean)) }
      catch { $fn = [System.Net.WebUtility]::HtmlDecode($clean) }
      if (-not $resSizes.ContainsKey($fn)) {
        [PSCustomObject]@{ Type = 'MissingResourceFile'; Note = $relNote; Line = $i; Target = $fn }
      } elseif ($resSizes[$fn] -eq 0) {
        [PSCustomObject]@{ Type = 'Empty0ByteFile'; Note = $relNote; Line = $i; Target = $fn }
      }
    }

    # 3. External Web Images
    foreach ($m in [regex]::Matches($line, '(!\[[^\]]*\]\(https?://[^)]+\)|<img[^>]+src=["'']https?://[^"'']+["''])')) {
      [PSCustomObject]@{ Type = 'ExternalWebImage'; Note = $relNote; Line = $i; Target = $m.Value }
    }
  }
}

$results = @($results)
$csvEnc  = if ($PSVersionTable.PSVersion.Major -ge 7) { 'utf8BOM' } else { 'UTF8' }   # UTF-8 with BOM so Excel displays non-ASCII filenames cleanly
if ($results.Count -gt 0) {
  $results | Export-Csv $csvOut -NoTypeInformation -Encoding $csvEnc
} else {
  'Type,Note,Line,Target' | Set-Content $csvOut -Encoding $csvEnc
}
Write-Output "Done: $($results.Count) items written to $csvOut"
```

3. Open **`broken_links_full.csv`** on your Desktop (opens cleanly in Excel with non-ASCII/Greek filenames intact and filterable by `Type`), then delete the temporary export folder when done.

### CSV `Type` Legend

| `Type`                | What It Means                                                                               |
| --------------------- | ------------------------------------------------------------------------------------------- |
| `UnresolvedID`        | Broken/unmapped Joplin internal link (`:/<32-hex-id>`) that couldn't be rewritten on export |
| `MissingResourceFile` | Note links to a file in `_resources/` that doesn't exist in the export                      |
| `Empty0ByteFile`      | Referenced attachment exists in `_resources/` but is `0 bytes` (corrupted/empty)            |
| `ExternalWebImage`    | Image loaded from an external `http(s)://` URL instead of saved locally in Joplin           |
