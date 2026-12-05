# TryHackMe Cybersecurity Learning Notes 🛡️

This repository documents my hands-on learning journey through **TryHackMe**. Instead of listing answers, these notes summarize the core security concepts, tools, and defensive practices I have learned from each room.

---

## Level 1: Cybersecurity Foundations (Completed)

### 1. Tutorial
- **Focus:** Lab Environment & Virtual Machines
- **Key Takeaways:** Learned how to deploy and interact with browser-based virtual machines safely inside an isolated lab environment.

### 2. Careers in Cyber
- **Focus:** Cybersecurity Roles & Career Paths
- **Key Takeaways:** Explored the daily responsibilities of core security roles, including Security Analyst (SOC), Security Engineer, Incident Responder, Penetration Tester, and Digital Forensics Examiner.

### 3. Intro to Defensive Security
- **Focus:** Blue Team Operations & Threat Monitoring
- **Key Takeaways:** Learned how defensive teams protect organizations using Security Operations Centers (SOCs), Threat Intelligence, Digital Forensics, and Malware Analysis to detect and stop attacks.

### 4. Intro to Offensive Security
- **Focus:** Ethical Hacking Mindset
- **Key Takeaways:** Practiced breaking into a simulated target application to understand how attackers find vulnerabilities—and why organizations test their own systems defensively.

### 5. Principles of Security
- **Focus:** CIA Triad & Access Control
- **Key Takeaways:** Studied the core pillars of information security (**Confidentiality, Integrity, and Availability**), privilege models (least privilege), and basic security frameworks.

---

## Level 2: Networking & OS Fundamentals (In Progress)

- [x] **What is Networking?**
  - **Focus:** Network Identification & Connectivity Basics
  - **Key Takeaways:** Learned how devices identify and communicate across networks using IP addresses (logical routing) and MAC addresses (physical hardware IDs), and practiced testing device reachability using the `ping` (ICMP) command.

- [x] **Intro to LAN**
  - **Focus:** Local Network Topologies, Switching vs. Routing, Subnetting & Core Protocols
  - **Key Takeaways:** Learned the differences between Star, Bus, and Ring topologies, how Layer 2 switches (MAC) and Layer 3 routers (IP) forward traffic, subnetting fundamentals (Network, Host, and Broadcast addresses), and how ARP and DHCP (DORA process) assign and resolve addresses on a local network.
  - **Defensive Perspective:** Identified how local networks are vulnerable to ARP Spoofing/Poisoning and DHCP Starvation attacks, and why network segmentation and DHCP snooping are important.

- [x] **DNS in Detail**
  - **Focus:** Domain Name System Hierarchy, Record Types & Resolution Process
  - **Key Takeaways:** Learned how human-readable domain names translate into IP addresses through recursive and authoritative DNS servers, and explored core DNS record types (`A`, `AAAA`, `CNAME`, `MX`, and `TXT`).
  - **Defensive Perspective:** Understood how attackers abuse DNS via DNS Spoofing/Cache Poisoning to redirect users to malicious sites, and how DNS tunneling is used for covert command-and-control (C2) communication—highlighting the need for DNSSEC and DNS traffic monitoring.

- [ ] **HTTP in Detail**
- [ ] **Linux Fundamentals Part 1**


