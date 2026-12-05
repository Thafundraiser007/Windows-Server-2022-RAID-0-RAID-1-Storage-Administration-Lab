# 03 — RAID 0 Testing, Disk Failure Simulation and Restoration

[← 02 — RAID 0 Configuration](02-RAID-0-STRIPED-VOLUME-CONFIGURATION.md) | [README](../README.md) | [Next: 04 — RAID 1 Mirrored Volume Configuration →](04-RAID-1-MIRRORED-VOLUME-CONFIGURATION.md)

This document covers the RAID 0 file system tests, the controlled disk disconnection, and the reattachment of the original virtual disk.

> **Scope.** This was a controlled **disconnection of an intact virtual disk** in VMware Workstation. It was not a destructive physical disk failure, and the later successful restoration does **not** mean RAID 0 can rebuild lost data. It cannot.

---

## 1. Testing with PowerShell

The PowerShell session ran as the built-in `Administrator` account on the Windows Server VM.

| # | Command | Purpose | Result shown |
|---|---|---|---|
| 1 | `Get-Volume -DriveLetter E` | Confirm Windows sees the volume, its label, file system, health and size | Screenshot 29 |
| 2 | `New-Item -Path E:\RAID0-Test -ItemType Directory` | Prove the volume accepts a metadata write (directory creation) | Screenshot 30 |
| 3 | `"RAID 0 storage test successful" \| Out-File E:\RAID0-Test\test.txt` | Prove the volume accepts a data write | Screenshot 31 |
| 4 | `Test-Path "E:\RAID0-Test\test.txt"` | Confirm the file exists | *Performed per lab notes — no output screenshot was captured* (existence is shown in Explorer, screenshots 50 and 51) |
| 5 | `Get-Content "E:\RAID0-Test\test.txt"` | Read the data back | Screenshot 32 |
| 6 | `Get-Disk` | Inspect the disks | Screenshot 33 |

### 1.1 Volume verification

![Screenshot 29 — raid0-testing](../images/raid0-testing/29-get-volume-raid0-lab.png)

*Screenshot 29 — Get-Volume -DriveLetter E: RAID0-LAB, NTFS, Fixed, HealthStatus Healthy, OperationalStatus OK, 3.94 GB remaining of 3.96 GB.*

Observed: drive letter **E**, friendly name **RAID0-LAB**, **NTFS**, `HealthStatus` **Healthy**, `OperationalStatus` **OK**, **3.94 GB** remaining of **3.96 GB**. The size confirms the striped volume spans both members (about 2 × 1.98 GB).

### 1.2 Directory, file creation and read-back

![Screenshot 30 — raid0-testing](../images/raid0-testing/30-new-item-raid0-test-directory.png)

*Screenshot 30 — New-Item -Path E:\RAID0-Test -ItemType Directory creates the directory (LastWriteTime 12/5/2026 9:08 AM).*

![Screenshot 31 — raid0-testing](../images/raid0-testing/31-out-file-raid0-test-file.png)

*Screenshot 31 — The string 'RAID 0 storage test successful' piped to Out-File E:\RAID0-Test\test.txt; the command returns without error.*

`Out-File` produces no console output when it succeeds, which is why screenshot 31 shows only the returned prompt.

![Screenshot 32 — raid0-testing](../images/raid0-testing/32-get-content-raid0-test-file.png)

*Screenshot 32 — Get-Content E:\RAID0-Test\test.txt returns 'RAID 0 storage test successful'.*

Observed: `Get-Content` returned `RAID 0 storage test successful`. Together, screenshots 30–32 show that a directory and a file could be written to the striped volume and read back.

### 1.3 `Get-Disk` output and a known cmdlet limitation

![Screenshot 33 — raid0-testing](../images/raid0-testing/33-get-disk-output-os-disk-only.png)

*Screenshot 33 — Get-Disk output listing only Disk 0 (VMware virtual disk, Healthy, Online, 60 GB, GPT). The two 2 GB lab disks are not listed.*

**What was observed:** `Get-Disk` listed **only Disk 0**, the 60 GB OS disk (Healthy, Online, GPT). The two 2 GB lab disks, which Disk Management shows as Disk 1 and Disk 2, were **not listed**.

