# 05 — RAID 1 Testing, Disk Failure Simulation and Recovery

[← 04 — RAID 1 Configuration](04-RAID-1-MIRRORED-VOLUME-CONFIGURATION.md) | [README](../README.md) | [Next: 06 — RAID 0 vs RAID 1 and Validation →](06-RAID-0-VS-RAID-1-AND-VALIDATION.md)

This document covers the RAID 1 file system tests, the controlled disconnection of one mirror member, and the reattachment and **Import Foreign Disks** procedure.

> **Scope and limits.**
> * This was a controlled virtual disk **disconnection**, not a production-grade disaster-recovery test.
> * The recovery outcome documented here is **a successful disk import and volume recognition**. The post-import screenshots show two **Simple** volumes, not a Mirrored volume, so this lab does **not** demonstrate that mirror redundancy was re-established.
> * No resynchronisation status was captured and none is claimed.

---

## 1. Testing with PowerShell (before the failure)

| # | Command | Purpose | Result shown |
|---|---|---|---|
| 1 | `Get-Disk` | Inspect disks | Screenshot 63 |
| 2 | `Get-Volume -DriveLetter E` | Confirm label, file system, health, size | Screenshot 64 |
| 3 | `New-Item -Path E:\RAID1-Test -ItemType Directory` | Create a test directory | Screenshot 65 |
| 4 | `"RAID 1 mirror test successful" \| Out-File E:\RAID1-Test\test.txt` | Write a test file | Screenshot 65 |
| 5 | `Get-Content E:\RAID1-Test\test.txt` | Read the file back | Screenshot 66 |

`Test-Path` was also run, but its output was captured only later, during the failure state (screenshot 72).

![Screenshot 63 — raid1-testing](../images/raid1-testing/63-get-disk-output-os-disk-only.png)

*Screenshot 63 — Get-Disk output listing only Disk 0 (60 GB, GPT, Healthy, Online); the lab disks are not listed.*

