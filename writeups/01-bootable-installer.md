# 01 - Multi-Boot Bare-Metal Hypervisor Installer

## Objective
Create a reusable, multi-boot USB installer capable of deploying bare-metal hypervisors, firewalls, and Linux utilities from a single flash drive without reflashing for each OS.

---

## Tools & Images Used
* **Bootloader Utility:** Ventoy (`Ventoy2Disk 1.1.19`)
* **Target Hypervisor ISO:** Proxmox VE (`proxmox-ve_9.3-1.iso`)
* **Target Host:** Lenovo ThinkCentre M720q Tiny (Intel Core i5-8400T, 16GB RAM, 256GB SSD)
* **Media:** USB Flash Drive

---

## Why Ventoy?
Instead of burning a single ISO per USB drive with tools like Rufus or BalenaEtcher, Ventoy formats the drive once and allows dragging and dropping multiple `.iso` files directly onto the main partition. This makes it easy to keep Proxmox VE, OPNsense/pfSense, and a Linux live recovery image on one drive for future lab rebuilds.

---

## Preparation Steps

1. **Download & Verify**
   * Downloaded `Ventoy2Disk` and the official Proxmox VE ISO.

2. **Initialize the USB Drive**
   * Launched `Ventoy2Disk.exe` and selected the target USB drive.
   * Configured partition style as **GPT** (for UEFI systems) and enabled **Secure Boot Support** (if required).
   * Clicked **Install** to format the drive and write the Ventoy bootloader.
   * <img width="1392" height="1353" alt="image" src="https://github.com/user-attachments/assets/243ef5a3-bf15-4271-b654-c1f344146bb0" />


3. **Load ISOs**
   * Copied `proxmox-ve_9.3-1.iso` directly into the root of the newly created Ventoy partition.

---

## Target BIOS/UEFI Checklist (ThinkCentre M720q)
Before booting into the installer, verify the following firmware settings (`F1` for BIOS, `F12` for Boot Menu on Lenovo):
- [ ] **Intel Virtualization Technology (VT-x):** Enabled
- [ ] **Intel VT-d (IOMMU):** Enabled *(required for PCIe/NIC passthrough)*
- [ ] **Secure Boot:** Disabled *(or enroll Ventoy MOK key on first boot)*
- [ ] **Boot Mode:** UEFI

---

## Verification & Notes
* **Boot Test:** `[Pending / Verified — booted into Ventoy menu and launched Proxmox VE installer]`
* **Issues Encountered:** `[Log any BIOS quirks, Secure Boot prompts, or NIC detection notes here]`
