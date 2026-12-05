# 01 — Lab Environment and VMware Configuration

[← Back to README](../README.md) | [Next: 02 — RAID 0 Striped Volume Configuration →](02-RAID-0-STRIPED-VOLUME-CONFIGURATION.md)

This document records the lab environment and the VMware Workstation steps used to add the two virtual disks that were reused for both the RAID 0 and the RAID 1 exercises.

> **Evidence convention.** Statements marked *(observed)* are supported by a screenshot in this repository. Statements marked *(general knowledge)* are standard technical background and were not measured in this lab. Statements marked *(lab notes)* come from the author's own notes and are not visible in a screenshot.

---

## 1. Environment summary

| Item | Value | Source |
|---|---|---|
| Hypervisor | VMware Workstation (VM hardware compatibility: Workstation 17.5 or later) | observed |
| Guest operating system | Windows Server 2022 (existing VM, reused) | observed |
| Host operating system | Windows 11 | lab notes |
| Guest memory / CPUs | 2 GB / 2 processors | observed |
| System (OS) disk | 60 GB virtual NVMe disk, never used as a RAID member | observed |
| Network adapters | NAT, Custom (VMnet3), Custom (VMnet2) — not used by this lab | observed |
| Host free space before the exercise | 17.9 GB ("System free" in VM settings) | observed |
| Added lab disks | Two 2 GB virtual NVMe disks | observed |
| Disk allocation | Thin provisioned ("Allocate all disk space now" unchecked), single-file | observed |
| Lab disk files | `RAID-Lab-Disk1.vmdk`, `RAID-Lab-Disk2.vmdk` | observed |
| RAID technology | Windows software RAID on Dynamic Disks (Disk Management) | observed |
| Hardware RAID controller | None. Storage Spaces was **not** used. | — |

![Screenshot 01 — vmware-configuration](../images/vmware-configuration/01-vm-powered-off-baseline-hardware.png)

*Screenshot 01 — VMware Workstation showing the Windows Server 2022 VM powered off, with 2 GB memory, 2 processors, a 60 GB NVMe hard disk and three network adapters, before any lab disks are added.*

The "NVMe" label refers to the **virtual** disk controller type chosen in VMware's Add Hardware Wizard. It is not a physical NVMe device, and nothing in this lab measures NVMe performance.

Server Manager (screenshot 16, [document 02](02-RAID-0-STRIPED-VOLUME-CONFIGURATION.md)) shows that the reused server also carries AD DS and DNS roles from earlier work. Those roles play no part in this lab.

> **Privacy note.** The VMware settings windows display the Windows user profile path of the host. In the repository copies of the affected screenshots that path is blacked out. The original screenshots are preserved unchanged outside the repository. See the redaction note in [SCREENSHOT-INDEX.md](SCREENSHOT-INDEX.md).

---

## 2. Baseline — existing VM and OS disk

The VM was powered off and its settings opened. The existing 60 GB disk was inspected first to confirm it is the OS disk and to record the host-side free space.

![Screenshot 02 — vmware-configuration](../images/vmware-configuration/02-os-disk-properties-host-free-space.png)

*Screenshot 02 — Virtual Machine Settings with the existing 60 GB OS virtual disk selected. The capacity panel reports 17.9 GB system free and states that disk space is not preallocated.*

The capacity panel reports 17.9 GB of host free space and "Disk space is not preallocated for this hard disk", which matches the author's approximately 18 GB starting figure.

---

## 3. Adding the first virtual disk (`RAID-Lab-Disk1.vmdk`)

Procedure (screenshots 03–08):

1. Virtual Machine Settings → **Add…** → **Hard Disk**.
2. Disk type: **NVMe (Recommended)**.
3. **Create a new virtual disk**.
4. Maximum disk size **2 GB**, **Allocate all disk space now** left **unchecked**, **Store virtual disk as a single file**.
5. File name **`RAID-Lab-Disk1.vmdk`**.

![Screenshot 03 — vmware-configuration](../images/vmware-configuration/03-add-hardware-wizard-hard-disk.png)

*Screenshot 03 — Add Hardware Wizard, Hardware Type step, with Hard Disk selected.*

![Screenshot 04 — vmware-configuration](../images/vmware-configuration/04-disk-type-nvme-disk1.png)

*Screenshot 04 — Select a Disk Type step with NVMe (Recommended) selected for the first new virtual disk.*

![Screenshot 05 — vmware-configuration](../images/vmware-configuration/05-create-new-virtual-disk-disk1.png)

*Screenshot 05 — Select a Disk step with Create a new virtual disk selected for the first lab disk.*

