# Cisco Packet Tracer — Combined Final Exam Portfolio

*This introduction course covers separate modules and is completed after passing the combined final assessment, which awards the badge.*

## Summary
Completed the combined Cisco Packet Tracer final exam across three integrated tracks: **Course 1 (80/100)** — workspaces, `.pkt`/`.pka` files, IP basics, `ping`/PDU, GUI/CLI; **Course 2 (100/100)** — home/small-business topologies, wireless, routing, simulation; **Course 3 (100/100)** — IoT sensors, actuators, automation rules. Verified certificates and lab screenshots are included in this repository.

## Combined Network & Exam Flow

```mermaid
flowchart TD
    C1["Course 1: Basics & CLI<br/>80/100"] --> EXAM["Combined Final Exam<br/>Design, Simulation & Verification"]
    C2["Course 2: LAN & Routing<br/>100/100"] --> EXAM
    C3["Course 3: IoT & Rules<br/>100/100"] --> EXAM

    EXAM --> NET["Home Network Lab<br/>Router 192.168.1.1 · NAT & DHCP"]
    NET --> PC["PC · 192.168.1.10"]
    NET --> LAP["Laptop · 192.168.1.11"]
    NET --> IOT["Smart TV / IoT · 192.168.1.21"]
