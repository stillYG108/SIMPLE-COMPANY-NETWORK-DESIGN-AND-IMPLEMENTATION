# XYZ Company - Bonalbo Branch Network Design

## Project Overview

XYZ Company is a fast-growing company in Eastern Australia with more than 2 million customers globally. The company deals with selling and buying of food items, primarily operated from headquarters. The company is now expanding by opening a new branch near the local village of Bonalbo.

This project involves designing and implementing a network for the Bonalbo branch that operates independently from the headquarters network.

## Network Requirements

### Hardware
- 1 Cisco Router
- 1 Cisco Switch (All CISCO products)

### Network Structure
The network will support **3 departments**, each in a separate VLAN:

1. **Admin/IT Department**
   - VLAN ID: 1
   - Network: 192.168.1.0/26
   - Gateway: 192.168.1.1

2. **Finance/HR Department**
   - VLAN ID: 2
   - Network: 192.168.1.64/26
   - Gateway: 192.168.1.65

3. **Customer Service/Reception Department**
   - VLAN ID: 3
   - Network: 192.168.1.128/26
   - Gateway: 192.168.1.129

### Key Features

✅ **Separate VLANs** - Each department operates in its own VLAN for security and traffic management

✅ **Wireless Networks** - Each department has wireless network access for mobile devices

✅ **DHCP Configuration** - All devices automatically obtain IPv4 addresses

✅ **Inter-Department Communication** - All departments can communicate with each other via inter-VLAN routing

✅ **Independent Network** - Operates separately from the HQ network

## IP Addressing Scheme

**Base Network:** 192.168.1.0/24 (ISP provided)

| Department | VLAN | Subnet | Gateway | DHCP Range |
|-----------|------|--------|---------|-----------|
| Admin/IT | 1 | 192.168.1.0/26 | 192.168.1.1 | 192.168.1.10 - 192.168.1.50 |
| Finance/HR | 2 | 192.168.1.64/26 | 192.168.1.65 | 192.168.1.70 - 192.168.1.110 |
| Customer Service | 3 | 192.168.1.128/26 | 192.168.1.129 | 192.168.1.135 - 192.168.1.175 |

## Network Architecture

```
              ┌─────────────────┐
              │  Cisco Router   │
              │   (192.168.1.1) │
              └────────┬────────┘
                       │
              ┌────────▼────────┐
              │  Cisco Switch   │
              │  (VLAN Capable) │
              └────────┬────────┘
                       │
    ┌──────────────────┼──────────────────┐
    │                  │                  │
  VLAN 1           VLAN 2             VLAN 3
 Admin/IT       Finance/HR      Customer Service
    │                  │                  │
 [WiFi AP]         [WiFi AP]         [WiFi AP]
    │                  │                  │
 [Devices]         [Devices]          [Devices]
```

## Configuration Summary

- **Router:** Configured with inter-VLAN routing enabled
- **Switch:** Configured with 3 VLANs for department segregation
- **DHCP:** Server configured on router with pools for each VLAN
- **Wireless:** Access points configured for each department with separate SSIDs
- **Routing:** Static routes between VLANs for inter-department communication

## Status

🔄 **In Progress** - Network design and documentation phase

---

**Location:** Bonalbo Village, Eastern Australia
**Base Network:** 192.168.1.0/24
**Last Updated:** June 2026


