# Cisco CCNA Packet Tracer Roadmap

This repository provides a **structured, hands-on roadmap** for mastering **Cisco CCNA (200-301)** concepts using **Cisco Packet Tracer**. The focus is on **building, breaking, and fixing networks**, not memorizing theory.

---

## Objectives

* Build strong fundamentals in networking and IP addressing
* Gain confidence with Cisco IOS and real troubleshooting
* Prepare effectively for the CCNA 200-301 exam
* Develop a professional lab portfolio

---

## Recommended Tools

* Cisco Packet Tracer (latest version)
* Git & GitHub
* Linux or Windows terminal
* Text editor (VS Code recommended)

---

## Roadmap Structure

The roadmap is divided into **6 progressive phases**. Do not skip phases.

---

## Phase 0: Environment Setup (Week 0)

**Goal:** Be operational and comfortable with tools.

### Tasks

* Install Cisco Packet Tracer
* Create a GitHub repository
* Learn basic Git commands (`clone`, `add`, `commit`, `push`)
* Understand Packet Tracer workspace and device types

### Deliverables

* Empty Packet Tracer project
* Initial README.md

---

## Phase 1: Networking Fundamentals (Weeks 1–2)

**Goal:** Understand how devices communicate on a basic LAN.

### Concepts

* OSI & TCP/IP models (applied, not theoretical)
* Network devices: hub, switch, router
* Cables and interfaces
* MAC addressing and ARP

### Labs

* Build a simple LAN (PC–Switch–PC)
* Assign static IP addresses
* Verify connectivity with `ping`
* Observe ARP behavior

### Deliverables

* Packet Tracer file: `basic-lan.pkt`
* Notes on what breaks connectivity

---

## Phase 2: IP Addressing & Subnetting (Weeks 3–4)

**Goal:** Become precise and confident with IP design.

### Concepts

* IPv4 structure
* CIDR notation
* Subnetting logic
* Default gateways

### Labs

* Subnet a /24 into multiple networks
* Assign subnets to different LANs
* Test connectivity and isolation

### Deliverables

* Subnetting worksheet
* Packet Tracer file: `subnetted-network.pkt`

---

## Phase 3: Switching & VLANs (Weeks 5–6)

**Goal:** Control traffic and segment networks correctly.

### Concepts

* Switch operation
* VLANs
* Access vs trunk ports
* Inter-VLAN communication

### Labs

* Create multiple VLANs
* Assign switch ports
* Configure trunk links
* Implement router-on-a-stick

### Deliverables

* Packet Tracer file: `vlans-and-trunks.pkt`
* VLAN configuration notes

---

## Phase 4: Routing & WAN Technologies (Weeks 7–8)

**Goal:** Move traffic across networks intelligently.

### Concepts

* Static routing
* Default routing
* Dynamic routing (OSPF)
* WAN basics

### Labs

* Multi-router topology
* Configure static and OSPF routing
* Verify routing tables

### Deliverables

* Packet Tracer file: `routing-labs.pkt`
* Routing comparison notes

---

## Phase 5: Network Services (Weeks 9–10)

**Goal:** Automate and control network behavior.

### Concepts

* DHCP
* DNS (conceptual)
* NAT and PAT
* Basic wireless networking

### Labs

* Configure DHCP on a router
* Implement NAT for internet access
* Secure wireless access

### Deliverables

* Packet Tracer file: `network-services.pkt`

---

## Phase 6: Security, Troubleshooting & Review (Weeks 11–12)

**Goal:** Think like a network engineer, not a student.

### Concepts

* ACLs (standard and extended)
* Port security
* Common network failures
* Structured troubleshooting

### Labs

* Configure ACLs to control access
* Simulate misconfigurations and fix them
* Full CCNA-style integrated lab

### Deliverables

* Packet Tracer file: `final-integrated-lab.pkt`
* Troubleshooting checklist

---

## Suggested Repository Structure

```
ccna-packet-tracer-roadmap/
│── README.md
│── phase-1-fundamentals/
│── phase-2-subnetting/
│── phase-3-switching-vlans/
│── phase-4-routing/
│── phase-5-services/
│── phase-6-security/
│── notes/
```

---

## Standards

* Every lab must be reproducible
* Document assumptions and mistakes
* Focus on clarity and correctness
* Prioritize understanding over speed

---

## Outcome

By completing this roadmap, you should be able to:

* Design small-to-medium networks
* Configure and troubleshoot Cisco devices
* Confidently approach the CCNA 200-301 exam
* Present a professional Packet Tracer portfolio

---

**This roadmap is meant to be followed with discipline. Results come from execution, not intention.**
