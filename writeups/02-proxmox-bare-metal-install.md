# 02 — Bare-Metal Proxmox VE Installation & Network Troubleshooting

## Objective
Deploy **Proxmox VE 9.3.1** bare-metal on a Lenovo ThinkCentre M720q Tiny to serve as the primary Type-1 hypervisor for the homelab, and establish headless management access over the local network.

## Hardware & Environment
- **Host:** Lenovo ThinkCentre M720q Tiny (BIOS `M1UKT79A`)
- **Storage:** 256GB SK hynix SC311 SATA SSD (`/dev/sda`)
- **Installer:** Ventoy Multi-Boot USB (`proxmox-ve_9.3-1.iso`)
- **Network:** Connected via onboard Intel I219-V Gigabit NIC to home router LAN 

---

## 1. BIOS Configuration
Before installing the hypervisor, the following firmware settings were configured in the Lenovo BIOS Setup Utility:
- **Intel Virtualization Technology (VT-x):** `Enabled`
- **Intel VT-d:** `Enabled` *(required for upcoming PCIe NIC passthrough)*
- **After Power Loss:** `Power On` *(automatic recovery after outages)*
- **Secure Boot:** `Disabled`
- **Boot Mode:** `UEFI`

## 2. Bare-Metal Installation
1. Booted into the Startup Device Menu (`F12`) and selected **`UEFI: USB, Partition 2`** to launch Ventoy.
2. Selected `proxmox-ve_9.3-1.iso` and ran the **Graphical Installer**.
3. Targeted the internal 256GB SSD (`/dev/sda`), set timezone (`America/New_York`), configured a strong `root` passphrase, and completed the installation.

---

## 3. Troubleshooting: Management Subnet Mismatch
### Issue
After rebooting, the Proxmox console displayed the default fallback management address (`https://192.168.100.2:8006`), and attempts to reach the web UI from a laptop on the home network timed out (`ERR_CONNECTION_TIMED_OUT`).

### Root Cause
Proxmox did not pull a DHCP lease during installation and fell back to `192.168.100.2/24`, while the local router and client devices operate on the `192.168.86.0/24` subnet.

### Resolution
1. Verified the local network gateway (`192.168.86.1`) via `ipconfig` on the management laptop.
2. Updated the Linux bridge (`vmbr0`) static IP and gateway in `/etc/network/interfaces`:
   ```text
   auto vmbr0
   iface vmbr0 inet static
       address 192.168.86.2/24
       gateway 192.168.86.1
       bridge-ports nic0
       bridge-stp off
       bridge-fd 0

       <img width="1917" height="831" alt="proxmox-dashboard png" src="https://github.com/user-attachments/assets/d8e57de0-ec99-43a4-b595-0b295c14838a" />

