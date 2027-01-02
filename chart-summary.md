# Cisco Packet Tracer — Use, Benefits & Home Network Summary

## Use & Benefits
**Cisco Packet Tracer** is a visual network simulation tool that lets you design, configure, and test topologies without physical hardware.

- **Safe Practice:** Incorrect IP assignments or routing rules cannot disrupt a real production network.
- **Zero Hardware Cost:** Practice with virtual routers, switches, wireless access points, and IoT devices.
- **Simulation Mode:** Inspect hop-by-hop `ping`, ARP, and PDU packet flow before deploying.
- **Portfolio Ready:** Share `.pkt` / `.pka` lab files and architecture diagrams on GitHub.

## Home Network Details
- **WAN / ISP Modem:** Internet entry point and public IP assignment.
- **Home Wireless Router (`192.168.1.1/24`):** Handles NAT, DHCP leases, Wi-Fi, and LAN switching.
- **Desktop PC (`192.168.1.10`):** Wired Ethernet workstation for study and testing.
- **Laptop (`192.168.1.11`):** Wireless client for browsing and diagnostics.
- **Smart TV / IoT (`192.168.1.21`):** Connected smart-home endpoint.

## Chart Summary & Diagram

```mermaid
flowchart TD
    ISP["ISP / Fiber Modem<br/>WAN Public IP"] --> WR["Home Wireless Router<br/>192.168.1.1 · NAT & DHCP"]
    WR -->|"Ethernet LAN"| PC["Desktop PC<br/>192.168.1.10"]
    WR -->|"Wi-Fi"| LAP["Laptop<br/>192.168.1.11"]
    WR -->|"Wi-Fi / IoT"| IOT["Smart TV / IoT<br/>192.168.1.21"]
    PC -.->|"ping / PDU Check"| WR
