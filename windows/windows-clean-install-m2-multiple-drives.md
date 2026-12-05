# Format Windows with M.2 SSD + Multiple Drives (Disk Order Caution)

**Last Reviewed:** 2026-12-05

> **Critical Warning:** Before installing Windows onto an M.2 SSD when other SATA HDDs/SSDs are connected, **physically disconnect all other drives** (unplug the SATA data cables) so only the target M.2 SSD is attached. *(For secondary M.2 NVMe drives on multi-slot boards, disable them in BIOS/UEFI if supported, or remove them temporarily. If any secondary drive uses **BitLocker** or Windows **Device Encryption**, confirm its 48-digit recovery key is backed up — e.g., at `https://account.microsoft.com/devices/recoverykey` — before formatting or changing BIOS/TPM settings.)*

---

## Why This Matters

- **Controller Enumeration:** Windows Setup often enumerates SATA controllers before NVMe/PCIe lanes, so your target M.2 SSD may appear as `Disk 2` (or shifted disk numbers) while secondary SATA drives take `Disk 0` and `Disk 1`.
- **Bootloader Hijacking:** If another drive with an existing EFI System Partition stays connected, Windows Setup can place the new boot files onto that secondary drive instead of the M.2 SSD. Unplugging the secondary drive later will make Windows unbootable.
- **Data Loss Prevention:** Disconnecting secondary drives eliminates the risk of accidentally wiping the wrong `Disk 0` during setup.

---

## Step-by-Step Workflow

1. **Power off, unplug & drain:** Switch off the PSU, unplug the power cable, and hold the case power button for 5 seconds. Disconnect the **SATA data cables** from all secondary drives *(and disable/remove extra M.2 drives)*.
2. **Check BIOS/UEFI & boot the Windows USB installer:** Confirm **UEFI mode** is enabled (**CSM/Legacy disabled**), storage mode is **AHCI** (not RAID/IRST unless required — on 11th+ Gen Intel boards, if your M.2 drive does not appear in Windows Setup, disable **Intel VMD** in BIOS or load the Intel RST/VMD driver from USB), and **TPM 2.0 + Secure Boot** are enabled for Windows 11. *(Optional sanity check: press `Shift + F10` → `diskpart` → `list disk` to verify only your target M.2 SSD and the Windows USB installer appear — identify your M.2 SSD by its **Size**.)*
3. **Clean target drive:** Delete all existing partitions on the lone M.2 drive until it shows only **Unallocated Space**, then select it and click **Next**. *(If Windows Setup refuses to delete a protected partition, press `Shift + F10` → `diskpart` → `list disk` → `select disk <N>` → `detail disk` to confirm the drive's model/bus is **NVMe** and not your **USB** installer before running instantaneous, non-prompting `clean` → `convert gpt`, then close the prompt and click **Refresh**.)*
4. **Verify clean single-drive layout** in **Disk Management** after Windows boots:
   ```text
   Windows 10 (2004+) / Windows 11 (GPT):
     Partition 1 - EFI System Partition (100 MB FAT32 - boot files)
     Partition 2 - MSR (Microsoft Reserved - 16 MB, hidden in Disk Management)
     Partition 3 - Primary (Windows C: NTFS)
     Partition 4 - Recovery (WinRE)
   (Note: Older Windows 10 builds placed Recovery as Partition 1.)
   ```
5. **Power down, unplug the PSU power cable & reconnect** your secondary HDDs/SSDs as pure storage *(if a reconnected SATA drive doesn't appear, check your motherboard manual — populating an M.2 slot often shares lanes with and disables specific SATA ports such as `SATA_5`/`SATA_6`)*.
6. **Check BIOS/UEFI Boot Priority** on first reboot to confirm `Windows Boot Manager` on the M.2 SSD is #1 *(if a reconnected secondary drive still has an old Windows EFI partition, remove it later after backing up data via `diskpart` → `list disk` → `select disk <secondary>` → `list partition` → verify it is the old ~100 MB System partition → `select partition <M>` → `delete partition override`)*.
7. **Fast Post-Format App Setup:** Use **[Ninite](https://ninite.com/)** *(or `winget`)* to batch-install your core freeware apps silently with zero bundled bloatware.

---

## Reference Threads

- [Tom's Hardware — Does it matter which SATA ports I use?](https://forums.tomshardware.com/threads/does-it-matter-which-sata-ports-i-use.1428511/)
- [Tom's Hardware — Accidentally deleted MSR Reserved partition](https://forums.tomshardware.com/threads/stupidly-delete-partition-msr-reserved-please-help.2841308/)
