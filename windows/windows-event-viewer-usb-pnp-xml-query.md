# Windows Event Viewer Custom XML Query (Track USB PnP Events)

**Last Updated:** 2026-12-29

> **Prerequisites:**
> - Windows 10 / 11 (works in both **Event Viewer** GUI and **PowerShell** via `Get-WinEvent -FilterXml`).
> - Replace the `<PLACEHOLDER>` device instance path below with your own device's path from Device Manager, escaping **every `&` as `&amp;`** inside the XML.

Custom **Event Viewer** XML filter targeting `Microsoft-Windows-Kernel-PnP/Configuration` and `System` (`Microsoft-Windows-UserPnp`) to track configuration, start, driver, and removal events for a specific USB device by `DeviceInstanceId` / `DeviceInstanceID`.

---

## 1. Find Your Device Instance Path

1. Open **Device Manager** → right-click the target USB device → **Properties** → **Details** tab.
2. Under **Property**, select **Device instance path** and copy the value.
3. Replace **every `&` with `&amp;`** before pasting it into both `<Select>` lines below *(raw `&` breaks Event Viewer XML validation)*.

> **Tip:** `USBSTOR\...` tracks storage-level events; use the parent `USB\VID_...` instance path *(find via Device Manager → **View → Devices by connection**)* when troubleshooting low-level connection or enumeration failures before Windows mounts the drive. Note that USB devices **without a hardware serial number** get port-dependent instance paths (e.g., `6&...&0&2`), so plugging them into a different USB port changes the ID and won't match an exact-path query.

---

## 2. Event Viewer GUI Setup

1. Open **Event Viewer** (`Win + R` → `eventvwr.msc`).
2. Click **Action → Create Custom View...** → switch to the **XML** tab.
3. Check **Edit query manually**, paste the XML below (with your escaped device instance path), and click **OK**.

```xml
<QueryList>
  <Query Id="0" Path="Microsoft-Windows-Kernel-PnP/Configuration">
    <Select Path="Microsoft-Windows-Kernel-PnP/Configuration">*[System/Provider[@Name='Microsoft-Windows-Kernel-PnP'] and EventData/Data[@Name='DeviceInstanceId']='USBSTOR\DISK&amp;VEN_EXAMPLE&amp;PROD_USB_DEVICE&amp;REV_1.0\SERIAL_PLACEHOLDER&amp;0']</Select>
    <Select Path="System">*[System/Provider[@Name='Microsoft-Windows-UserPnp'] and UserData/*/DeviceInstanceID='USBSTOR\DISK&amp;VEN_EXAMPLE&amp;PROD_USB_DEVICE&amp;REV_1.0\SERIAL_PLACEHOLDER&amp;0']</Select>
  </Query>
</QueryList>
```

---

## 3. PowerShell Alternative (`Get-WinEvent -FilterXml`)

Run the exact same `<QueryList>` directly from **Windows PowerShell** or **PowerShell 7+** without opening Event Viewer:

```powershell
$xml = @'
<QueryList>
  <Query Id="0" Path="Microsoft-Windows-Kernel-PnP/Configuration">
    <Select Path="Microsoft-Windows-Kernel-PnP/Configuration">*[System/Provider[@Name='Microsoft-Windows-Kernel-PnP'] and EventData/Data[@Name='DeviceInstanceId']='USBSTOR\DISK&amp;VEN_EXAMPLE&amp;PROD_USB_DEVICE&amp;REV_1.0\SERIAL_PLACEHOLDER&amp;0']</Select>
    <Select Path="System">*[System/Provider[@Name='Microsoft-Windows-UserPnp'] and UserData/*/DeviceInstanceID='USBSTOR\DISK&amp;VEN_EXAMPLE&amp;PROD_USB_DEVICE&amp;REV_1.0\SERIAL_PLACEHOLDER&amp;0']</Select>
  </Query>
</QueryList>
'@
# Note: prints "No events were found" if 0 events match (do not silence with -ErrorAction SilentlyContinue while testing, or invalid XML errors will be hidden)
Get-WinEvent -FilterXml $xml | Select-Object TimeCreated, Id, ProviderName, Message
```

*(Note: `Kernel-PnP/Configuration` uses `DeviceInstanceId` while `UserPnp` uses `DeviceInstanceID` — keep the exact schema casing in each `<Select>` line.)*

---

## 4. Common Event IDs

- **400 / 410** (`Kernel-PnP`): Device configured / started
- **411** (`Kernel-PnP`): Device had a problem starting (driver/enumeration error)
- **420** (`Kernel-PnP`): Device deleted *(fires when a device node is uninstalled/deleted, **not** on every routine USB unplug)*
- **20001 / 20003** (`UserPnp`): Driver management / service installation

> **Need routine USB unplug timestamps?** Live plug/unplug events (**2003 / 2100 / 2102**) are logged under `Applications and Services Logs → Microsoft → Windows → DriverFrameworks-UserMode → Operational`, which is **disabled by default** on Windows 10/11 (run Event Viewer **as Administrator** → right-click → **Enable Log** first if you need routine disconnect history, and disable it again afterward since it can be verbose on busy systems).
