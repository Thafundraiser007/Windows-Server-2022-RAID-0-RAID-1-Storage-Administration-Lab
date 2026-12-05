# 06 — RAID 0 vs RAID 1 and Validation

[← 05 — RAID 1 Testing and Recovery](05-RAID-1-TESTING-AND-RECOVERY.md) | [README](../README.md) | [Next: 07 — Troubleshooting →](07-TROUBLESHOOTING.md)

---

## 1. Side-by-side comparison

The "In this lab" column uses the actual configuration. The "General characteristics" column is background knowledge and was **not** measured here.

| Feature | RAID 0 (Striped) | RAID 1 (Mirrored) |
|---|---|---|
| Storage technique | Striping: data chunks alternate across members | Mirroring: identical data written to both members |
| Number of disks | 2 | 2 |
| Individual disk size | 2 GB (2030 MB used per disk) | 2 GB (2030 MB used per disk) |
| Usable capacity | 4060 MB, reported as 3.96 GB | 2030 MB, reported as 1.98 GB |
| Redundancy | None | Yes: a full second copy |
| Fault tolerance | None | Survives the loss of one member |
| Single-disk failure | Entire volume became inaccessible (Status Failed, screenshot 38) | Volume stayed accessible; Disk Management reported Failed Redundancy (screenshot 69) |
| Drive letter / label | E: / RAID0-LAB | E: / RAID1-LAB |
| Windows technology | Dynamic Disks, striped volume (software RAID) | Dynamic Disks, mirrored volume (software RAID) |
| Typical use cases *(general)* | Temporary or scratch data that is protected elsewhere or easy to regenerate | Data where availability matters, such as OS volumes or small critical data sets |

![Screenshot 28 — raid0-configuration](../images/raid0-configuration/28-striped-volume-on-both-disks-healthy.png)

*Screenshot 28 — Disk map after creation: both disks carry RAID0-LAB, 1.98 GB NTFS, Healthy, drawn in the striped-volume colour.*

![Screenshot 62 — raid1-configuration](../images/raid1-configuration/62-disk-map-mirror-both-members.png)

*Screenshot 62 — Crop of the disk map: both disks carry RAID1-LAB (E:), 1.98 GB NTFS, Healthy, drawn in the mirrored-volume colour.*

---

## 2. Storage capacity versus data redundancy

Capacity and redundancy trade against each other on the same hardware:

| Layout on two 2030 MB extents | Usable | What the rest buys |
|---|---|---|
| Striped (RAID 0) | 4060 MB | Nothing: all space holds unique data |
| Mirrored (RAID 1) | 2030 MB | A second, complete copy of the data |

More usable space does not mean more protection. The RAID 0 volume offered twice the capacity of the RAID 1 volume and, in this lab, failed completely when one member was disconnected. The RAID 1 volume offered half the capacity and kept serving data in the same situation. Neither is a substitute for backups: both volumes replicate or distribute whatever is written, including accidental deletions, corruption and ransomware.

---

## 3. Performance: theory versus measurement

**No formal storage performance benchmarks were performed in this lab.** The lab produced no throughput, IOPS or latency results, and none are claimed.

General RAID theory *(not observed here)*:

* **RAID 0** can increase throughput because I/O is spread across both members, but it adds no redundancy and the benefit depends on the workload and hardware.
* **RAID 1** typically has write performance close to a single disk (every write must reach both members) and may serve reads from either copy.
* Both volumes here sit on **virtual** disks whose files live on the same host storage, so the results of this lab could not be taken as representative of two independent physical disks even if they had been measured.

---

## 4. Validation summary

| Check | Result | Evidence |
|---|---|---|
| Lab disks created at 2 GB, thin provisioned, single-file | Confirmed | Screenshots 06, 07, 12, 13 |
| Thin provisioning visible on the host | 320 KB at creation; 6.1 MB later | Screenshots 09, 36 |
| Disks initialized as GPT and converted to Dynamic (RAID 0) | Confirmed | Screenshots 18, 21, 22 |
| Striped volume created: 4060 MB, E:, NTFS, RAID0-LAB | Confirmed | Screenshots 24, 27, 28 |
| Data written to and read from the striped volume | Confirmed | Screenshots 30–32, 51 |
| Striped volume with one member removed | Status Failed; second member shown Missing | Screenshot 38 |
| Striped volume after reattaching the original disk | Healthy, both members Online, test file readable | Screenshots 46–51 |
| Mirrored volume created: 2030 MB, E:, NTFS, RAID1-LAB | Confirmed (disks converted to Dynamic by the wizard) | Screenshots 56, 59, 60, 61 |
| Data written to and read from the mirrored volume | Confirmed | Screenshots 65, 66 |
| Mirrored volume with one member removed | Disk Management: Failed Redundancy. Volume still accessible; `Test-Path` True; file readable | Screenshots 69–77 |
| Reconnected disk recognised as Foreign Dynamic Disk | Confirmed | Screenshot 82 |
| Import Foreign Disks completed | Confirmed; both volumes Healthy | Screenshots 83–85 |

![Screenshot 69 — raid1-failure-simulation](../images/raid1-failure-simulation/69-disk-management-failed-redundancy.png)

*Screenshot 69 — Disk Management after power-on: RAID1-LAB (E:), Mirror, Dynamic, NTFS, Status 'Failed Redundancy' (warning icon), 1.98 GB capacity, 1.96 GB free. Disk 1 is Dynamic, Online, 'Failed Redundancy'. Only Disk 0 and Disk 1 appear in the visible disk map.*

![Screenshot 85 — raid1-restoration](../images/raid1-restoration/85-volume-list-after-import-two-simple-volumes.png)

*Screenshot 85 — Volume list after the import: two entries, RAID1-LAB and RAID1-LAB (E:), both Layout Simple, Type Dynamic, NTFS, Healthy, 1.98 GB capacity, 1.96 GB free.*

### 4.1 What was **not** validated

* Any performance benchmark.
* A re-established mirror after the import. The post-import volumes are **Simple**.
* Resynchronisation status or progress.
* File contents on either volume after the RAID 1 import.
* A physical disk failure, a power-loss scenario, or a production-grade disaster-recovery test.
* Backup and restore of the data.

### 4.2 Limitations of the evidence

* The RAID 0 `Test-Path` command output was not captured. File existence is shown in Explorer and Notepad instead.
* The deletion of the RAID 0 volume and the return of the disks to Basic between the two exercises were not captured.
* No screenshot captured a guest-initiated shutdown. Disks were removed after VMware **Power Off** operations.
* For RAID 1, the status of the removed disk in Disk Management was not captured.

---

## 5. Production and security considerations

* **RAID is not a backup.** It protects against some hardware failures, not deletion, corruption, malware or site loss.
* **Dynamic Disks are a legacy Windows storage technology.** Modern Windows Server deployments generally favour Storage Spaces, hardware RAID or a platform storage layer. This lab is a learning exercise, not a recommended design for a new production deployment.
* **Software RAID on virtual disks** shares the fate of the host storage underneath it. Two VMDK files on one host disk are not independent failure domains.
* **Operational care:** removing or reattaching disks should follow change control, and `Import Foreign Disks` should only be used after confirming the disk is the intended one.
* **Least privilege:** the lab used the built-in `Administrator` account in a private lab. A production server would use named administrative accounts with auditing.

---

[← 05 — RAID 1 Testing and Recovery](05-RAID-1-TESTING-AND-RECOVERY.md) | [README](../README.md) | [Next: 07 — Troubleshooting →](07-TROUBLESHOOTING.md)
