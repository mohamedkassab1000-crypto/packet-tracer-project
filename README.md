# Company Network Project — Cisco Packet Tracer

**Course:** Network Fundamentals and Data Communication (final Project)  
**Topology File:** `project.pkt`

---

## Overview

Design, configure, test, and document a multi-department company network in Cisco Packet Tracer featuring **VLAN 10 (HR)** and **VLAN 20 (IT)**, inter-VLAN routing via **Router-on-a-Stick** on `R1`, **DHCP** services per VLAN, a trunk link between `SW1` and `SW2`, and a dedicated servers network hosting **DNS** and **Web** services (`www.company.local`).

---

## Topology & Design Notes

* **Departments & VLANs:**
  * **VLAN 10 (`HR`):** HR endpoints connected to `SW1`.
  * **VLAN 20 (`IT`):** IT endpoints connected to `SW2`.
* **Switching & Trunks:**
  * `SW1` and `SW2` are connected via a **trunk** link.
  * `SW1` and `R1` are connected via a **trunk** link.
* **Routing & Services (`R1`):**
  * `R1` sub-interfaces `g0/0.10` and `g0/0.20` act as default gateways for VLAN 10 and VLAN 20 (Router-on-a-Stick).
  * `R1` interface `g0/1` serves the **Servers** network (`192.168.100.0/24`).
  * `R1` provides **DHCP** pools for VLAN 10 and VLAN 20, including excluded addresses and `192.168.100.10` as the DNS server.
* **Server (`DNS + Web`):**
  * Static IP `192.168.100.10`, HTTP service enabled, and DNS **A record** mapping `www.company.local` to `192.168.100.10`.

---

## IP Plan

| Network | Subnet | Default Gateway | Address Allocation |
| :--- | :--- | :--- | :--- |
| **HR (VLAN 10)** | `192.168.10.0/24` | `192.168.10.1` (`g0/0.10`) | DHCP: `.11` to `.254` |
| **IT (VLAN 20)** | `192.168.20.0/24` | `192.168.20.1` (`g0/0.20`) | DHCP: `.11` to `.254` |
| **Servers** | `192.168.100.0/24` | `192.168.100.1` (`g0/1`) | DNS + Web: `.10` (static) |

* **DNS Record:** `www.company.local` $\rightarrow$ `192.168.100.10`

---

## Build Order

1. **VLANs, Access Ports & Trunks:** Create VLAN 10 (`HR`) and VLAN 20 (`IT`) on `SW1` and `SW2`, assign access ports, and configure trunks (`SW1-SW2` and `SW1-R1`).
2. **Router Sub-Interfaces & Server Interface:** Configure `802.1Q` sub-interfaces (`g0/0.10` and `g0/0.20`) and `g0/1` on `R1`.
3. **DHCP Pools & Exclusions:** Configure excluded addresses and DHCP pools for HR and IT on `R1` (with DNS `192.168.100.10`).
4. **Server Configuration:** Set static IP `192.168.100.10`, enable HTTP, and add the DNS A record for `www.company.local`.
5. **Client DHCP & Verification:** Set clients to DHCP, test connectivity step by step, and save configurations (`copy running-config startup-config`) on every device.

---

## Test Matrix

| Test Case | Expected Result | Weight |
| :--- | :--- | :---: |
| HR PC gets IP from DHCP | `192.168.10.x` with gateway `192.168.10.1` | 15 |
| IT PC gets IP from DHCP | `192.168.20.x` with gateway `192.168.20.1` | 15 |

| HR PC pings IT PC | Replies routed through `R1` | 20 |
| Browse `www.company.local` from both VLANs | Web page loads by domain name | 25 |
| Documentation (diagram, IP plan, configs) | Clear and complete | 25 |
<img width="1356" height="689" alt="1111" src="https://github.com/user-attachments/assets/59e2e3f1-7566-46a0-b862-cb7efc93e5ac" />
