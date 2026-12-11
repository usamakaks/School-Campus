# School-Campus
# Greenfield School Campus Network (Cisco Packet Tracer)

A redundant, segmented campus network for a two-building secondary school, designed from requirements and built, secured and failure-tested in Cisco Packet Tracer.

**Design goal:** any single core switch or uplink can fail and users keep working.

![Topology](images/topology.png)

---

## Highlights

- **Collapsed-core design:** 2 × Catalyst 3650 multilayer cores, 4 × Catalyst 2960 access switches, every access switch dual-homed to both cores
- **9 user and infrastructure VLANs**, plus transit, native and parking VLANs
- **Rapid PVST+** with per-VLAN root placement, so both uplinks carry traffic
- **LACP EtherChannel** between the cores
- **HSRPv2** virtual gateways, aligned with the STP roots
- **OSPF** (area 0) with a transit VLAN for edge-link failover
- **Central DHCP and DNS** with relay (`ip helper-address`) on both cores
- **PAT** to a single public IP, for user VLANs only
- **Controller-based Wi-Fi:** WLC-2504, 3 lightweight APs, 2 SSIDs mapped to separate VLANs
- **Security:** extended ACLs per user group, SSH-only management from one admin host, port security, DHCP snooping, Dynamic ARP Inspection, native VLAN hardening, unused ports parked and shut down

---

## Requirements

| Group | May reach |
| --- | --- |
| Students (labs + Wi-Fi) | Internet and DNS only |
| Teachers (PCs + Wi-Fi) | Internet, servers, printers, student labs |
| Admin office | Everything |
| CCTV cameras | Admin office only, no internet |
| Servers, printers | Internal only |
| IT management | SSH to network devices from the IT admin PC only |

Constraints: 10.10.0.0/16 address space, 30% growth, one public IP (198.51.100.2/30).

---

## Devices

| Device | Model | Role |
| --- | --- | --- |
| CORE1, CORE2 | Catalyst 3650-24PS | Gateways (SVIs + HSRP), STP roots, inter-VLAN routing, OSPF, ACLs |
| A-SW1, A-SW2 | Catalyst 2960 | Building A: admin, teachers, servers, printer, WLC, IT admin |
| B-SW1, B-SW2 | Catalyst 2960 | Building B: student labs, access points, CCTV |
| EDGE-R | ISR 2911 | Routed links to both cores, OSPF, PAT |
| ISP | ISR 2911 | Simulated provider (Loopback0 8.8.8.8) |
| WLC | WLC-2504 | Controls 3 lightweight APs |

---

## VLANs and addressing

VLAN ID = third octet. In every VLAN: `.1` = HSRP virtual gateway, `.2` = CORE1, `.3` = CORE2, `.11+` = DHCP or static hosts.

| VLAN | Name | Subnet | Addressing |
| --- | --- | --- | --- |
| 10 | STUDENT-LAB | 10.10.10.0/24 | DHCP |
| 12 | STUDENT-WIFI | 10.10.12.0/23 | DHCP (325 devices, so a /23) |
| 20 | TEACHERS | 10.10.20.0/24 | DHCP |
| 21 | STAFF-WIFI | 10.10.21.0/24 | DHCP |
| 30 | ADMIN | 10.10.30.0/24 | DHCP |
| 40 | CCTV | 10.10.40.0/24 | Static |
| 50 | SERVERS | 10.10.50.0/24 | Static |
| 60 | PRINTERS | 10.10.60.0/24 | Static |
| 99 | NET-MGMT | 10.10.99.0/24 | Static; APs via DHCP |
| 900 | CORE-TRANSIT | 10.10.254.0/29 | OSPF link between cores |
| 998 | UNUSED | – | Parking VLAN for shut-down ports |
| 999 | NATIVE | – | Native VLAN on switch trunks (no devices) |

| Point-to-point link | Subnet |
| --- | --- |
| EDGE-R ↔ CORE1 | 10.10.255.0/30 |
| EDGE-R ↔ CORE2 | 10.10.255.4/30 |
| EDGE-R ↔ ISP | 198.51.100.0/30 |

---

## Redundancy design

| | STP root + HSRP active | Backup |
| --- | --- | --- |
| CORE1 | VLANs 10, 20, 30, 50, 99 | 12, 21, 40, 60 |
| CORE2 | VLANs 12, 21, 40, 60 | 10, 20, 30, 50, 99 |

