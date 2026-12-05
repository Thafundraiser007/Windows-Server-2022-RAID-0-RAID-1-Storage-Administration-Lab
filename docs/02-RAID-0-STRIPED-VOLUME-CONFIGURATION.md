# 02 — RAID 0 Striped Volume Configuration

[← 01 — Lab Environment](01-LAB-ENVIRONMENT-AND-VMWARE-CONFIGURATION.md) | [README](../README.md) | [Next: 03 — RAID 0 Testing, Failure and Restoration →](03-RAID-0-TESTING-FAILURE-AND-RESTORATION.md)

This document covers the Windows-side configuration: bringing the two lab disks into Disk Management, initializing them, converting them to Dynamic Disks and creating the RAID 0 (striped) volume.

---

## 1. Concepts

### What RAID 0 is *(general knowledge)*
RAID 0 spreads data across two or more disks **without any redundancy**. Its purpose is capacity aggregation (and, in principle, throughput), not protection.

### How striping works *(general knowledge)*
Data is divided into fixed-size chunks (stripes). Chunk 1 goes to disk A, chunk 2 to disk B, chunk 3 to disk A again, and so on. A single large file therefore ends up with pieces on every member disk, and so do the file system's own metadata structures.

### How Windows implements it *(general knowledge)*
Windows software RAID is built on **Dynamic Disks**. A basic disk is converted to dynamic, which makes Windows keep a Logical Disk Manager (LDM) database on each dynamic disk. The database describes which volumes exist and which disks hold their extents. A **striped volume** in Disk Management is a RAID 0 volume built from equal-sized extents on two or more dynamic disks. This is **software RAID** managed by the operating system, not a hardware RAID controller.

### Why capacity is the sum of the members
A striped volume uses an equal amount of space on every member, and no space is spent on copies or parity. In this lab each disk contributed 2030 MB, so the volume is 2 × 2030 MB = **4060 MB**, which Windows reports as **3.96 GB** *(observed)*.

### Why there is no fault tolerance
Because every file (and the file system structures) is spread over all members, losing any one member removes part of every large file and part of the file system itself. There is nothing to rebuild from. [Document 03](03-RAID-0-TESTING-FAILURE-AND-RESTORATION.md) shows this on the lab volume.

### Practical use cases and limits *(general knowledge)*
RAID 0 is suited to scratch or temporary data that is easy to regenerate (for example render caches or temporary working sets), where the data is protected elsewhere. It is unsuitable for anything that cannot be lost: failure probability rises with each added disk, and any single failure loses the whole volume.

---

## 2. Procedure

### 2.1 Open Disk Management
The server was booted and Disk Management was opened with `diskmgmt.msc` from the Run dialog.

![Screenshot 16 — raid0-configuration](../images/raid0-configuration/16-server-manager-dashboard-after-boot.png)

*Screenshot 16 — Server Manager dashboard after Windows Server booted (12/5/2026 8:59 AM). AD DS and DNS roles appear on the reused server; the lab does not use them.*

![Screenshot 17 — raid0-configuration](../images/raid0-configuration/17-run-diskmgmt-msc.png)

*Screenshot 17 — Run dialog with diskmgmt.msc entered to open Disk Management with administrative privileges.*

### 2.2 Initialize both disks as GPT
Disk Management prompted to initialize the two new disks (they showed as "Unknown / Not Initialized, 2.00 GB"). **GPT** was selected for both.

![Screenshot 18 — raid0-configuration](../images/raid0-configuration/18-initialize-disk-gpt-disk1-disk2.png)

*Screenshot 18 — Disk Management Initialize Disk dialog with Disk 1 and Disk 2 selected and GPT (GUID Partition Table) chosen. Both disks show as Unknown / Not Initialized, 2.00 GB.*

![Screenshot 19 — raid0-configuration](../images/raid0-configuration/19-disks-online-basic-unallocated.png)

*Screenshot 19 — After initialization Disk 1 and Disk 2 are Basic, 1.98 GB, Online and Unallocated.*

