# Network & Security Homelab

A hands-on homelab built to practice enterprise networking, firewall configuration, VLAN segmentation, and security monitoring.

## Objectives
- Design and deploy a segmented multi-VLAN network using a dedicated hardware router/firewall
- Practice Layer 2/3 switching, trunking, inter-VLAN routing, and ACLs
- Implement network monitoring, DNS filtering, and packet analysis
- Document configurations, network diagrams, and troubleshooting workflows

---

## Hardware Inventory

| Device | Role | Key Specs / Notes |
| :--- | :--- | :--- |
| **Lenovo ThinkCentre M720q Tiny** | Router / Firewall *(or Hypervisor)* | Upgraded with PCIe riser + **Intel I340-T4** quad-port 1GbE NIC |
| **Cisco Catalyst 3560-CG** | Core L2/L3 Switching | 802.1Q VLAN tagging, trunking, STP |
| **Raspberry Pi 4 Model B** | Utility / Monitoring Node | 1GB RAM — DNS (Pi-hole/Unbound), logging, or jump box |
| **Desktop / Laptop** | Management & VM Host | Wireshark, SSH/Console management, virtual lab VMs |

---

## Network Topology
```mermaid
flowchart TD
    ISP(("ISP / WAN<br/>(Internet)")) -->|Ethernet| FW["Lenovo ThinkCentre M720q<br/>Router / Firewall / Proxmox<br/>(Quad-Port 1GbE NIC)"]
    FW -->|"802.1Q Trunk<br/>(VLANs 10, 20, 30, 40)"| SW["Managed Switch<br/>(L2/L3 Switching)"]
    SW -->|"VLAN 10"| MGMT["MGMT - 10.0.10.0/24<br/>Admin PC / Switch & FW UI"]
    SW -->|"VLAN 20"| LAN["LAN - 10.0.20.0/24<br/>Trusted Personal Devices"]
    SW -->|"VLAN 30"| LAB["LAB - 10.0.30.0/24<br/>Test VMs & Raspberry Pi 4<br/>(DNS / Monitoring)"]
    SW -->|"VLAN 40"| IOT["IOT - 10.0.40.0/24<br/>Isolated IoT Devices<br/>(Blocked from LAN/MGMT)"]
```

---

## VLAN & IP Addressing Plan

| VLAN ID | Name | Subnet | Gateway | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **10** | `MGMT` | `10.0.10.0/24` | `10.0.10.1` | Switch, firewall, and hypervisor management |
| **20** | `LAN` | `10.0.20.0/24` | `10.0.20.1` | Trusted personal devices |
| **30** | `LAB` | `10.0.30.0/24` | `10.0.30.1` | Test VMs, servers, and security tools |
| **40** | `IOT` | `10.0.40.0/24` | `10.0.40.1` | Isolated IoT devices (blocked from LAN/MGMT) |

---

## Repository Structure

```text
├── README.md              # Lab overview, hardware, and IP plan
├── diagrams/              # Physical and logical network topology diagrams
├── configs/               # Sanitized firewall, switch, and service configs
└── writeups/              # Step-by-step build logs and troubleshooting notes
```

---

## Build Roadmap
- [x] Acquire base hardware (ThinkCentre M720q, Intel I340-T4 NIC, PCIe riser)
- [x] [Create multi-boot bare-metal hypervisor installer (Ventoy + Proxmox VE)](./writeups/01-bootable-installer.md)
- [x] [02 — Bare-Metal Proxmox VE Installation & Network Troubleshooting](writeups/02-proxmox-bare-metal-install.md)
- [ ] Install NIC and verify all 4 interfaces
- [ ] Install and configure router/firewall OS (`pfSense` / `OPNsense` / `Proxmox`)
- [ ] Configure managed switch VLANs and 802.1Q trunk link
- [ ] Implement inter-VLAN firewall rules and verify isolation
- [ ] Deploy Raspberry Pi services (DNS filtering / logging)
- [ ] Capture and analyze traffic with Wireshark

---

## Troubleshooting & Lessons Learned