**General knowledge, not verified separately in this lab:** the Windows Storage-module cmdlets (`Get-Disk`, `Get-Partition`, `Get-PhysicalDisk`) are designed around basic disks and Storage Spaces. They are widely reported not to enumerate **Dynamic Disks**. This is consistent with the output above, but this lab did not run a controlled test to prove that explanation. `Get-Volume`, by contrast, did report the dynamic striped volume `E:` (screenshot 29). Dynamic disks are normally inspected with Disk Management or `diskpart`; `diskpart` was not used in this lab.

The practical lesson is that an empty or short `Get-Disk` listing is **not** evidence that disks are missing when Dynamic Disks are in use.

### 1.4 Disk Management view before the failure

![Screenshot 34 — raid0-testing](../images/raid0-testing/34-disk-management-striped-volume-healthy.png)

*Screenshot 34 — Disk Management: RAID0-LAB (E:), Layout Striped, Type Dynamic, NTFS, Healthy, 3.96 GB capacity, 3.94 GB free; Disk 1 and Disk 2 both Dynamic and Online.*

Observed: `RAID0-LAB (E:)`, Layout **Striped**, Type **Dynamic**, NTFS, **Healthy**, 3.96 GB, 3.94 GB free; Disk 1 and Disk 2 both Dynamic and Online.

---

## 2. Disk failure simulation

### 2.1 Procedure

1. The VM was powered off using **VMware Workstation's Power Off option**. VMware's confirmation dialog reminds the user to shut down the guest first (screenshot 35). The lab used the hypervisor power-off, not a guest-initiated shutdown.
2. In **Virtual Machine Settings**, the second lab disk (Hard Disk 3, 2 GB) was selected (screenshot 36).
3. It was **removed from the VM configuration** with the **Remove** button. The `.vmdk` file was not deleted.
4. The VM was powered on and Disk Management was opened.

![Screenshot 35 — raid0-failure-simulation](../images/raid0-failure-simulation/35-vmware-power-off-confirmation.png)

*Screenshot 35 — VMware Workstation 'Power Off' confirmation for the Windows Server 2022 VM (Disk Management is visible behind it, volume still Healthy at 3.96 GB).*

![Screenshot 36 — raid0-failure-simulation](../images/raid0-failure-simulation/36-vm-settings-hard-disk-3-selected.png)

*Screenshot 36 — Virtual Machine Settings with Hard Disk 3 (NVMe) 2 GB selected: current size 6.1 MB, system free 16.5 GB, maximum size 2 GB, space not preallocated.*

Screenshot 36 shows that the disk had grown to 6.1 MB on the host, consistent with thin provisioning.

![Screenshot 37 — raid0-failure-simulation](../images/raid0-failure-simulation/37-hard-disk-3-removed.png)

*Screenshot 37 — Crop of the device list after removal: only the 60 GB Hard Disk and Hard Disk 2 (NVMe) 2 GB remain.*

### 2.2 Observed result

![Screenshot 38 — raid0-failure-simulation](../images/raid0-failure-simulation/38-disk-management-striped-volume-failed-disk-missing.png)

*Screenshot 38 — Disk Management after power-on: the striped volume has Status Failed (no drive letter or label shown); Disk 1 is Dynamic and Online with its partition marked Failed; the second member is shown as Missing.*

What Disk Management showed:

| Item | Observed |
|---|---|
| Striped volume (list pane) | Layout Striped, Type Dynamic, Status **Failed**, capacity 3.96 GB, no drive letter or label shown |
| Disk 1 | Dynamic, 1.98 GB, **Online**; its partition shown as **Failed** |
| Second member | Shown as **Missing**, Dynamic, 1.98 GB, **Failed** |

### 2.3 Why a single missing member fails the whole volume *(general knowledge)*
In a striped volume every stripe belongs to a specific member. With one member gone, roughly half of the data blocks, and half of the NTFS metadata, no longer exist from Windows' point of view. NTFS cannot mount a file system with missing metadata, so the **entire logical volume** goes offline. Disk 1 itself remained Online and electrically fine; what failed is the volume that depended on both disks. This is precisely the lack of fault tolerance that distinguishes RAID 0.

---

## 3. Restoration

### 3.1 Procedure

1. The VM was powered off again with VMware's Power Off option (screenshot 39).
2. In Virtual Machine Settings, **Add… → Hard Disk → NVMe → Use an existing virtual disk**.
3. The original **`RAID-Lab-Disk2.vmdk`** was selected (screenshot 44).
4. The VM was powered on.

![Screenshot 39 — raid0-restoration](../images/raid0-restoration/39-vmware-power-off-confirmation.png)

*Screenshot 39 — VMware Workstation 'Power Off' confirmation shown before the disk is reattached.*