- Each access switch forwards some VLANs on its CORE1 uplink and the rest on its CORE2 uplink; each uplink is the backup for the other.
- The STP root and the HSRP active gateway are the same core for every VLAN, so the path to the root is the path to the gateway.
- If a core loses its link to EDGE-R, OSPF reroutes its traffic over VLAN 900 through the other core.

---

## Security

```
STUDENT-IN  (VLANs 10, 12)  DNS + DHCP to the server, replies to teachers/admin, deny internal, permit internet
TEACHER-IN  (VLANs 20, 21)  deny admin, CCTV and management (replies to admin allowed), permit the rest
CCTV-IN     (VLAN 40)       HSRP hellos, admin office only, deny everything else
```

- ACLs are applied inbound on the user SVIs of **both** cores, so filtering survives a failover.
- Management: SSHv2 (RSA 2048), local user, VTY access restricted to 10.10.99.50, Telnet disabled.
- Access ports: port security (`restrict` on user ports, `shutdown` on infrastructure ports), DHCP snooping with trusted uplinks, DAI on all-DHCP VLANs.

---

## Verification and failover tests

All passed on the final build:

| Test | Result |
| --- | --- |
| EtherChannel Po1 up on both cores | Pass |
| HSRP: one Active and one Standby per VLAN | Pass |
| OSPF: CORE1 FULL with EDGE-R and CORE2 | Pass |
| DHCP across all user VLANs, Wi-Fi clients in VLANs 12/21 | Pass |
| Internet for users; none for cameras and servers | Pass |
| ACL policy (student/teacher/admin/camera tests) | Pass |
| SSH from IT admin only; Telnet refused | Pass |
| Shut an access uplink: backup forwards in ~1–2 s | Pass |
| Power off CORE1: CORE2 takes over all gateways | Pass |
| CORE1 returns: preempt restores its VLANs | Pass |
| Shut CORE1's edge link: traffic reroutes via VLAN 900 | Pass |
| Shut one EtherChannel member: Po1 stays up | Pass |

---

## Problems solved along the way

- **EtherChannel members suspended:** trunk settings typed on the members before bundling. Fixed by bundling bare ports first, then configuring everything on Po1.
- **HSRP dual-active / `%IP-4-DUPADDR`:** one core's group ran HSRPv1 (virtual MAC 0000.0C07.ACxx), the other v2 (0000.0C9F.Fxxx). Fixed by re-creating the group with `standby version 2` first.
- **Core link forwarding only two VLANs:** no STP priorities, so an access switch became root. Fixed with explicit 4096/8192 priorities.
- **No OSPF neighbour between the cores:** VLAN 900 still passive. Fixed with `no passive-interface vlan 900`.
- **ACL exceptions never matching:** re-entering a named ACL appended lines below `permit ip any any`. Fixed by rebuilding the ACL in order.
- **Wi-Fi clients in the management VLAN:** WLANs mapped to the management interface and VLANs 12/21 missing on the WLC's switch. Fixed by creating the VLANs and mapping each WLAN to its own interface.

---

## Packet Tracer notes

- In Packet Tracer the WLC sends its management traffic untagged, so its switch port uses **native VLAN 99**; on real equipment a tagged management VLAN with a separate native VLAN is common.
- Inter-building links are copper in the lab; a real deployment would use multimode fibre.
- Staff Wi-Fi uses WPA2-PSK in the lab; a real school would use WPA2-Enterprise with RADIUS.
- All passwords in the published configs are replaced with `<removed>`.

---

## Repository contents

```
Project2-School-Campus.pkt     Packet Tracer file (final build)
configs/                       Running configs of every device (passwords removed)
docs/Project2-Report.pdf       Design and test report
docs/Self-Study-Guide.pdf      Step-by-step build guide with explanations
images/topology.png            Topology diagram
```

**To open:** Cisco Packet Tracer 8.x → File → Open → `Project2-School-Campus.pkt`.

---

## Skills demonstrated

Campus network design · VLANs and trunking · Rapid PVST+ · EtherChannel (LACP) · HSRP · OSPF · NAT/PAT · DHCP relay and DNS · Wireless LAN controllers · ACLs · SSH hardening · Port security · DHCP snooping · DAI · Structured troubleshooting
