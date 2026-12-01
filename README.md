# Three-Department Company Network Design

## Project Overview

This project is a simple company network designed and simulated using **Cisco Packet Tracer**. The company has three departments. Each department has a PC, a wireless access point, and a printer.

The network uses one router and one switch. I configured separate VLANs on the switch so that the three departments can use the same physical switch while belonging to different logical networks. The router provides a default gateway for each departmental subnet.

**Project level:** Beginner  
**Tool:** Cisco Packet Tracer  
**Main topics:** IPv4 addressing, subnetting, VLANs, DHCP, default gateways, and wireless connectivity.

## Network Devices

- 1 router
- 1 switch
- 3 wireless access points (one for each department)
- PCs and printers for the departments
- Smartphones and laptops connected wirelessly

## 1. IP Addressing and Subnetting

I started with the private IPv4 network `192.168.1.0/24` and divided it into three `/26` subnets using the subnet mask `255.255.255.192`.

Each `/26` subnet contains 64 total addresses, including 62 usable host addresses.

| Addressing detail | Department 1 | Department 2 | Department 3 |
|---|---|---|---|
| Network address | `192.168.1.0` | `192.168.1.64` | `192.168.1.128` |
| Subnet mask | `255.255.255.192` | `255.255.255.192` | `255.255.255.192` |
| First usable address | `192.168.1.1` | `192.168.1.65` | `192.168.1.129` |
| Last usable address | `192.168.1.62` | `192.168.1.126` | `192.168.1.190` |
| Broadcast address | `192.168.1.63` | `192.168.1.127` | `192.168.1.191` |

The fourth `/26` subnet, `192.168.1.192/26`, is not used in this design and can be kept available for future expansion.

## 2. VLAN Configuration

I configured three VLANs on the switch to logically separate the departments:

| Department | VLAN ID |
|---|---:|
| Department 1 | 10 |
| Department 2 | 20 |
| Department 3 | 30 |

Switch ports were assigned to their respective VLANs according to the department's connected devices. This creates separate Layer 2 broadcast domains while using one physical switch.

## 3. Wireless Access Point Configuration

I configured one wireless access point for each department and assigned a separate SSID to each one.

| Department | SSID |
|---|---|
| Department 1 | `Department1-WIFI` |
| Department 2 | `Department2-WIFI` |
| Department 3 | `Department3-WIFI` |

**Security note:** Wireless passwords are not included in this public README. Avoid publishing real Wi-Fi passwords or device credentials in a public repository.

## 4. Router and Default Gateway Configuration

I configured a default gateway for each departmental network:

| VLAN | Default gateway | Subnet mask |
|---|---|---|
| VLAN 10 | `192.168.1.1` | `255.255.255.192` |
| VLAN 20 | `192.168.1.65` | `255.255.255.192` |
| VLAN 30 | `192.168.1.129` | `255.255.255.192` |

The router provides Layer 3 connectivity for the departmental subnets. The specific router subinterface and switch trunk configuration should be confirmed from the Packet Tracer file before describing the design as Router-on-a-Stick.

## 5. DHCP Configuration

I configured DHCP for the VLAN networks so that connected devices can automatically receive their network settings, including:

- IP address
- Subnet mask
- Default gateway

This reduces the need to configure each end device manually and makes address management easier.

## 6. Wireless Client Connectivity

Finally, I added smartphones and laptops to each department and connected them to their respective wireless access points. The wireless clients can obtain their IP configuration through DHCP when the access point and VLAN connections are configured appropriately.

## Benefits and Real-World Applications

- **Department separation:** VLANs logically separate the departments using a single switch.
- **Organized IP addressing:** Subnetting gives each department its own IP address range.
- **Simplified administration:** DHCP automatically provides IP configuration to client devices.
- **Wired and wireless access:** PCs and printers use the wired network, while laptops and smartphones can connect through Wi-Fi.
- **Scalability:** The unused subnet can be considered for a future department or network segment.
- **Centralized infrastructure:** One router and one switch provide the core connectivity for the three departments.

This type of design can be used as a starting point for small company and office networks. VLANs provide logical separation, but they do not by themselves block all communication between departments. ACLs or firewall policies can be added when traffic restrictions are required.

## Testing and Verification

Use these commands and checks in Cisco Packet Tracer to verify the configuration:

- `show vlan brief` — check VLANs and switch port assignments.
- `show interfaces trunk` — check trunk status if a trunk link is configured.
- `show ip interface brief` — check router interface status and IP addressing.
- `ipconfig` — check the IP settings received by PCs and wireless clients.
- `ping` — test connectivity to the default gateway and between devices where communication is intended.

Add screenshots of your actual topology and successful tests to the `Screenshots/` folder. Only describe a test as successful after confirming it in Packet Tracer.

## Skills Practiced

- Cisco Packet Tracer
- IPv4 addressing and subnetting
- `/24` to `/26` subnetting
- VLAN configuration
- DHCP configuration
- Default gateway configuration
- Router and switch configuration
- Wireless access point configuration
- Basic network design and troubleshooting

## Possible Future Improvements

- Verify and document the exact inter-VLAN routing configuration.
- Add ACLs to control traffic between departments.
- Add a dedicated management VLAN.
- Document wireless security settings.
- Add screenshots of VLAN, DHCP, and connectivity tests.
- Use the unused subnet for an additional department or network segment.

---

**Author:** Basanta Rana Magar  
**Purpose:** Networking practice and portfolio project.