`Get-Disk` again listed only Disk 0, the same as in the RAID 0 exercise. See the cmdlet-limitation note in [document 03, section 1.3](03-RAID-0-TESTING-FAILURE-AND-RESTORATION.md#13-get-disk-output-and-a-known-cmdlet-limitation).

![Screenshot 64 — raid1-testing](../images/raid1-testing/64-get-volume-raid1-lab.png)

*Screenshot 64 — Get-Volume -DriveLetter E: RAID1-LAB, NTFS, Fixed, Healthy, OK, 1.96 GB remaining of 1.98 GB.*

Observed: `RAID1-LAB`, NTFS, Healthy, OK, **1.96 GB** remaining of **1.98 GB**.

![Screenshot 65 — raid1-testing](../images/raid1-testing/65-new-item-and-out-file-raid1-test.png)

*Screenshot 65 — New-Item creates E:\RAID1-Test (LastWriteTime 12/5/2026 10:58 AM) and the string 'RAID 1 mirror test successful' is piped to Out-File E:\RAID1-Test\test.txt.*

![Screenshot 66 — raid1-testing](../images/raid1-testing/66-get-content-raid1-test-file.png)

*Screenshot 66 — Get-Content E:\RAID1-Test\test.txt returns 'RAID 1 mirror test successful'.*

Observed: the file content is `RAID 1 mirror test successful`.

---

## 2. Disk failure simulation

### 2.1 Procedure

1. The VM was powered off with **VMware Workstation's Power Off option** (screenshot 67), not a guest shutdown.
2. In Virtual Machine Settings the **second RAID lab virtual disk** was removed from the VM configuration. The `.vmdk` file was **not** deleted. Screenshot 68 shows the resulting device list: the 60 GB disk and a single 2 GB disk.
3. The VM was powered on and Disk Management and PowerShell were used to check the mirror.

![Screenshot 67 — raid1-failure-simulation](../images/raid1-failure-simulation/67-vmware-power-off-confirmation.png)

*Screenshot 67 — VMware Workstation 'Power Off' confirmation (Disk Management visible behind it with the mirror volume Healthy, 1.98 GB).*

![Screenshot 68 — raid1-failure-simulation](../images/raid1-failure-simulation/68-vm-settings-one-2gb-disk-remaining.png)

*Screenshot 68 — Virtual Machine Settings device list showing the 60 GB Hard Disk and only Hard Disk 2 (NVMe) 2 GB; the second lab disk has been removed from the VM.*

### 2.2 Disk Management during the failure

![Screenshot 69 — raid1-failure-simulation](../images/raid1-failure-simulation/69-disk-management-failed-redundancy.png)

*Screenshot 69 — Disk Management after power-on: RAID1-LAB (E:), Mirror, Dynamic, NTFS, Status 'Failed Redundancy' (warning icon), 1.98 GB capacity, 1.96 GB free. Disk 1 is Dynamic, Online, 'Failed Redundancy'. Only Disk 0 and Disk 1 appear in the visible disk map.*

![Screenshot 70 — raid1-failure-simulation](../images/raid1-failure-simulation/70-disk-map-disk1-failed-redundancy.png)

*Screenshot 70 — Crop of the disk map: Disk 1, Dynamic, 1.98 GB, Online, RAID1-LAB (E:) 1.98 GB NTFS 'Failed Redundancy'.*

Observed in Disk Management:

| Item | Observed |
|---|---|
| Volume | `RAID1-LAB (E:)`, Mirror, Dynamic, NTFS, status **Failed Redundancy** (warning icon), 1.98 GB, 1.96 GB free |
| Disk 1 | Dynamic, 1.98 GB, **Online**; volume status **Failed Redundancy** |
| Disk 2 | Not visible in the captured portion of the disk map (only Disk 0 and Disk 1 appear). **No "Missing" entry was captured for RAID 1**, so none is claimed. |

### 2.3 PowerShell during the failure

![Screenshot 71 — raid1-failure-simulation](../images/raid1-failure-simulation/71-get-volume-healthy-during-failure.png)

*Screenshot 71 — Get-Volume -DriveLetter E during the failure state: RAID1-LAB, NTFS, HealthStatus Healthy, OperationalStatus OK, 1.96 GB remaining of 1.98 GB.*

Observed: `Get-Volume -DriveLetter E` reported `HealthStatus` **Healthy**, `OperationalStatus` **OK**, 1.96 GB remaining of 1.98 GB.

![Screenshot 72 — raid1-failure-simulation](../images/raid1-failure-simulation/72-test-path-true-during-failure.png)

*Screenshot 72 — Test-Path "E:\RAID1-Test\test.txt" returns True.*

Observed: `Test-Path "E:\RAID1-Test\test.txt"` returned **`True`**.

![Screenshot 73 — raid1-failure-simulation](../images/raid1-failure-simulation/73-get-content-during-failure.png)

*Screenshot 73 — Get-Content "E:\RAID1-Test\test.txt" returns 'RAID 1 mirror test successful'.*

Observed: `Get-Content "E:\RAID1-Test\test.txt"` returned **`RAID 1 mirror test successful`**.

### 2.4 Explorer and Notepad during the failure

![Screenshot 74 — raid1-failure-simulation](../images/raid1-failure-simulation/74-explorer-raid1-lab-drive.png)

*Screenshot 74 — File Explorer This PC: RAID1-LAB (E:) with 1.96 GB free of 1.98 GB.*

![Screenshot 75 — raid1-failure-simulation](../images/raid1-failure-simulation/75-explorer-raid1-test-folder.png)

*Screenshot 75 — File Explorer on RAID1-LAB (E:) showing the RAID1-Test folder; Disk Management with a warning-icon volume is partly visible behind it.*

![Screenshot 76 — raid1-failure-simulation](../images/raid1-failure-simulation/76-explorer-test-file.png)

*Screenshot 76 — File Explorer inside E:\RAID1-Test showing test.txt (modified 12/5/2026 10:58).*

![Screenshot 77 — raid1-failure-simulation](../images/raid1-failure-simulation/77-notepad-test-file-contents.png)

*Screenshot 77 — test.txt opened in Notepad from E:\RAID1-Test, displaying 'RAID 1 mirror test successful'.*

This was the most important practical result of the RAID 1 exercise: with one member disconnected, the volume was still mounted as `E:` and the test file could be listed and read.

### 2.5 Why the volume stayed accessible *(general knowledge)*
Each member of a mirror holds a complete copy of the file system. With one member gone, Windows kept serving the volume from the surviving member (Disk 1). Redundancy was lost, which is exactly what Disk Management's **Failed Redundancy** status reports, but availability was not.

### 2.6 Volume-level health versus member-level condition

These two views disagreed, and the difference is worth stating precisely.

| Source | What it reported | What it tells you |
|---|---|---|
| `Get-Volume` (PowerShell) | `Healthy` / `OK` | The **volume** is mounted and its file system is accessible |
| Disk Management | `Failed Redundancy` on the mirror and on Disk 1 | The mirror has **lost a member**; the volume is running without its second copy |

* `Get-Volume`'s `Healthy` status describes the volume as Windows presents it to applications. It does **not** state that both mirror members are online and operating normally.
* Therefore the `Healthy` status in screenshots 71 and 64 must not be read as proof that the mirror was fully redundant during the failure simulation. **It was not**: Disk Management reports Failed Redundancy at the same time.
* Disk Management, the member-level view, is the source that identifies the degraded state. The status of Disk 2 itself is not shown in the captured screenshots for the failure phase.

---

## 3. Restoration: reattachment and Foreign Dynamic Disk import

### 3.1 Reattach the original virtual disk

1. The VM was powered off (screenshot 78 shows it powered off with Virtual Machine Settings open; no power-off confirmation was captured this time).
2. **Add… → Hard Disk → NVMe → Use an existing virtual disk**.
3. The original **`RAID-Lab-Disk2.vmdk`** was selected.
4. The VM was powered on.

![Screenshot 78 — raid1-restoration](../images/raid1-restoration/78-vm-powered-off-settings-one-2gb-disk.png)

*Screenshot 78 — VMware with the Windows Server 2022 VM powered off (Power on this virtual machine offered) and Virtual Machine Settings open: the device list shows the 60 GB Hard Disk and only Hard Disk 2 (NVMe) 2 GB.*

![Screenshot 79 — raid1-restoration](../images/raid1-restoration/79-disk-type-nvme.png)

*Screenshot 79 — Add Hardware Wizard, Select a Disk Type step, with NVMe (Recommended) selected.*

![Screenshot 80 — raid1-restoration](../images/raid1-restoration/80-use-existing-virtual-disk.png)

*Screenshot 80 — Select a Disk step with Use an existing virtual disk selected.*

![Screenshot 81 — raid1-restoration](../images/raid1-restoration/81-existing-disk-raid-lab-disk2.png)

*Screenshot 81 — Select an Existing Disk step with RAID-Lab-Disk2.vmdk entered as the existing disk file.*

### 3.2 Disk Management shows a Foreign disk

![Screenshot 82 — raid1-restoration](../images/raid1-restoration/82-disk-management-foreign-disk.png)

*Screenshot 82 — Disk Management after reattachment: RAID1-LAB (E:) still Mirror / Failed Redundancy on Disk 1; Disk 2 is listed as Dynamic and Foreign with a warning icon and no volume shown.*

Observed: `RAID1-LAB (E:)` still reported **Failed Redundancy** on Disk 1, and the reconnected **Disk 2** appeared as **Dynamic, Foreign**, with a warning icon and no volume displayed.

#### What a Foreign Dynamic Disk is *(general knowledge)*
Dynamic disks store configuration (the LDM database) that identifies the **disk group** they belong to. When a dynamic disk is presented to a Windows system whose current disk group does not include it, Windows marks it **Foreign**. The disk is not damaged; Windows is flagging that its configuration has not yet been merged into the local system's configuration. Disks moved between computers are the textbook case, and a disk that was removed and reconnected can be recognised the same way.

#### Why this disk was Foreign
Screenshot 82 shows that after reconnection Windows listed Disk 2 as Foreign while the mirror was still in a failed-redundancy state. The screenshots do not give the underlying reason, so none is claimed.

### 3.3 Import Foreign Disks

Right-clicking the Foreign disk offers **Import Foreign Disks…**. The dialog lists the foreign disk group ("1 of 1 disks") and was confirmed with **OK**.

![Screenshot 83 — raid1-restoration](../images/raid1-restoration/83-import-foreign-disks-dialog.png)

*Screenshot 83 — Import Foreign Disks dialog: 'Foreign disk group (1 of 1 disks)' checked, with Disks..., OK and Cancel buttons.*

#### What the import does *(general knowledge)*
Import Foreign Disks adds the disk's existing configuration to the local system so the volumes on it become usable. It reads and merges the configuration that is **already on the disk**.

#### Why importing is not initializing or formatting
**Initialize Disk** writes a new partition table, and **Format** writes a new file system. Either one would overwrite the disk's contents. Importing does neither: the data and layout stay as they were. This is also why the original VMDK had to be preserved: it carries the dynamic-disk configuration and the volume contents. A newly created, empty VMDK would have been a different disk with no mirror copy.

### 3.4 What Disk Management showed after the import

![Screenshot 84 — raid1-restoration](../images/raid1-restoration/84-disk-map-after-import-two-simple-volumes.png)

*Screenshot 84 — Disk map after the import: Disk 1 shows RAID1-LAB (E:) and Disk 2 shows RAID1-LAB (no drive letter), each 1.98 GB NTFS, Healthy. The legend lists 'Simple volume' (olive), not 'Mirrored volume'.*

![Screenshot 85 — raid1-restoration](../images/raid1-restoration/85-volume-list-after-import-two-simple-volumes.png)

*Screenshot 85 — Volume list after the import: two entries, RAID1-LAB and RAID1-LAB (E:), both Layout Simple, Type Dynamic, NTFS, Healthy, 1.98 GB capacity, 1.96 GB free.*

Observed after the import:

| Item | Observed |
|---|---|
| Disk 1 | Dynamic, 1.98 GB, Online, volume `RAID1-LAB (E:)`, 1.98 GB NTFS, Healthy |
| Disk 2 | Dynamic, 1.98 GB, Online, volume `RAID1-LAB` (no drive letter), 1.98 GB NTFS, Healthy |
| Volume list | Two entries, `RAID1-LAB` and `RAID1-LAB (E:)`, **Layout: Simple**, Type: Dynamic, 1.98 GB capacity, 1.96 GB free |
| Legend | Lists **Simple volume** (olive), not Mirrored volume |

### 3.5 Recovery outcome — stated precisely

**Demonstrated by the screenshots**
* The reattached original VMDK was recognised by Windows as a **Foreign Dynamic Disk**.
* **Import Foreign Disks** completed, and Windows recognised the existing volume configuration on the imported disk: a 1.98 GB NTFS volume labelled `RAID1-LAB`.
* Both volumes report Healthy with the same free space as before.

**Not demonstrated**
* That the volumes are **Mirrored**. Disk Management labels both as **Simple**, so mirror redundancy was **not** shown to be re-established.
* Any resynchronisation status or progress.
* The test file contents after the import: no screenshot reads the file on either volume after the import.
* Why Windows presented the result as two Simple volumes. The steps that might explain it were not captured, and this document does not speculate.

**Practical consequence.** The post-import state is two independent volumes that share a label, only one of which has a drive letter. It should not be treated as a working mirror. Restoring redundancy would need further Disk Management work (for example adding a mirror to a single-disk volume), which was **not** performed in this lab.

---

[← 04 — RAID 1 Configuration](04-RAID-1-MIRRORED-VOLUME-CONFIGURATION.md) | [README](../README.md) | [Next: 06 — RAID 0 vs RAID 1 and Validation →](06-RAID-0-VS-RAID-1-AND-VALIDATION.md)
