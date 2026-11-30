# 13 - Sophos Firewall (SFOS v22.0.2) Deployment & Licensing (EVE-NG)

## Overview

This document covers the installation, QEMU disk provisioning, network interface configuration, and Home Edition license activation of **Sophos Firewall OS (`SFOS v22.0.2 MR-2-Build546`)** inside the EVE-NG Enterprise Lab. This deployment expands the lab environment into a multi-vendor perimeter security architecture alongside **FortiGate (`v7.4.13`)**, **pfSense+ (`CE 2.7.2`)**, and **MikroTik (`RouterOS 7.24.7`)**.

---

## 1. QEMU Directory & Disk Provisioning

The Sophos Firewall Home Edition ISO installer (`SW-22.0.2_MR-2.SFVH-546.iso`) was uploaded to a dedicated QEMU directory in EVE-NG and paired with a newly created virtual hard drive (`virtioa.qcow2`) for OS installation.

* **Target Directory:** `/opt/unetlab/addons/qemu/sophosxg-SFOS-v22.0.2/`
* **Commands Executed:**
  ```bash
  mkdir -p /opt/unetlab/addons/qemu/sophosxg-SFOS-v22.0.2/
  mv /tmp/SW-22.0.2_MR-2.SFVH-546.iso /opt/unetlab/addons/qemu/sophosxg-SFOS-v22.0.2/cdrom.iso
  /opt/qemu/bin/qemu-img create -f qcow2 /opt/unetlab/addons/qemu/sophosxg-SFOS-v22.0.2/virtioa.qcow2 80G
  /opt/unetlab/wrappers/unl_wrapper -a fixpermissions
  ```

### Post-Installation ISO Cleanup
After completing the SFOS installation to `virtioa.qcow2`, the node was stopped and `cdrom.iso` was removed to prevent the VM from booting back into the installation media:

```bash
rm -f /opt/unetlab/addons/qemu/sophosxg-SFOS-v22.0.2/cdrom.iso
```

---

## 2. EVE-NG Node & Interface Architecture

| Parameter | Configuration |
| :--- | :--- |
| **Template / Node** | Sophos XG (`sophosxg-SFOS-v22.0.2`) |
| **Compute Resources** | 2 vCPU / 4096 MB RAM |
| **Management / LAN (`Port1` / `PortA`)** | `192.168.92.144/24` (Static — Zone: `LAN`, Connected to `Cloud0`) |
| **WAN (`Port2` / `PortB`)** | `192.168.92.145/24` (Static — Zone: `WAN`, Gateway: `192.168.92.2`, Connected to `Cloud0`) |
| **DNS Servers** | Primary: `8.8.8.8` / Secondary: `1.1.1.1` |
| **Web Admin Portal** | `https://192.168.92.144:4444` |

---

## 3. Initial Setup & Licensing Troubleshooting

### Resolving Initial Wizard Connectivity & Routing
During the initial web setup wizard (`https://192.168.92.144:4444`), the firewall required an active outbound route and DNS resolution to reach the Sophos licensing servers (`://sophos.com`) before completing registration:

1. **Disabled Appliance Access Lockdown:** When testing WAN admin access via `system appliance_access enable`, internet traffic is dropped by design. Restored standard traffic forwarding via Device Console:
   ```text
   system appliance_access disable
   ```
2. **Configured Outbound Default Route via Advanced Shell:** Assigned the VMware NAT gateway (`192.168.92.2`) to establish outbound connectivity for online serial validation:
   ```bash
   route add default gw 192.168.92.2 Port1
   ping -c 3 8.8.8.8
   ```
3. **Persisted WAN Interface & Gateway Settings:** After completing the initial wizard and logging into the Control Center dashboard, `Port2 (WAN)` was permanently configured under **Network > Interfaces** with static IP `192.168.92.145/24` and default gateway `192.168.92.2` (`DHCP_Port2_GW`) so routing persists across reboots.

---

## 4. Home Edition License Activation

The firewall was registered and activated using a Sophos Firewall Home Edition serial number, unlocking the following enterprise security modules for lab simulation:

* **Base Firewall** (Stateful Inspection, VPN, Routing)
* **Network Protection** (IPS, Sophos X-Ops Threat Feeds, SD-RED)
* **Web Protection** (Application Control, Web Filtering, Web Malware Protection)
* **Zero-Day Protection** (Sandboxing & Machine Learning Analysis)
* **Email Protection & Web Server Protection (WAF)**

---

## 5. Current EVE-NG Multi-Vendor Inventory

Verified installed QEMU base images under `/opt/unetlab/addons/qemu/`:

* `fortinet-FGT-v7.4.13` — FortiGate Next-Generation Firewall
* `sophosxg-SFOS-v22.0.2` — Sophos Firewall OS (Licensed Home Edition)
* `pfsense-CE-2.7.2` — pfSense Community Edition Firewall
* `mikrotik-7.24.7` — MikroTik RouterOS (CHR)
