# 07 — Troubleshooting

[← 06 — RAID 0 vs RAID 1 and Validation](06-RAID-0-VS-RAID-1-AND-VALIDATION.md) | [README](../README.md)

This document lists only the situations that actually occurred in the lab and are supported by screenshots. Each entry gives the symptom, cause, diagnosis, resolution and verification, and says where the evidence has gaps.

| # | Situation | Status |
|---|---|---|
| 1 | RAID 0 volume Failed, member disk Missing | Cause known (controlled removal); resolved |
| 2 | Restoring the RAID 0 virtual disk | Resolved |
| 3 | RAID 1 volume reports Failed Redundancy while `Get-Volume` says Healthy | Explained |
| 4 | RAID 1 member shown as Foreign Dynamic Disk; Import Foreign Disks | Import completed |
| 5 | After import: two Simple volumes instead of a Mirrored volume | **Open — not resolved in this lab** |
| 6 | `Get-Disk` does not list the lab disks | Explained (cmdlet limitation) |

---

## 1. RAID 0 member disk Missing; volume Failed

**Symptom.** After the second lab disk was removed in VMware and the VM restarted, Disk Management showed the striped volume with Status **Failed**, Disk 1 Online with a Failed partition, and the second member as **Missing**.

![Screenshot 38 — raid0-failure-simulation](../images/raid0-failure-simulation/38-disk-management-striped-volume-failed-disk-missing.png)

*Screenshot 38 — Disk Management after power-on: the striped volume has Status Failed (no drive letter or label shown); Disk 1 is Dynamic and Online with its partition marked Failed; the second member is shown as Missing.*

**Cause.** The second virtual disk had been removed from the VM configuration deliberately (screenshots 35–37). A striped volume cannot function without all of its members.

**Diagnosis.** In Disk Management, the volume status and the disk map showed the missing member. The disk files themselves were intact on the host (the `.vmdk` was not deleted).

**Solution.** Reattach the original virtual disk (problem 2).

**Verification.** See problem 2.

---

## 2. Restoring the original RAID 0 virtual disk

**Symptom.** Striped volume inaccessible after the disk disconnection (problem 1).

**Solution.** Power off the VM, then **Add → Hard Disk → Use an existing virtual disk** and select `RAID-Lab-Disk2.vmdk`, then power on.

![Screenshot 44 — raid0-restoration](../images/raid0-restoration/44-existing-disk-raid-lab-disk2.png)

*Screenshot 44 — Select an Existing Disk step with RAID-Lab-Disk2.vmdk entered as the existing disk file.*

![Screenshot 45 — raid0-restoration](../images/raid0-restoration/45-reattached-disk-listed.png)

*Screenshot 45 — Crop of the device list showing the re-added New Hard Disk (NVMe) entry.*

**Verification.** Disk Management shows both disks Online and the striped volume Healthy; the original test file reads correctly.

![Screenshot 46 — raid0-restoration](../images/raid0-restoration/46-disk-management-both-disks-online-healthy.png)

*Screenshot 46 — Disk Management after reattachment: RAID0-LAB (E:), Striped, Dynamic, NTFS, Healthy, 3.96 GB capacity, 3.94 GB free; Disk 1 and Disk 2 both Dynamic and Online.*

![Screenshot 51 — raid0-restoration](../images/raid0-restoration/51-notepad-test-file-contents.png)

*Screenshot 51 — test.txt opened in Notepad from E:\RAID0-Test, displaying 'RAID 0 storage test successful'.*

**Note.** The disk was only disconnected, never damaged. This is a recovery of an intact disk and does not imply RAID 0 can rebuild lost data.

---

## 3. RAID 1 volume "Failed Redundancy" while `Get-Volume` reports Healthy

**Symptom.** With one mirror member removed, PowerShell reported the volume as Healthy and OK, while Disk Management showed Failed Redundancy.

![Screenshot 69 — raid1-failure-simulation](../images/raid1-failure-simulation/69-disk-management-failed-redundancy.png)

*Screenshot 69 — Disk Management after power-on: RAID1-LAB (E:), Mirror, Dynamic, NTFS, Status 'Failed Redundancy' (warning icon), 1.98 GB capacity, 1.96 GB free. Disk 1 is Dynamic, Online, 'Failed Redundancy'. Only Disk 0 and Disk 1 appear in the visible disk map.*

![Screenshot 71 — raid1-failure-simulation](../images/raid1-failure-simulation/71-get-volume-healthy-during-failure.png)

*Screenshot 71 — Get-Volume -DriveLetter E during the failure state: RAID1-LAB, NTFS, HealthStatus Healthy, OperationalStatus OK, 1.96 GB remaining of 1.98 GB.*

**Cause.** The two tools report different things. `Get-Volume` reports the volume as mounted and accessible. Disk Management reports the state of the mirror and its member disks.

