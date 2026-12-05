# Windows Server 2022 RAID 0 & RAID 1 Storage Administration Lab
<img width="516" height="208" alt="62-disk-map-mirror-both-members" src="https://github.com/user-attachments/assets/5e50db4c-db7a-4434-bbec-edb6f48ea89b" /><img width="544" height="202" alt="28-striped-volume-on-both-disks-healthy" src="https://github.com/user-attachments/assets/c018da79-e657-41a5-a9a0-9ab2935fa2f6" />


Hands-on documentation of Windows software RAID (Dynamic Disks) on **Windows Server 2022** running in **VMware Workstation**: creating striped (RAID 0) and mirrored (RAID 1) volumes on two virtual disks, testing them with PowerShell, simulating a controlled disk disconnection, and reattaching the disk, including the Foreign Dynamic Disk import procedure.

Every claim in this repository is tied to screenshot evidence from the actual lab. Where the evidence stops, the documentation says so.

---

## Table of contents

1. [Project introduction](#1-project-introduction)
2. [Lab objectives](#2-lab-objectives)
3. [Lab environment and specifications](#3-lab-environment-and-specifications)
4. [Storage architecture](#4-storage-architecture)
5. [VMware virtual disk configuration](#5-vmware-virtual-disk-configuration)
6. [RAID 0 configuration overview](#6-raid-0-configuration-overview)
7. [RAID 0 testing and failure simulation](#7-raid-0-testing-and-failure-simulation)
8. [RAID 0 restoration](#8-raid-0-restoration)
9. [RAID 1 configuration overview](#9-raid-1-configuration-overview)
10. [RAID 1 testing and failure simulation](#10-raid-1-testing-and-failure-simulation)
11. [Foreign Dynamic Disk import and restoration](#11-foreign-dynamic-disk-import-and-restoration)
12. [RAID 0 versus RAID 1](#12-raid-0-versus-raid-1)
13. [Validation summary](#13-validation-summary)
14. [Troubleshooting](#14-troubleshooting)
15. [Security and production considerations](#15-security-and-production-considerations)
16. [Useful PowerShell commands](#16-useful-powershell-commands)
17. [Repository documentation](#17-repository-documentation)
18. [Repository structure](#18-repository-structure)
19. [Final outcome](#19-final-outcome)
20. [What this lab demonstrates](#20-what-this-lab-demonstrates)

---

## 1. Project introduction

This lab reuses one existing Windows Server 2022 virtual machine and two small virtual disks to practise Windows storage administration. The same two disks were used first as a **RAID 0 striped volume** and then, after the first volume was deleted, as a **RAID 1 mirrored volume**. A controlled virtual disk disconnection was run against each volume to observe how Windows reports and survives the loss of a member.

> **Evidence convention.** *(observed)* means a screenshot in this repository shows it. *(general knowledge)* means standard background that was not measured in this lab.

## 2. Lab objectives

* Add thin-provisioned virtual disks to an existing VM in VMware Workstation.
* Initialize disks as GPT and convert them to Dynamic Disks.
* Create and format a striped volume (RAID 0) and a mirrored volume (RAID 1) in Disk Management.
* Verify each volume with PowerShell.
* Disconnect one member disk from each volume and record what Windows reports.
* Reattach the original virtual disk and recover, including the **Import Foreign Disks** procedure.
* Compare RAID 0 and RAID 1, separating observed behaviour from general theory.

## 3. Lab environment and specifications

| Item | Value |
|---|---|
| Hypervisor | VMware Workstation |
| Guest OS | Windows Server 2022 (existing VM reused) |
| Host OS | Windows 11 *(lab notes)* |
| Guest resources | 2 GB memory, 2 processors |
| OS disk | 60 GB virtual NVMe disk, never used as a RAID member |
| Lab disks | Two 2 GB virtual NVMe disks, thin provisioned, single-file |
| Disk files | `RAID-Lab-Disk1.vmdk`, `RAID-Lab-Disk2.vmdk` |
| Host free space | 17.9 GB before the exercise *(observed)* |
| RAID type | Software RAID on Dynamic Disks (not hardware RAID, not Storage Spaces) |
| PowerShell account | Built-in `Administrator` |

Full detail: [01 — Lab Environment and VMware Configuration](docs/01-LAB-ENVIRONMENT-AND-VMWARE-CONFIGURATION.md).

## 4. Storage architecture

```text
Host: Windows 11 + VMware Workstation
└── VM: Windows Server 2022
    ├── Disk 0   60 GB   Basic / GPT    C: (OS)             never a RAID member
    ├── Disk 1    2 GB   Dynamic         RAID-Lab-Disk1.vmdk ┐
    └── Disk 2    2 GB   Dynamic         RAID-Lab-Disk2.vmdk ┘ reused for both exercises

        Exercise A:  Striped volume   E:  RAID0-LAB   4060 MB (reported 3.96 GB)
        Exercise B:  Mirrored volume  E:  RAID1-LAB   2030 MB (reported 1.98 GB)
```

Windows names the lab disks Disk 1 and Disk 2. The VMware device-to-file mapping follows the creation order of the two disks.

## 5. VMware virtual disk configuration

Two virtual disks were added to the powered-off VM: type **NVMe** (virtual controller), **2 GB** maximum, **Allocate all disk space now unchecked** (thin provisioned), stored as a **single file**.

![Screenshot 06 — vmware-configuration](images/vmware-configuration/06-capacity-2gb-thin-single-file-disk1.png)

*Screenshot 06 — Specify Disk Capacity step: maximum disk size 2 GB, Allocate all disk space now unchecked (thin provisioned), Store virtual disk as a single file selected.*

![Screenshot 15 — vmware-configuration](images/vmware-configuration/15-vm-summary-two-2gb-disks.png)

*Screenshot 15 — VM summary after the wizard: Hard Disk (NVMe) 60 GB plus Hard Disk 2 (NVMe) 2 GB and Hard Disk 3 (NVMe) 2 GB.*

Thin provisioning is visible on the host: the first disk was **320 KB** right after creation and **6.1 MB** later in the lab. Details: [document 01](docs/01-LAB-ENVIRONMENT-AND-VMWARE-CONFIGURATION.md).

## 6. RAID 0 configuration overview

**RAID 0** stripes data across both disks with no redundancy; usable capacity is the sum of the members. In Windows it is a **striped volume** on Dynamic Disks.

Procedure: open `diskmgmt.msc` → initialize both disks as **GPT** → convert both to **Dynamic** → **New Striped Volume** with both disks (2030 MB each) → drive letter **E:** → NTFS → label **RAID0-LAB**.

![Screenshot 27 — raid0-configuration](images/raid0-configuration/27-striped-wizard-summary.png)

*Screenshot 27 — Wizard summary: Volume type Striped, Disks selected Disk 1 and Disk 2, volume size 4060 MB, drive letter E:, NTFS, label RAID0-LAB, quick format Yes.*

![Screenshot 28 — raid0-configuration](images/raid0-configuration/28-striped-volume-on-both-disks-healthy.png)

*Screenshot 28 — Disk map after creation: both disks carry RAID0-LAB, 1.98 GB NTFS, Healthy, drawn in the striped-volume colour.*

Details and theory: [02 — RAID 0 Striped Volume Configuration](docs/02-RAID-0-STRIPED-VOLUME-CONFIGURATION.md).

## 7. RAID 0 testing and failure simulation

PowerShell confirmed the volume (`Get-Volume`: Healthy, OK, 3.94 GB free of 3.96 GB), then a directory and file were created and read back.

![Screenshot 29 — raid0-testing](images/raid0-testing/29-get-volume-raid0-lab.png)

*Screenshot 29 — Get-Volume -DriveLetter E: RAID0-LAB, NTFS, Fixed, HealthStatus Healthy, OperationalStatus OK, 3.94 GB remaining of 3.96 GB.*

![Screenshot 32 — raid0-testing](images/raid0-testing/32-get-content-raid0-test-file.png)

*Screenshot 32 — Get-Content E:\RAID0-Test\test.txt returns 'RAID 0 storage test successful'.*

For the failure simulation the VM was powered off with **VMware's Power Off option**, the second lab disk was removed from the VM (the VMDK was kept), and the VM was started again. Disk Management showed the volume **Failed** and the second member **Missing**.

![Screenshot 38 — raid0-failure-simulation](images/raid0-failure-simulation/38-disk-management-striped-volume-failed-disk-missing.png)

*Screenshot 38 — Disk Management after power-on: the striped volume has Status Failed (no drive letter or label shown); Disk 1 is Dynamic and Online with its partition marked Failed; the second member is shown as Missing.*

A striped volume cannot work without all of its members, so losing one made the whole volume inaccessible. Details: [03 — RAID 0 Testing, Failure and Restoration](docs/03-RAID-0-TESTING-FAILURE-AND-RESTORATION.md).

`Get-Disk` listed only the OS disk. This is consistent with the widely reported limitation that the Storage cmdlets do not enumerate Dynamic Disks *(general knowledge, not separately tested here)*.

![Screenshot 33 — raid0-testing](images/raid0-testing/33-get-disk-output-os-disk-only.png)

*Screenshot 33 — Get-Disk output listing only Disk 0 (VMware virtual disk, Healthy, Online, 60 GB, GPT). The two 2 GB lab disks are not listed.*

## 8. RAID 0 restoration

The original `RAID-Lab-Disk2.vmdk` was reattached with **Use an existing virtual disk**. After power-on both disks were Online and the volume was Healthy again, and the original test file was readable.

![Screenshot 46 — raid0-restoration](images/raid0-restoration/46-disk-management-both-disks-online-healthy.png)

*Screenshot 46 — Disk Management after reattachment: RAID0-LAB (E:), Striped, Dynamic, NTFS, Healthy, 3.96 GB capacity, 3.94 GB free; Disk 1 and Disk 2 both Dynamic and Online.*

![Screenshot 51 — raid0-restoration](images/raid0-restoration/51-notepad-test-file-contents.png)

*Screenshot 51 — test.txt opened in Notepad from E:\RAID0-Test, displaying 'RAID 0 storage test successful'.*

> This was a **controlled disconnection of an intact disk**, not a destructive failure. It does **not** show that RAID 0 can reconstruct lost data.

## 9. RAID 1 configuration overview

**RAID 1** keeps a full copy of the data on each disk, so usable capacity equals one member. In Windows it is a **mirrored volume** on Dynamic Disks.

After the RAID 0 volume was deleted (not captured in a screenshot), both disks were Basic and unallocated again. **New Mirrored Volume** with both disks (2030 MB each) → **E:** → NTFS → **RAID1-LAB**. The wizard converted the Basic disks to Dynamic.

![Screenshot 59 — raid1-configuration](images/raid1-configuration/59-mirrored-wizard-summary.png)

*Screenshot 59 — Wizard summary: Volume type Mirror, Disks selected Disk 1 and Disk 2, volume size 2030 MB, drive letter E:, NTFS, label RAID1-LAB, quick format Yes.*

![Screenshot 61 — raid1-configuration](images/raid1-configuration/61-disk-management-mirror-healthy.png)

*Screenshot 61 — Disk Management: RAID1-LAB (E:), Layout Mirror, Type Dynamic, NTFS, Healthy, 1.98 GB capacity, 1.96 GB free; both disks Dynamic and Online.*

Details and theory: [04 — RAID 1 Mirrored Volume Configuration](docs/04-RAID-1-MIRRORED-VOLUME-CONFIGURATION.md).

## 10. RAID 1 testing and failure simulation

A test file was written and read (`RAID 1 mirror test successful`).

![Screenshot 66 — raid1-testing](images/raid1-testing/66-get-content-raid1-test-file.png)

*Screenshot 66 — Get-Content E:\RAID1-Test\test.txt returns 'RAID 1 mirror test successful'.*

The second RAID 1 virtual disk was then removed (VMware **Power Off**, VMDK preserved). With one member missing the volume was **still accessible**: `Test-Path` returned `True` and `Get-Content` returned the file text.

![Screenshot 72 — raid1-failure-simulation](images/raid1-failure-simulation/72-test-path-true-during-failure.png)

*Screenshot 72 — Test-Path "E:\RAID1-Test\test.txt" returns True.*

**Volume health is not member health.** In the same state `Get-Volume` reported **Healthy / OK**, while Disk Management reported **Failed Redundancy**:

![Screenshot 71 — raid1-failure-simulation](images/raid1-failure-simulation/71-get-volume-healthy-during-failure.png)

*Screenshot 71 — Get-Volume -DriveLetter E during the failure state: RAID1-LAB, NTFS, HealthStatus Healthy, OperationalStatus OK, 1.96 GB remaining of 1.98 GB.*

![Screenshot 69 — raid1-failure-simulation](images/raid1-failure-simulation/69-disk-management-failed-redundancy.png)

*Screenshot 69 — Disk Management after power-on: RAID1-LAB (E:), Mirror, Dynamic, NTFS, Status 'Failed Redundancy' (warning icon), 1.98 GB capacity, 1.96 GB free. Disk 1 is Dynamic, Online, 'Failed Redundancy'. Only Disk 0 and Disk 1 appear in the visible disk map.*

`Healthy` from `Get-Volume` only says the volume is mounted and usable. It is **not** proof that both mirror members were present, and the mirror was **not** fully redundant during this test (Disk Management says so). Details: [05 — RAID 1 Testing and Recovery](docs/05-RAID-1-TESTING-AND-RECOVERY.md).

## 11. Foreign Dynamic Disk import and restoration

The original VMDK was reattached. Disk Management listed the returned disk as **Dynamic, Foreign**:

![Screenshot 82 — raid1-restoration](images/raid1-restoration/82-disk-management-foreign-disk.png)

*Screenshot 82 — Disk Management after reattachment: RAID1-LAB (E:) still Mirror / Failed Redundancy on Disk 1; Disk 2 is listed as Dynamic and Foreign with a warning icon and no volume shown.*

It was recovered with **Import Foreign Disks**, which merges the disk's existing configuration and does **not** initialize or format it:

![Screenshot 83 — raid1-restoration](images/raid1-restoration/83-import-foreign-disks-dialog.png)

*Screenshot 83 — Import Foreign Disks dialog: 'Foreign disk group (1 of 1 disks)' checked, with Disks..., OK and Cancel buttons.*

**What Disk Management showed afterwards:**

![Screenshot 85 — raid1-restoration](images/raid1-restoration/85-volume-list-after-import-two-simple-volumes.png)

*Screenshot 85 — Volume list after the import: two entries, RAID1-LAB and RAID1-LAB (E:), both Layout Simple, Type Dynamic, NTFS, Healthy, 1.98 GB capacity, 1.96 GB free.*

Windows recognised the imported disk and its existing `RAID1-LAB` volume, and both volumes report Healthy. However, Disk Management lists them as **two Simple volumes**, not a Mirrored volume.

* **Demonstrated:** reattaching the original VMDK, Foreign Dynamic Disk recognition, the Import Foreign Disks procedure, and volume recognition after import.
* **Not demonstrated:** that mirror redundancy was re-established; any resynchronisation status; reading the test file after the import.

## 12. RAID 0 versus RAID 1

| Feature | RAID 0 | RAID 1 |
|---|---|---|
| Storage technique | Striping | Mirroring |
| Number of disks | 2 | 2 |
| Individual disk size | 2 GB | 2 GB |
| Usable capacity | About 4 GB (3.96 GB reported) | About 2 GB (1.98 GB reported) |
| Redundancy | None | Yes |
| Single-disk failure in this lab | Entire volume became inaccessible (Failed) | Volume stayed accessible (Failed Redundancy) |
| Typical use *(general)* | Scratch / regenerable data | Data where availability matters |

Capacity is not redundancy: the volume with twice the space was the one that failed completely. **No performance benchmarks were run**, so no throughput, IOPS or latency claims are made. Full comparison: [06](docs/06-RAID-0-VS-RAID-1-AND-VALIDATION.md).

## 13. Validation summary

| Check | Result |
|---|---|
| Thin-provisioned 2 GB disks created | Confirmed |
| Striped volume (4060 MB, E:, RAID0-LAB) created and tested | Confirmed |
| Striped volume with a member removed | Failed; member Missing |
| Striped volume after reattaching the original disk | Healthy; test file readable |
| Mirrored volume (2030 MB, E:, RAID1-LAB) created and tested | Confirmed |
| Mirrored volume with a member removed | Failed Redundancy; data still accessible |
| Reattached disk recognised as Foreign; import completed | Confirmed |
| Mirror redundancy re-established after import | **Not shown** (Simple volumes) |
| Performance benchmarks | **Not performed** |

## 14. Troubleshooting

Situations that actually occurred, with cause, diagnosis, resolution and verification: [07 — Troubleshooting](docs/07-TROUBLESHOOTING.md)

| Situation | Status |
|---|---|
| RAID 0 volume Failed, member Missing | Resolved by reattaching the disk |
| Restoring the RAID 0 virtual disk | Resolved |
| `Get-Volume` Healthy vs Disk Management Failed Redundancy | Explained |
| RAID 1 member Foreign; Import Foreign Disks | Import completed |
| Two Simple volumes after import | Open; not resolved in this lab |
| `Get-Disk` not listing dynamic disks | Explained (cmdlet limitation) |

## 15. Security and production considerations

* **RAID is not a backup.** It does not protect against deletion, corruption, malware or site loss.
* **Dynamic Disks are a legacy Windows storage technology.** This is a learning exercise, not a recommended design for a new production deployment; modern deployments generally favour Storage Spaces, hardware RAID or a platform storage layer.
* **Virtual disks on one host disk are not independent failure domains.**
* **Hard power-off** from the hypervisor is not a clean shutdown; do not use it as a routine procedure on a production server.
* **Verify before importing.** Use Import Foreign Disks only after confirming the disk is the intended one.
* **Least privilege.** The lab used the built-in `Administrator` account in a private lab; production systems should use named, audited administrative accounts.
* **Privacy.** The host user name and profile path visible in some VMware screenshots are redacted in the repository copies.

## 16. Useful PowerShell commands

**Used in this lab**

| Command | Purpose |
|---|---|
| `Get-Volume -DriveLetter E` | Show label, file system, health, size and free space |
| `New-Item -Path E:\RAID0-Test -ItemType Directory` | Create a test directory (`RAID1-Test` for RAID 1) |
| `"RAID 0 storage test successful" \| Out-File E:\RAID0-Test\test.txt` | Write a test file (RAID 1 used `RAID 1 mirror test successful`) |
| `Test-Path "E:\RAID0-Test\test.txt"` | Check that the file exists |
| `Get-Content "E:\RAID0-Test\test.txt"` | Read the file |
| `Get-Disk` | List disks (does not list the dynamic lab disks) |

`diskmgmt.msc` (Run dialog) opens Disk Management. The RAID 0 `Test-Path` output was not captured in a screenshot.

**Not used in this lab** — `diskpart` (`list disk`, `list volume`) can inspect dynamic disks outside Disk Management.

## 17. Repository documentation

| Document | Content |
|---|---|
| [01 — Lab Environment and VMware Configuration](docs/01-LAB-ENVIRONMENT-AND-VMWARE-CONFIGURATION.md) | Environment, VMware disk creation, thin provisioning |
| [02 — RAID 0 Striped Volume Configuration](docs/02-RAID-0-STRIPED-VOLUME-CONFIGURATION.md) | RAID 0 theory and Disk Management steps |
| [03 — RAID 0 Testing, Failure and Restoration](docs/03-RAID-0-TESTING-FAILURE-AND-RESTORATION.md) | PowerShell tests, disk disconnection, restoration |
| [04 — RAID 1 Mirrored Volume Configuration](docs/04-RAID-1-MIRRORED-VOLUME-CONFIGURATION.md) | RAID 1 theory and mirrored volume creation |
| [05 — RAID 1 Testing and Recovery](docs/05-RAID-1-TESTING-AND-RECOVERY.md) | Tests, disk disconnection, Foreign disk import |
| [06 — RAID 0 vs RAID 1 and Validation](docs/06-RAID-0-VS-RAID-1-AND-VALIDATION.md) | Comparison, validation, limitations |
| [07 — Troubleshooting](docs/07-TROUBLESHOOTING.md) | Issues encountered |
| [SCREENSHOT-INDEX](docs/SCREENSHOT-INDEX.md) | All 85 screenshots with original filenames |

## 18. Repository structure

```text
Windows-Server-2022-RAID-0-RAID-1-Storage-Administration-Lab/
├── README.md
├── .gitignore
├── docs/
│   ├── 01-LAB-ENVIRONMENT-AND-VMWARE-CONFIGURATION.md
│   ├── 02-RAID-0-STRIPED-VOLUME-CONFIGURATION.md
│   ├── 03-RAID-0-TESTING-FAILURE-AND-RESTORATION.md
│   ├── 04-RAID-1-MIRRORED-VOLUME-CONFIGURATION.md
│   ├── 05-RAID-1-TESTING-AND-RECOVERY.md
│   ├── 06-RAID-0-VS-RAID-1-AND-VALIDATION.md
│   ├── 07-TROUBLESHOOTING.md
│   └── SCREENSHOT-INDEX.md
└── images/
    ├── vmware-configuration/          (15)
    ├── raid0-configuration/           (13)
    ├── raid0-testing/                 (6)
    ├── raid0-failure-simulation/      (4)
    ├── raid0-restoration/             (13)
    ├── raid1-configuration/           (11)
    ├── raid1-testing/                 (4)
    ├── raid1-failure-simulation/      (11)
    └── raid1-restoration/             (8)
```

## 19. Final outcome

* Two Windows software RAID volumes were built on two 2 GB thin-provisioned virtual disks and verified with PowerShell.
* RAID 0: the volume failed completely when one member was removed and returned to Healthy, with its data readable, when the same intact disk was reattached.
* RAID 1: the volume stayed accessible with one member removed. Disk Management reported Failed Redundancy while `Get-Volume` reported Healthy, which is why the two views must not be confused.
* After reattaching the original VMDK, Windows recognised the disk as a Foreign Dynamic Disk and **Import Foreign Disks** completed. The resulting volumes show as Simple, so mirror redundancy was not shown to be re-established.

## 20. What this lab demonstrates

Practical junior-level Windows Server storage administration: VMware virtual disk handling, Disk Management with GPT and Dynamic Disks, creating striped and mirrored volumes, PowerShell verification, careful reading of Disk Management status versus volume-level health, Foreign Dynamic Disk import, and documenting results without overstating them. It is a lab exercise on virtual disks, not enterprise production experience.