![Screenshot 40 — raid0-restoration](../images/raid0-restoration/40-vm-settings-one-2gb-disk-attached.png)

*Screenshot 40 — Virtual Machine Settings (Memory pane open): the device list shows the 60 GB Hard Disk and a single 2 GB Hard Disk 2.*

![Screenshot 41 — raid0-restoration](../images/raid0-restoration/41-add-hardware-wizard-hard-disk.png)

*Screenshot 41 — Add Hardware Wizard, Hardware Type step, with Hard Disk selected.*

![Screenshot 42 — raid0-restoration](../images/raid0-restoration/42-disk-type-nvme.png)

*Screenshot 42 — Select a Disk Type step with NVMe (Recommended) selected.*

![Screenshot 43 — raid0-restoration](../images/raid0-restoration/43-use-existing-virtual-disk.png)

*Screenshot 43 — Select a Disk step with Use an existing virtual disk selected.*

![Screenshot 44 — raid0-restoration](../images/raid0-restoration/44-existing-disk-raid-lab-disk2.png)

*Screenshot 44 — Select an Existing Disk step with RAID-Lab-Disk2.vmdk entered as the existing disk file.*

![Screenshot 45 — raid0-restoration](../images/raid0-restoration/45-reattached-disk-listed.png)

*Screenshot 45 — Crop of the device list showing the re-added New Hard Disk (NVMe) entry.*

### 3.2 Verification after power-on

![Screenshot 46 — raid0-restoration](../images/raid0-restoration/46-disk-management-both-disks-online-healthy.png)

*Screenshot 46 — Disk Management after reattachment: RAID0-LAB (E:), Striped, Dynamic, NTFS, Healthy, 3.96 GB capacity, 3.94 GB free; Disk 1 and Disk 2 both Dynamic and Online.*

Observed: `RAID0-LAB (E:)` is back to Layout Striped, Type Dynamic, NTFS, **Healthy**, 3.96 GB with 3.94 GB free, and both Disk 1 and Disk 2 are Dynamic and Online.

![Screenshot 47 — raid0-restoration](../images/raid0-restoration/47-disk-map-both-members-healthy.png)

*Screenshot 47 — Crop of the disk map: both members show RAID0-LAB (E:), 1.98 GB NTFS, Healthy.*

The volume is visible in File Explorer with the same free space as before the disconnection.

![Screenshot 48 — raid0-restoration](../images/raid0-restoration/48-explorer-raid0-lab-drive.png)

*Screenshot 48 — File Explorer This PC: RAID0-LAB (E:) with 3.94 GB free of 3.96 GB.*

![Screenshot 49 — raid0-restoration](../images/raid0-restoration/49-explorer-raid0-test-folder.png)

*Screenshot 49 — File Explorer on RAID0-LAB (E:) showing the RAID0-Test folder (modified 12/5/2026 9:08 AM).*

![Screenshot 50 — raid0-restoration](../images/raid0-restoration/50-explorer-test-file.png)

*Screenshot 50 — File Explorer inside E:\RAID0-Test showing test.txt (modified 12/5/2026 9:08 AM).*

The original test file was still present and readable.

![Screenshot 51 — raid0-restoration](../images/raid0-restoration/51-notepad-test-file-contents.png)

*Screenshot 51 — test.txt opened in Notepad from E:\RAID0-Test, displaying 'RAID 0 storage test successful'.*

### 3.3 What the restoration does and does not show
* **It shows** that reconnecting the *same, intact* virtual disk let Windows reassemble the striped volume and that the data on both members was still there.
* **It does not show** that RAID 0 is fault tolerant or can reconstruct lost data. No data was lost: the disk's contents were never damaged, only disconnected. Had the second disk's contents been destroyed, the volume's data would have been unrecoverable.
* The RAID 0 screenshots show no Import Foreign Disks step. After power-on, Disk Management shows both members Online and the volume Healthy (screenshots 46–47). Whether Windows displayed a Foreign state in between was not captured. The Foreign Dynamic Disk state is documented only for the RAID 1 exercise ([document 05](05-RAID-1-TESTING-AND-RECOVERY.md)).

---

[← 02 — RAID 0 Configuration](02-RAID-0-STRIPED-VOLUME-CONFIGURATION.md) | [README](../README.md) | [Next: 04 — RAID 1 Mirrored Volume Configuration →](04-RAID-1-MIRRORED-VOLUME-CONFIGURATION.md)