After initialization both disks are Basic, 1.98 GB, Online and Unallocated. (The VMware disks are 2 GB; Windows reports 1.98 GB usable.)

### 2.3 Convert both disks to Dynamic
The conversion was done one disk at a time: Disk 1 first, then Disk 2.

![Screenshot 20 — raid0-configuration](../images/raid0-configuration/20-convert-to-dynamic-disk1.png)

*Screenshot 20 — Convert to Dynamic Disk dialog with only Disk 1 checked.*

![Screenshot 21 — raid0-configuration](../images/raid0-configuration/21-convert-to-dynamic-disk2.png)

*Screenshot 21 — Disk 1 now reports Dynamic. The Convert to Dynamic Disk dialog is open again with Disk 2 checked.*

![Screenshot 22 — raid0-configuration](../images/raid0-configuration/22-both-disks-dynamic-unallocated.png)

*Screenshot 22 — Disk 1 and Disk 2 both Dynamic, 1.98 GB, Online, Unallocated.*

### 2.4 Create the striped volume
Right-clicking unallocated space on a dynamic disk and choosing **New Striped Volume…** starts the wizard.

![Screenshot 23 — raid0-configuration](../images/raid0-configuration/23-new-striped-volume-wizard-welcome.png)

*Screenshot 23 — Welcome page of the New Striped Volume Wizard.*

Both disks were added to the **Selected** list. Disk Management offered 2030 MB on each and reported **4060 MB** total.

![Screenshot 24 — raid0-configuration](../images/raid0-configuration/24-striped-select-disks-4060mb.png)

*Screenshot 24 — Select Disks page: Disk 1 and Disk 2 (2030 MB each) in the Selected list; total volume size 4060 MB.*

Drive letter **E:** was assigned.

![Screenshot 25 — raid0-configuration](../images/raid0-configuration/25-striped-assign-drive-letter-e.png)

*Screenshot 25 — Assign Drive Letter or Path page with drive letter E selected.*

The volume was formatted **NTFS**, default allocation unit size, quick format, label **`RAID0-LAB`**.

![Screenshot 26 — raid0-configuration](../images/raid0-configuration/26-striped-format-ntfs-raid0-lab.png)

*Screenshot 26 — Format Volume page: NTFS, default allocation unit size, volume label RAID0-LAB, quick format enabled, compression off.*

The wizard summary confirms the configuration before it is applied.

![Screenshot 27 — raid0-configuration](../images/raid0-configuration/27-striped-wizard-summary.png)

*Screenshot 27 — Wizard summary: Volume type Striped, Disks selected Disk 1 and Disk 2, volume size 4060 MB, drive letter E:, NTFS, label RAID0-LAB, quick format Yes.*

### 2.5 Result
Both disks now carry the `RAID0-LAB` extent, 1.98 GB each, NTFS, Healthy. The teal colour is Disk Management's legend colour for a **striped volume**.

![Screenshot 28 — raid0-configuration](../images/raid0-configuration/28-striped-volume-on-both-disks-healthy.png)

*Screenshot 28 — Disk map after creation: both disks carry RAID0-LAB, 1.98 GB NTFS, Healthy, drawn in the striped-volume colour.*

---

## 3. Summary of the configuration

| Setting | Value |
|---|---|
| Volume type | Striped (RAID 0) |
| Members | Disk 1 and Disk 2 (2030 MB each) |
| Disk type | Dynamic, GPT |
| Volume size | 4060 MB (reported by Windows as 3.96 GB) |
| Drive letter | E: |
| File system | NTFS, default allocation unit, quick format |
| Label | RAID0-LAB |

The 60 GB system disk (Disk 0) was never selected and remained Basic.

---

[← 01 — Lab Environment](01-LAB-ENVIRONMENT-AND-VMWARE-CONFIGURATION.md) | [README](../README.md) | [Next: 03 — RAID 0 Testing, Failure and Restoration →](03-RAID-0-TESTING-FAILURE-AND-RESTORATION.md)
