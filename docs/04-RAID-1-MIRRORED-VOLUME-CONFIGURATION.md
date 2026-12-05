# 04 — RAID 1 Mirrored Volume Configuration

[← 03 — RAID 0 Testing, Failure and Restoration](03-RAID-0-TESTING-FAILURE-AND-RESTORATION.md) | [README](../README.md) | [Next: 05 — RAID 1 Testing and Recovery →](05-RAID-1-TESTING-AND-RECOVERY.md)

This document covers the transition from the RAID 0 exercise and the creation of the RAID 1 (mirrored) volume on the same two virtual disks.

---

## 1. Concepts

### What RAID 1 is *(general knowledge)*
RAID 1 keeps **two identical copies** of the data on two disks. Its purpose is availability: if one member fails, the other still holds a complete copy.

### How mirroring works in Windows *(general knowledge)*
A **mirrored volume** in Disk Management is a RAID 1 volume built from equal-sized extents on two dynamic disks. Every write is sent to both members, so both hold the same data. Reads can be served from either copy. Like the striped volume, this is **software RAID** implemented by Windows Dynamic Disks, not a hardware controller.

### Why usable capacity equals one member
The second copy occupies the second disk, so only one disk's worth of space is usable. In this lab each member contributed 2030 MB, giving a volume of **2030 MB**, reported by Windows as **1.98 GB** *(observed)*. Compare 4060 MB for the RAID 0 volume on the same disks.

### RAID 1 versus RAID 0

| | RAID 0 | RAID 1 |
|---|---|---|
| Data layout | Each chunk written to one disk (striping) | Each write duplicated on both disks (mirroring) |
| Usable capacity (2 × 2 GB) | About 4 GB | About 2 GB |
| Redundancy | None | A full second copy |

### Why RAID 1 tolerates one member failure
Each member holds a complete copy of the file system, so when one is unavailable the volume continues from the surviving copy. [Document 05](05-RAID-1-TESTING-AND-RECOVERY.md) shows what Disk Management and PowerShell reported in this lab when one member was removed. It also explains why a volume-level "Healthy" report must not be read as proof that both members are present.

---

## 2. Transition from RAID 0

After the RAID 0 screenshots were saved, the striped volume was deleted in Disk Management so that the same two virtual disks could be reused. The delete operation itself, and the step that returned the disks to Basic, **were not captured in a screenshot**. The next screenshot in the lab shows the result: Disk 1 and Disk 2 are **Basic, 1.98 GB, Online, Unallocated**, and only `C:` and the EFI partition remain as volumes.

![Screenshot 52 — raid1-configuration](../images/raid1-configuration/52-run-diskmgmt-msc.png)

*Screenshot 52 — Run dialog with diskmgmt.msc entered to open Disk Management for the RAID 1 exercise.*

![Screenshot 53 — raid1-configuration](../images/raid1-configuration/53-disks-basic-online-unallocated.png)

*Screenshot 53 — Disk 1 and Disk 2 are Basic, 1.98 GB, Online and Unallocated; only C: and the EFI partition are listed as volumes.*

Because the disks were Basic again, the mirrored-volume wizard later had to convert them to Dynamic (section 3.3).

---

## 3. Procedure

### 3.1 Start the New Mirrored Volume wizard

![Screenshot 54 — raid1-configuration](../images/raid1-configuration/54-new-mirrored-volume-wizard-welcome.png)

*Screenshot 54 — Welcome page of the New Mirrored Volume Wizard, with both disks still Basic.*

### 3.2 Select both disks
Disk 1 was added first. Disk 2 remained in the Available list, the total volume size read 0 and Next was unavailable.

![Screenshot 55 — raid1-configuration](../images/raid1-configuration/55-mirrored-select-disks-first-disk-added.png)

*Screenshot 55 — Select Disks page: Disk 1 (2030 MB) in the Selected list, Disk 2 (2030 MB) still Available; total volume size 0 and Next unavailable.*

After adding Disk 2, both disks were selected with **2030 MB** on each, i.e. equal capacity on both members, and the volume size was **2030 MB**.

![Screenshot 56 — raid1-configuration](../images/raid1-configuration/56-mirrored-select-disks-both-added.png)

*Screenshot 56 — Select Disks page with Disk 1 and Disk 2 (2030 MB each) selected; total volume size 2030 MB.*

### 3.3 Drive letter, format and summary

![Screenshot 57 — raid1-configuration](../images/raid1-configuration/57-mirrored-assign-drive-letter-e.png)

*Screenshot 57 — Assign Drive Letter or Path page with drive letter E selected.*

![Screenshot 58 — raid1-configuration](../images/raid1-configuration/58-mirrored-format-ntfs-raid1-lab.png)

*Screenshot 58 — Format Volume page: NTFS, default allocation unit size, volume label RAID1-LAB, quick format enabled.*

![Screenshot 59 — raid1-configuration](../images/raid1-configuration/59-mirrored-wizard-summary.png)

*Screenshot 59 — Wizard summary: Volume type Mirror, Disks selected Disk 1 and Disk 2, volume size 2030 MB, drive letter E:, NTFS, label RAID1-LAB, quick format Yes.*

### 3.4 Conversion of the Basic disks to Dynamic
Because the disks were Basic, Disk Management warned that the operation would convert them to dynamic disks, and the conversion was confirmed with **Yes**.

![Screenshot 60 — raid1-configuration](../images/raid1-configuration/60-convert-basic-to-dynamic-warning.png)

*Screenshot 60 — Disk Management warning that the operation will convert the selected basic disks to dynamic disks, with Yes / No buttons.*

### 3.5 Result

![Screenshot 61 — raid1-configuration](../images/raid1-configuration/61-disk-management-mirror-healthy.png)

*Screenshot 61 — Disk Management: RAID1-LAB (E:), Layout Mirror, Type Dynamic, NTFS, Healthy, 1.98 GB capacity, 1.96 GB free; both disks Dynamic and Online.*

Observed: `RAID1-LAB (E:)`, Layout **Mirror**, Type **Dynamic**, NTFS, **Healthy**, 1.98 GB capacity, 1.96 GB free.

![Screenshot 62 — raid1-configuration](../images/raid1-configuration/62-disk-map-mirror-both-members.png)

*Screenshot 62 — Crop of the disk map: both disks carry RAID1-LAB (E:), 1.98 GB NTFS, Healthy, drawn in the mirrored-volume colour.*

The dark-red bar is Disk Management's legend colour for a **mirrored volume**. Both disks carry the `RAID1-LAB (E:)` extent.

---

## 4. Summary of the configuration

| Setting | Value |
|---|---|
| Volume type | Mirror (RAID 1) |
| Members | Disk 1 and Disk 2 (2030 MB each) |
| Disk type | Dynamic |
| Volume size | 2030 MB (reported as 1.98 GB) |
| Drive letter | E: |
| File system | NTFS, default allocation unit, quick format |
| Label | RAID1-LAB |

No resynchronisation status for the newly created mirror was captured in a screenshot, so none is documented here.

---

[← 03 — RAID 0 Testing, Failure and Restoration](03-RAID-0-TESTING-FAILURE-AND-RESTORATION.md) | [README](../README.md) | [Next: 05 — RAID 1 Testing and Recovery →](05-RAID-1-TESTING-AND-RECOVERY.md)
