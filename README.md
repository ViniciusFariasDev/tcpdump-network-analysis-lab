# Tcpdump Network Analysis Lab

This repository documents my hands-on learning and practical exercises using **tcpdump** for network traffic capture, filtering, and analysis.  
The project is based on the TryHackMe room: **"Tcpdump: The Basics"**.

It demonstrates foundational skills required for cybersecurity, networking, and cloud troubleshooting.

---

## 🎯 Project Objectives

- Capture live network traffic using tcpdump
- Apply advanced packet filtering techniques
- Analyze TCP flags and protocol behavior
- Read and inspect `.pcap` files
- Visualize packets in ASCII and hexadecimal formats
- Build practical networking and security knowledge

---

## 🛠️ Tools & Environment

- **tcpdump**
- **Linux Terminal**
- **TryHackMe Virtual Machine**
- **PCAP files**
- **Wireshark (optional for visualization)**

---

## 📚 Topics Covered

### 🔍 Packet Capture
- Interface selection
- Writing captures to `.pcap` files
- Reading offline captures

### 🎯 Filtering Techniques
- Host filtering (source and destination)
- Port filtering
- Protocol filtering (TCP, UDP, ICMP, ARP)
- Logical operators: `and`, `or`, `not`

### 🚦 TCP Flags Analysis
- SYN
- ACK
- FIN
- RST
- PUSH

Example:
```bash
tcpdump "tcp[tcpflags] == tcp-rst"
