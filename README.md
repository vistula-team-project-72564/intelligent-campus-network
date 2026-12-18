# Intelligent and Fault-Tolerant Campus Communication System

**Architecture of Communication Systems — Vistula University**  
**Author:** Kardelen Su Kurt (72564)

## Project overview

This Cisco Packet Tracer project simulates communication between two university campuses. Campus A hosts a central DNS and HTTP server, and both campuses have separate student and administration networks.

The main objective is to demonstrate how OSPF automatically selects an alternative route when the primary connection fails and returns to the preferred route when the connection is restored.

## Network architecture

- 3 Cisco 2911 routers (R1, R2, R3)
- 2 Cisco 2960 switches (SW-A, SW-B)
- 4 client computers
- 1 central DNS/HTTP server
- VLAN segmentation and IEEE 802.1Q trunking
- Router-on-a-stick inter-VLAN routing
- DHCP and OSPF (area 0)

R1 connects Campus A and R2 connects Campus B. R3 provides a redundant path.

```mermaid
flowchart TB
    R3["R3 — backup router"]
    R1["R1 — Campus A"] ---|"Cost 10"| R2["R2 — Campus B"]
    R1 ---|"Cost 50"| R3
    R2 ---|"Cost 50"| R3
    R1 --- SWA["SW-A"]
    R2 --- SWB["SW-B"]
    SWA --- SA["Student A — VLAN 10"]
    SWA --- AA["Admin A — VLAN 20"]
    SWA --- S["DNS/HTTP server — VLAN 30"]
    SWB --- SB["Student B — VLAN 10"]
    SWB --- AB["Admin B — VLAN 20"]
```

## IP addressing

| Location | VLAN | Subnet | Default gateway |
| --- | --- | --- | --- |
| Campus A students | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Campus A administration | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Campus A servers | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Campus B students | 10 | 192.168.110.0/24 | 192.168.110.1 |
| Campus B administration | 20 | 192.168.120.0/24 | 192.168.120.1 |

| Router connection | Network | OSPF link cost |
| --- | --- | ---: |
| R1–R2 | 10.0.12.0/30 | 10 |
| R1–R3 | 10.0.13.0/30 | 50 |
| R2–R3 | 10.0.23.0/30 | 50 |

The server uses the static IP address `192.168.30.10`. The DNS A record for `www.campus.test` points to this address. DHCP gives each PC its IP address, subnet mask, gateway and DNS server.

## How to open the project

1. Install Cisco Packet Tracer (the lab was tested with version 9.0.1).
2. Download the saved `.pkt` project file from this repository once uploaded.
3. Open the file in Cisco Packet Tracer and select **Realtime** mode.
4. Wait for the network links and OSPF neighbors to become active.

## Practical demonstration

### 1. Baseline connectivity

On Student B, open **Desktop > Command Prompt** and run:

```text
ping 192.168.30.10
tracert 192.168.30.10
```

Open **Desktop > Web Browser** and visit `http://www.campus.test`.

### 2. Simulate a primary link failure

Inside this Packet Tracer lab only, open R1's CLI:

```text
enable
configure terminal
interface gigabitEthernet0/1
shutdown
end
```

Wait for OSPF to converge. Run the same ping and traceroute commands on Student B. Traffic should now pass through R3.

### 3. Restore the primary connection

On R1:

```text
configure terminal
interface gigabitEthernet0/1
no shutdown
end
write memory
```

Wait for OSPF to converge again. On R2, run `show ip ospf neighbor` to verify that both neighbors are in the FULL state. Repeat the Student B connectivity tests.

## Observed test results

| Scenario | Route between campus routers | Ping replies | Packet loss in sample | Traceroute hops |
| --- | --- | ---: | ---: | ---: |
| Normal operation | R2 → R1 | 4/4 | 0% | 3 |
| After link failure and convergence | R2 → R3 → R1 | 4/4 | 0% | 4 |
| After link restoration and convergence | R2 → R1 | 4/4 | 0% | 3 |

Four clients received DHCP configuration. The campus web page was accessible from Campus B before and after failover.

The results show automatic rerouting and recovery in the simulated network. The ping tests are four-packet samples after convergence, so they do not establish uninterrupted service or measure outage duration.

## Limitations and future improvements

The design covers a single inter-router link failure. The campus routers, switches and central server do not have full device-level redundancy. A future version could include a backup server, access control lists, and network monitoring.

## Course deliverables

The Cisco Packet Tracer project file and presentation can be downloaded from this repository after upload. The presentation includes the actual configuration and test screenshots.

