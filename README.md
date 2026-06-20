<h1 align="center">📡 Enterprise VoIP & IP Telephony Network</h1>
<p align="center"><b>Design & Implementation using Cisco Packet Tracer</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/VoIP-IP%20Telephony-00D4FF?style=flat-square" />
  <img src="https://img.shields.io/badge/Routing-OSPF-2F3C7E?style=flat-square" />
  <img src="https://img.shields.io/badge/Network-VLAN%20%7C%20DHCP-00FFCC?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=flat-square" />
</p>

---

## 📖 Overview

This project demonstrates the design and simulation of an **enterprise-level VoIP (Voice over IP) network** using **Cisco Packet Tracer**. It mirrors a real-world corporate telephony deployment — covering VLAN segmentation, DHCP services, OSPF dynamic routing, and full IP phone registration and calling across departments.

Built as a sessional project for **NEM 482 – Computer Networking**, Department of IoT & Robotics Engineering, University of Frontier Technology, Bangladesh.


## 📸 Screenshots
 
| Network Topology | IP Phone Hardware Setup |
|---|---|
| ![Topology](Screenshots/Topology.png) | ![VoIP Configuration](Screenshots/VoIP_Configuration.png) |
| *Full VLAN/department topology in Packet Tracer* | *IP Phone module configuration (power adapter)* |
 
| Router Configuration | Call Testing |
|---|---|
| ![Router Config](Screenshots/Router_Config.png) | ![Testing](Screenshots/Testing.png) |
| *Hostname, WAN links & voice DHCP pool* | *IP Phone actively ringing an extension* |


## 🎯 Objectives

- Establish voice communication through IP Phones across enterprise departments
- Separate voice and data traffic using VLANs for performance, security, and isolation
- Implement DHCP and OSPF for automatic IP addressing and dynamic routing
- Simulate and verify a real-world enterprise telephony environment end-to-end

## 🧩 Network Design

| VLAN | Department |
|------|------------|
| 10 | Finance |
| 20 | ICT |
| 30 | HR |
| 40 | Sales |
| 100 | Voice (dedicated to IP Phone traffic) |

**Topology:** 1 Cisco Router (Router-on-a-Stick) · Multi-layer switches · IP Phones · PCs per department, with inter-VLAN routing handled via router subinterfaces.


## ⚙️ Key Components & Protocols

| Component | Role |
|---|---|
| **IP Phone** | Makes/receives voice calls over the network |
| **Cisco CME** | Call control and phone registration |
| **DHCP** | Automatic IP address assignment per VLAN |
| **VLAN** | Voice/data traffic separation |
| **OSPF** | Dynamic routing between network segments |
| **SIP / SCCP** | Session and phone-control signaling |
| **RTP** | Real-time audio transport |

## 🛠️ Configuration Workflow

1. **Router** — hostname/security, VLAN subinterfaces, Router-on-a-Stick, DHCP pools, OSPF, CME telephony service, dial-peers
2. **Switches** — per-department VLANs, trunk ports to router, access ports, voice VLAN on phone ports
3. **IP Phones** — DHCP-assigned IPs, CME registration, extension assignment

## 🐞 Problems Solved

| Problem | Root Cause | Fix |
|---|---|---|
| Phones failed to register | Incorrect Voice VLAN config | Fixed VLAN tagging + DHCP voice options |
| Inter-VLAN traffic failed | Wrong router subinterface config | Corrected Router-on-a-Stick encapsulation/IPs |
| Calls not routing | Incorrect dial-peer config | Fixed destination patterns & session targets |

## ✅ Results

- All IP phones successfully registered with CME
- Calls established between every department
- DHCP and OSPF functioned correctly throughout
- Stable voice transmission across all VLANs

## 🚀 Future Improvements

- QoS for voice traffic prioritization
- Secure VoIP via TLS/SRTP
- Wireless VoIP for mobile users
- Cloud-based telephony integration
- Redundancy/failover + Cisco CUCM deployment

## 📂 Repository Structure

```
Enterprise-VoIP-IPTelephony-CiscoPacketTracer/
│
├── README.md
├── LICENSE
│
├── PacketTracer_File/
│   └── Networking project (Vo-Ip).pkt
│
├── Screenshots/
│   ├── Topology.png
│   ├── VoIP_Configuration.png
│   ├── Router_Config.png
│   └── Testing.png
│
└── Documentation/
    └── Project_Report.pdf
    └── Project_Presentation.pdf
    
```

## ▶️ How to Open This Project

1. Install **Cisco Packet Tracer** (free, requires a Cisco Skills for All account): https://www.netacad.com/cisco-packet-tracer
2. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/VoIP-Network-Design-Cisco-Packet-Tracer.git
   ```
3. Open `PacketTracer_File/Networking project (Vo-Ip).pkt` in Packet Tracer to explore the live topology and configurations.

## 👥 Authors

- **Md. Rafiul Islam** (2301012)
- **Habib Shahriar Ridoy** (2301020)

Department of IoT & Robotics Engineering, University of Frontier Technology, Bangladesh.

## 📚 References

1. A. S. Tanenbaum and D. J. Wetherall, *Computer Networks*, 5th ed., Pearson, 2011.
2. Cisco Systems, "Cisco Unified Communications Documentation," Cisco, 2025.
3. W. Stallings, *Data and Computer Communications*, 10th ed., Pearson, 2014.
4. Cisco Networking Academy, *Introduction to Packet Tracer*, Cisco Press.
5. RFC 3261, "SIP: Session Initiation Protocol," IETF.

## 📄 License

This project is licensed under the [MIT License](LICENSE) — free to use, modify, and share for learning purposes.

---

<p align="center"><i>⭐ If this project helped you understand enterprise VoIP design, consider starring the repo!</i></p>