**Diagnosis.** Disk Management is the member-level view. Do not use a `Healthy` result from `Get-Volume` to conclude that both members are present.

**Solution / verification.** Access to the data was verified directly (`Test-Path` True, `Get-Content` read), and the degraded mirror state was read from Disk Management. The member disk was then reconnected (problem 4).

![Screenshot 72 — raid1-failure-simulation](../images/raid1-failure-simulation/72-test-path-true-during-failure.png)

*Screenshot 72 — Test-Path "E:\RAID1-Test\test.txt" returns True.*

---

## 4. RAID 1 member shown as Foreign Dynamic Disk; Import Foreign Disks

**Symptom.** After the original VMDK was reattached, Disk Management listed the returned disk as **Dynamic, Foreign**.

![Screenshot 82 — raid1-restoration](../images/raid1-restoration/82-disk-management-foreign-disk.png)

*Screenshot 82 — Disk Management after reattachment: RAID1-LAB (E:) still Mirror / Failed Redundancy on Disk 1; Disk 2 is listed as Dynamic and Foreign with a warning icon and no volume shown.*

**Cause.** Windows flags a dynamic disk as Foreign when the disk's configuration belongs to a disk group not present in the local system's configuration. The screenshots do not show why this particular disk was classified that way.

**Diagnosis.** Disk Management's disk map shows the Foreign state and a warning icon.

**Solution.** Right-click the Foreign disk, choose **Import Foreign Disks…**, confirm the disk group and click **OK**. This merges the disk's existing configuration without initializing or formatting it.

![Screenshot 83 — raid1-restoration](../images/raid1-restoration/83-import-foreign-disks-dialog.png)

*Screenshot 83 — Import Foreign Disks dialog: 'Foreign disk group (1 of 1 disks)' checked, with Disks..., OK and Cancel buttons.*

**Verification.** After the import, Disk Management listed the disk as Dynamic and Online and recognised its `RAID1-LAB` volume as Healthy (screenshots 84 and 85, see problem 5).

---

## 5. After import: two Simple volumes instead of a Mirrored volume — open item

**Symptom.** After the import, the legend shows **Simple volume** and the volume list contains two volumes, `RAID1-LAB` and `RAID1-LAB (E:)`, both **Simple**, **Dynamic**, Healthy.

![Screenshot 84 — raid1-restoration](../images/raid1-restoration/84-disk-map-after-import-two-simple-volumes.png)

*Screenshot 84 — Disk map after the import: Disk 1 shows RAID1-LAB (E:) and Disk 2 shows RAID1-LAB (no drive letter), each 1.98 GB NTFS, Healthy. The legend lists 'Simple volume' (olive), not 'Mirrored volume'.*

![Screenshot 85 — raid1-restoration](../images/raid1-restoration/85-volume-list-after-import-two-simple-volumes.png)

*Screenshot 85 — Volume list after the import: two entries, RAID1-LAB and RAID1-LAB (E:), both Layout Simple, Type Dynamic, NTFS, Healthy, 1.98 GB capacity, 1.96 GB free.*

**Cause.** Not established. The screenshots do not show what produced Simple layouts, and none is claimed.

**Diagnosis.** Disk Management's Layout column and legend are explicit that the volumes are Simple, not Mirror.

**Resolution.** None performed. The lab outcome is limited to **successful disk import and volume recognition**. Mirror redundancy was **not** shown to be re-established, and no resynchronisation was observed. Restoring redundancy would require further steps that were not carried out (for example adding a mirror to a single-disk volume).

**Verification gap.** The test file was not read from either volume after the import.

---

## 6. `Get-Disk` does not list the lab disks

**Symptom.** `Get-Disk` listed only Disk 0 in both exercises, even though Disk Management showed Disks 1 and 2.

![Screenshot 33 — raid0-testing](../images/raid0-testing/33-get-disk-output-os-disk-only.png)

*Screenshot 33 — Get-Disk output listing only Disk 0 (VMware virtual disk, Healthy, Online, 60 GB, GPT). The two 2 GB lab disks are not listed.*

![Screenshot 63 — raid1-testing](../images/raid1-testing/63-get-disk-output-os-disk-only.png)

*Screenshot 63 — Get-Disk output listing only Disk 0 (60 GB, GPT, Healthy, Online); the lab disks are not listed.*

**Cause.** *(general knowledge)* The Storage-module cmdlets are widely reported not to enumerate Dynamic Disks. This lab observed the output but did not run a controlled test to prove the cause.

**Diagnosis.** Disk Management showed both lab disks as Dynamic and Online, and `Get-Volume` reported the dynamic volume `E:`.

**Solution.** Use Disk Management (or `diskpart`, not used here) to inspect dynamic disks; treat a short `Get-Disk` listing as expected behaviour rather than a fault.

---

[← 06 — RAID 0 vs RAID 1 and Validation](06-RAID-0-VS-RAID-1-AND-VALIDATION.md) | [README](../README.md)
