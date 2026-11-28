# 11 - EVE-NG Enterprise Multi-WAN, High-Availability pfSense & Multi-Tier VLAN Lab

## Overview
Designed and deployed a full-scale enterprise network simulation in **EVE-NG** replicating a production infrastructure with triple-ISP redundancy, 802.1Q VLAN-segmented WAN and LAN trunks, active/passive **pfSense High Availability (CARP)**, multi-tier managed/unmanaged switching (`Core-CBS350`, `HPE-Switch`, `TPLink-Unmanaged`), and a **Sangfor HCI** host running an **Active Directory** Domain Controller VM.

---

## 1. EVE-NG Custom QEMU Image Preparation

### pfSense Firewall Base Template
* Created a dedicated QEMU directory (`/opt/unetlab/addons/qemu/pfsense-CE-2.7.2`) and provisioned a 20GB `virtioa.qcow2` virtual disk.
* Installed pfSense via VNC console using ZFS (`vtbd0`), halted the VM, removed `cdrom.iso`, and committed the installed disk back to the base template so multiple firewall nodes (`pfSense-1`, `pfSense-2`) could boot directly into the live firewall OS without reinstallation:
  ```bash
  cp /opt/unetlab/tmp/0/*/1/virtioa.qcow2 /opt/unetlab/addons/qemu/pfsense-CE-2.7.2/virtioa.qcow2
  /opt/unetlab/wrappers/unl_wrapper -a fixpermissions
  ```

### Managed Layer 2 Switch Engine (MikroTik CHR)
* Uploaded and converted MikroTik Cloud Hosted Router (`chr-7.24.7.img`) into `/opt/unetlab/addons/qemu/mikrotik-7.24.7/hda.qcow2` to simulate 802.1Q VLAN-capable managed switches (`ISP-Switch`, `Core-CBS350`, `HPE-Switch`).

---

## 2. Topology Architecture & Port Mapping

| Layer / Device | Interface | VLAN / Link Role | Subnet / IP Plan |
| :--- | :--- | :--- | :--- |
| **Blackfiber-ISP** | `eth0` | WAN Gateway (Access VLAN 101) | `10.101.1.1/24` |
| **Radius-ISP** | `eth0` | WAN Gateway (Access VLAN 102) | `10.102.1.1/24` |
| **PTNT-ISP** | `eth0` | WAN Gateway (Access VLAN 103) | `10.103.1.1/24` |
| **ISP-Switch** | `ether1`–`ether3` | Access Ports (`VLAN 101`, `102`, `103`) | ISP Uplinks |
| **ISP-Switch** | `ether4`, `ether5` | 802.1Q Trunk (`101`, `102`, `103`) | Downlinks to `pfSense-1` & `pfSense-2` (`e0`) |
| **pfSense-1 / pfSense-2** | `vtnet0` (`e0`) | WAN Trunk (`VLAN 101`, `102`, `103`) | CARP VIPs `.10` / FW1 `.11` / FW2 `.12` |
| **pfSense-1 / pfSense-2** | `vtnet1` (`e1`) | LAN & DMZ Trunk (`VLAN 10`, `20`) | LAN VIP `192.168.10.1` / DMZ VIP `192.168.20.1` |
| **pfSense-1 / pfSense-2** | `vtnet2` (`e2`) | Dedicated HA / `pfsync` Link | `172.16.254.1/30` ↔ `172.16.254.2/30` |
| **Core-CBS350** | `ether3` | Access Port (`VLAN 20` - DMZ) | Connects to `DMZ-Server` (`192.168.20.10/24`) |
| **Core-CBS350** | `ether4` | Trunk / Uplink (`VLAN 10` - LAN) | Downlink to `HPE-Switch` (`ether1`) |
| **HPE-Switch** | `ether2` | Access Port (`VLAN 10` - LAN) | Downlink to `TPLink-Unmanaged` |
| **Sangfor-HCI** | `e0`, `e1` | Dual-NIC Bond (Active-Backup) | Host Mgmt `192.168.10.50/24` |
| **Active-Directory** | `eth0` | VM NIC (via `Sangfor-vSwitch`) | `192.168.10.10/24` (AD DS / DNS) |

---

## 3. Layer 1 Configuration: Triple-ISP & WAN Switch Segmentation

### ISP Simulator Gateways (VPCS)
Configured RFC1918 test subnets on each simulated ISP node to avoid routing conflicts and protect production public IP blocks during lab validation:
```bash
# Blackfiber-ISP
ip 10.101.1.1/24

# Radius-ISP
ip 10.102.1.1/24

# PTNT-ISP
ip 10.103.1.1/24
```

### `ISP-Switch` 802.1Q VLAN Configuration
Configured `ISP-Switch` with `vlan-filtering=yes` to isolate all three ISP circuits into separate access VLANs and deliver them over 802.1Q trunks to both pfSense firewalls:
```routeros
/system identity set name=ISP-Switch
/interface bridge add name=bridge1 vlan-filtering=no

/interface bridge port
add bridge=bridge1 interface=ether1 pvid=101
add bridge=bridge1 interface=ether2 pvid=102
add bridge=bridge1 interface=ether3 pvid=103
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5

/interface bridge vlan
add bridge=bridge1 tagged=ether4,ether5 untagged=ether1 vlan-ids=101
add bridge=bridge1 tagged=ether4,ether5 untagged=ether2 vlan-ids=102
add bridge=bridge1 tagged=ether4,ether5 untagged=ether3 vlan-ids=103

/interface bridge set bridge1 vlan-filtering=yes
```

---

## 4. Architectural Notes & Lab Status
* **Unmanaged Switch Link Aggregation:** Since `TPLink-Unmanaged` does not support LACP (`802.3ad`), the dual links (`e0`, `e1`) connecting `Sangfor-HCI` are designed for **Active-Backup** or **Adaptive Load Balancing (ALB)** mode.
* **Current Progress:**
  * [x] Custom EVE-NG QEMU image templates (`pfSense` & `MikroTik CHR`)
  * [x] Full multi-tier enterprise visual topology & cabling
  * [x] Layer 1 WAN gateway addressing & `ISP-Switch` 802.1Q VLAN trunking (`101`, `102`, `103`)
  * [ ] Layer 2 `pfSense-1` & `pfSense-2` CARP High Availability, `pfsync`, and Multi-WAN Gateway Groups
  * [ ] Layer 3 `Core-CBS350` & `HPE-Switch` VLAN distribution (`LAN` & `DMZ`) and end-to-end AD/DMZ verification
