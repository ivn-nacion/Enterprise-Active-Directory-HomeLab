# 12 - pfSense+ Multi-WAN, 802.1Q VLAN & HA Interface Configuration (EVE-NG)

## Overview
This document covers the primary firewall (`pfSense-1`) interface architecture, 802.1Q VLAN sub-interface segmentation, and triple-ISP gateway setup inside the **EVE-NG Enterprise Lab**. The port layout mirrors a production active/passive firewall deployment with physically separated WAN, internal department LANs, dedicated `pfsync` state sync, and DMZ trunks.

---

## 1. QEMU Base Image Recovery & Standalone Rebase
After cloning the installed pfSense+ disk image (`virtioa.qcow2`) from the temporary EVE-NG lab directory to the permanent QEMU template folder (`/opt/unetlab/addons/qemu/pfsense-CE-2.7.2/`), a circular backing-file reference prevented secondary firewall nodes from booting.

* **Resolution:** Stripped the circular backing-file pointer to convert `virtioa.qcow2` into a standalone base image and reapplied EVE-NG permissions:
  ```bash
  qemu-img rebase -u -b '' /opt/unetlab/addons/qemu/pfsense-CE-2.7.2/virtioa.qcow2
  /opt/unetlab/wrappers/unl_wrapper -a fixpermissions
  ```

---

## 2. Physical & 802.1Q VLAN Interface Architecture (`pfSense-1`)
Created and assigned all 802.1Q VLAN sub-interfaces across four virtual NICs (`vtnet0`–`vtnet3`):

| Parent NIC | EVE-NG Port | Role | VLAN Tag | Assigned Name | `pfSense-1` IPv4 | CARP VIP (Target) | Segment / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`vtnet0`** | `e0` | WAN Trunk | `101` | `WAN1Blackfiber` | `10.101.1.11/24` | `10.101.1.10/24` | Primary ISP (Blackfiber) — GW: `10.101.1.1` |
| **`vtnet0`** | `e0` | WAN Trunk | `102` | `WAN2RADIUS` | `10.102.1.11/24` | `10.102.1.10/24` | Secondary ISP (Radius) — GW: `10.102.1.1` |
| **`vtnet0`** | `e0` | WAN Trunk | `103` | `WAN3PTNT` | `10.103.1.11/24` | `10.103.1.10/24` | Tertiary ISP (PTNT) — GW: `10.103.1.1` |
| **`vtnet1`** | `e1` | Temp Mgmt | *Untagged* | `LAN` | `192.168.92.251/24` | — | Temporary `Cloud0` Out-of-Band Web GUI Access |
| **`vtnet1`** | `e1` | LAN Trunk | `101` | `OPT4` (`VLAN101_LAN`) | `10.10.101.2/24` | `10.10.101.1/24` | General LAN Subnet |
| **`vtnet1`** | `e1` | LAN Trunk | `102` | `ITDEPT` | `10.10.102.2/24` | `10.10.102.1/24` | IT Department VLAN |
| **`vtnet1`** | `e1` | LAN Trunk | `103` | `Admin` | `10.10.103.2/24` | `10.10.103.1/24` | Admin Department VLAN |
| **`vtnet1`** | `e1` | LAN Trunk | `104` | `TSRCSR` | `10.10.104.2/24` | `10.10.104.1/24` | Technical Support & Customer Service (TSR/CSR) |
| **`vtnet1`** | `e1` | LAN Trunk | `105` | `Finance` | `10.10.105.2/24` | `10.10.105.1/24` | Finance Department VLAN |
| **`vtnet1`** | `e1` | LAN Trunk | `106` | `Accounting` | `10.10.106.2/24` | `10.10.106.1/24` | Accounting Department VLAN |
| **`vtnet1`** | `e1` | LAN Trunk | `107` | `HR` | `10.10.107.2/24` | `10.10.107.1/24` | Human Resources VLAN |
| **`vtnet1`** | `e1` | LAN Trunk | `108` | `Audit` | `10.10.108.2/24` | `10.10.108.1/24` | Audit Department VLAN |
| **`vtnet2`** | `e2` | HA Sync | `99` | `Sync` | `172.16.99.1/30` | — | Dedicated `pfsync` State & XMLRPC Config Sync |
| **`vtnet3`** | `e3` | DMZ Trunk | `100` | `DMZ` | `10.10.100.2/24` | `10.10.100.1/24` | Physically Isolated DMZ Network |

---

## 3. Triple-ISP WAN Setup & Layer 2 Trunk Verification
* **Static WAN Addressing & Standardized Gateways:**
  * `WAN1Blackfiber` (`vtnet0.101`): `10.101.1.11/24` → Upstream Gateway **`WAN1BlackfiberGW`** (`10.101.1.1`)
  * `WAN2RADIUS` (`vtnet0.102`): `10.102.1.11/24` → Upstream Gateway **`WAN2RadiusGW`** (`10.102.1.1`)
  * `WAN3PTNT` (`vtnet0.103`): `10.103.1.11/24` → Upstream Gateway **`WAN3PTNTGW`** (`10.103.1.1`)
* **RFC1918 WAN Routing:** Unchecked *"Block private networks and loopback addresses"* across all three WAN interfaces so upstream traffic routes cleanly to the simulated ISP routers (`10.101.1.1`, `10.102.1.1`, `10.103.1.1`).
* **802.1Q Trunk Validation:** Verified end-to-end VLAN tagging between `pfSense-1` (`vtnet0.102`) and `ISP-Switch` (`ether4` trunk → `ether2` access VLAN 102) via ICMP ping to `Radius-ISP` (`10.102.1.1`) with **`0.0% packet loss`**.

---

## 4. Next Configuration Milestones
* [ ] **Multi-WAN Failover Group:** Create `MultiWAN_Failover` (`Tier 1: WAN1BlackfiberGW`, `Tier 2: WAN2RadiusGW`, `Tier 3: WAN3PTNTGW`) under `System > Routing > Gateway Groups` and set as the default IPv4 gateway.
* [ ] **Internal, Sync & DMZ IP Assignment:** Enable and assign Static IPv4 addresses to `OPT4` (`VLAN101_LAN`), `ITDEPT`, `Admin`, `TSRCSR`, `Finance`, `Accounting`, `HR`, `Audit`, `Sync` (`172.16.99.1/30`), and `DMZ` (`10.10.100.2/24`).
* [ ] **High Availability (`pfSense-2`) & CARP VIPs:** Mirror interface assignments on `pfSense-2`, configure CARP Virtual IPs (`.1` for LAN/DMZ, `.10` for WANs), and enable `pfsync` + XMLRPC sync over `VLAN 99`.
* [ ] **Core & Access Switching:** Configure 802.1Q VLAN trunks on `Core-CBS350` and `HPE-Switch`, re-attach `pfSense-1` (`e1`) from `Cloud0` back to `Core-CBS350`, and connect `e3` (DMZ).