![Screenshot 06 — vmware-configuration](../images/vmware-configuration/06-capacity-2gb-thin-single-file-disk1.png)

*Screenshot 06 — Specify Disk Capacity step: maximum disk size 2 GB, Allocate all disk space now unchecked (thin provisioned), Store virtual disk as a single file selected.*

The unchecked allocation box is the evidence for thin provisioning. VMware's own wording on this page is that the virtual disk "starts small and grows as you add data to it."

![Screenshot 07 — vmware-configuration](../images/vmware-configuration/07-disk-file-name-raid-lab-disk1.png)

*Screenshot 07 — Specify Disk File step naming the first lab disk RAID-Lab-Disk1.vmdk (one 2 GB disk file).*

![Screenshot 08 — vmware-configuration](../images/vmware-configuration/08-disk1-added-to-device-list.png)

*Screenshot 08 — Crop of the VM device list showing the first New Hard Disk (NVMe), 2 GB, added beside the 60 GB OS disk.*

---

## 4. Adding the second virtual disk (`RAID-Lab-Disk2.vmdk`)

The same wizard was run a second time. Screenshot 09 also records the first disk's size on the host immediately after creation: **320 KB**.

![Screenshot 09 — vmware-configuration](../images/vmware-configuration/09-wizard-reopened-disk1-320kb-on-host.png)

*Screenshot 09 — Add Hardware Wizard reopened for the second disk. The first lab disk (RAID-Lab-Disk1.vmdk) reports a current size of 320 KB on the host.*

![Screenshot 10 — vmware-configuration](../images/vmware-configuration/10-disk-type-nvme-disk2.png)

*Screenshot 10 — Select a Disk Type step with NVMe (Recommended) selected for the second new virtual disk.*

![Screenshot 11 — vmware-configuration](../images/vmware-configuration/11-create-new-virtual-disk-disk2.png)

*Screenshot 11 — Select a Disk step with Create a new virtual disk selected for the second lab disk.*

![Screenshot 12 — vmware-configuration](../images/vmware-configuration/12-capacity-2gb-thin-single-file-disk2.png)

*Screenshot 12 — Specify Disk Capacity step for the second disk: 2 GB maximum, Allocate all disk space now unchecked, single-file storage.*

![Screenshot 13 — vmware-configuration](../images/vmware-configuration/13-disk-file-name-raid-lab-disk2.png)

*Screenshot 13 — Specify Disk File step naming the second lab disk RAID-Lab-Disk2.vmdk.*

![Screenshot 14 — vmware-configuration](../images/vmware-configuration/14-both-lab-disks-added-to-device-list.png)

*Screenshot 14 — Crop of the VM device list showing two New Hard Disk (NVMe) 2 GB entries below the 60 GB OS disk.*

![Screenshot 15 — vmware-configuration](../images/vmware-configuration/15-vm-summary-two-2gb-disks.png)

*Screenshot 15 — VM summary after the wizard: Hard Disk (NVMe) 60 GB plus Hard Disk 2 (NVMe) 2 GB and Hard Disk 3 (NVMe) 2 GB.*

After the wizard the VM lists the 60 GB OS disk plus **Hard Disk 2** and **Hard Disk 3**, both 2 GB. By creation order, Hard Disk 2 is `RAID-Lab-Disk1.vmdk` and Hard Disk 3 is `RAID-Lab-Disk2.vmdk`; inside Windows they appear as **Disk 1** and **Disk 2** (documents 02 and 04). The screenshots confirm the creation order and the file names, but the VMware device-to-file mapping itself is inferred from that order.

---

## 5. Thin provisioning — what the evidence shows

| Moment | Host-side size of the lab disk | Screenshot |
|---|---|---|
| Immediately after creation (Disk 1) | 320 KB | 09 |
| After the RAID 0 volume was created, formatted and a test file written (Disk 2, Hard Disk 3) | 6.1 MB | 36 |
| Host free space at the later point | 16.5 GB (was 17.9 GB at the start) | 36 |

Both lab disks together can grow to at most about 4 GB on the host. Because both disks were reused for RAID 0 and RAID 1, the lab needed only two small virtual disk files instead of four.

---

## 6. Preserving the VMDK files

Throughout the lab, a disk was only ever removed from the VM's configuration (VMware **Remove** on the device). The `.vmdk` files were never deleted. The later "Use an existing virtual disk" steps in documents 03 and 05 reattach `RAID-Lab-Disk2.vmdk`, which would not have been possible had the file been deleted.

---

[← Back to README](../README.md) | [Next: 02 — RAID 0 Striped Volume Configuration →](02-RAID-0-STRIPED-VOLUME-CONFIGURATION.md)
