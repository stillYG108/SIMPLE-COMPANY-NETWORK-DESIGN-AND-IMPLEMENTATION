# Project Overview - XYZ Company Bonalbo Branch Network Design

## Executive Summary

This document provides a comprehensive overview of the network design project for XYZ Company's new branch office in Bonalbo, Eastern Australia. The project aims to establish an independent, secure, and scalable network infrastructure that supports 3 departments and enables seamless inter-department communication.

---

## Company Background

### Organization Profile
- **Company Name:** XYZ Company
- **Industry:** Food Retail & Distribution
- **Geographic Presence:** Eastern Australia (Headquarters) + Global Operations
- **Customer Base:** 2+ Million customers worldwide
- **Core Business:** Buying and selling of food items
- **Headquarters:** Eastern Australia

### Company Objectives
- Expand market reach through strategic branch opening
- Establish operational presence near Bonalbo village
- Support growing customer demand
- Maintain operational efficiency through effective IT infrastructure

---

## Project Scope

### Objective
Design and implement a standalone network infrastructure for the XYZ Company Bonalbo branch that operates independently from the headquarters network while maintaining operational efficiency and security.

### Scope Boundaries
- **In Scope:**
  - Network design for 3 departments
  - VLAN configuration and management
  - Wireless network setup
  - DHCP configuration
  - Routing and inter-VLAN communication
  - Security implementation

- **Out of Scope:**
  - WAN connectivity to HQ (separate project)
  - Physical cabling and infrastructure
  - Server virtualization or data center setup
  - Mobile app or user-facing applications

---

## Branch Requirements

### Business Requirements
1. **Support for 3 Departments**
   - Admin/IT
   - Finance/HR
   - Customer Service/Reception

2. **Department Independence**
   - Each department operates in a separate VLAN
   - Network segmentation for security and traffic management

3. **Connectivity**
   - All departments must communicate with each other
   - Wireless access for mobile devices and flexibility

4. **User Experience**
   - Automatic IP address assignment (DHCP)
   - Minimal configuration needed from end users
   - Seamless roaming across wireless networks

### Technical Requirements

#### Hardware Specifications
| Component | Requirement | Specification |
|-----------|-------------|---------------|
| Router | 1x | Cisco Router (Enterprise Grade) |
| Switch | 1x | Cisco Switch (Managed, VLAN-capable) |
| Wireless APs | 3x (min) | Cisco Access Points or compatible |
| Devices | Multiple | Computers, phones, printers, IoT devices |

#### Network Architecture Requirements
- **VLAN Implementation:** 3 separate VLANs for departments
- **Routing:** Inter-VLAN routing enabled
- **IP Addressing:** 192.168.1.0/24 base network
- **DHCP:** Automatic IP assignment per department
- **Wireless:** Individual SSIDs per department (optional consolidated access)

#### Security Requirements
- VLAN segregation to prevent unauthorized access
- Access control between departments
- Secure wireless authentication
- Firewall rules and traffic filtering

---

## Network Design Overview

### Department Structure and VLAN Allocation

#### VLAN 1: Admin/IT Department
- **Purpose:** IT infrastructure, network administration, system management
- **Expected Users:** 5-10 IT staff
- **Network Range:** 192.168.1.0 - 192.168.1.63
- **Subnet:** 192.168.1.0/26
- **Gateway:** 192.168.1.1
- **DHCP Pool:** 192.168.1.10 - 192.168.1.50

#### VLAN 2: Finance/HR Department
- **Purpose:** Finance operations, HR management, payroll
- **Expected Users:** 8-15 staff
- **Network Range:** 192.168.1.64 - 192.168.1.127
- **Subnet:** 192.168.1.64/26
- **Gateway:** 192.168.1.65
- **DHCP Pool:** 192.168.1.70 - 192.168.1.110

#### VLAN 3: Customer Service/Reception Department
- **Purpose:** Customer support, reception desk operations
- **Expected Users:** 10-20 staff
- **Network Range:** 192.168.1.128 - 192.168.1.191
- **Subnet:** 192.168.1.128/26
- **Gateway:** 192.168.1.129
- **DHCP Pool:** 192.168.1.135 - 192.168.1.175

### Network Topology

```
                    ┌─────────────────┐
                    │  Cisco Router   │
                    │  (ISP Gateway)  │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   Cisco Switch  │
                    │  (VLAN Capable) │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
   VLAN 1: Admin/IT    VLAN 2: Finance/HR   VLAN 3: Customer Service
   GW: 192.168.1.1    GW: 192.168.1.65    GW: 192.168.1.129
        │                    │                    │
    ┌───▼────┐           ┌───▼────┐          ┌───▼────┐
    │  WiFi  │           │  WiFi  │          │  WiFi  │
    │   AP   │           │   AP   │          │   AP   │
    └────────┘           └────────┘          └────────┘
        │                    │                    │
    [Devices]           [Devices]             [Devices]
```

---

## Implementation Approach

### Phase 1: Planning & Design (Current)
- Network topology finalization
- IP addressing scheme design
- VLAN planning
- Wireless access point placement planning
- Documentation preparation

### Phase 2: Equipment Acquisition
- Procure Cisco Router
- Procure Cisco Switch
- Procure Wireless Access Points
- Procure network cables and peripherals

### Phase 3: Configuration
- Router configuration
- Switch VLAN setup
- DHCP server configuration
- Inter-VLAN routing setup
- Wireless network configuration
- Access control list (ACL) setup

### Phase 4: Testing & Validation
- Connectivity testing between VLANs
- DHCP pool verification
- Wireless connectivity testing
- Performance benchmarking
- Security validation

### Phase 5: Deployment
- Installation in branch location
- User device configuration
- Training for IT staff
- Handover documentation

---

## Key Success Criteria

✅ All 3 departments have independent VLANs
✅ Automatic IP assignment working for all users
✅ Seamless communication between departments
✅ Wireless coverage in all areas
✅ Network uptime > 99%
✅ No data loss or security breaches
✅ User satisfaction > 95%

---

## Resource Allocation

### Team Requirements
- **Network Engineer:** 1 (Lead)
- **Junior Network Admin:** 1 (Support)
- **IT Support Specialist:** 1 (Deployment & Testing)

### Budget Considerations
- Cisco Router & Switch
- Wireless Access Points (qty 3)
- Network cabling and patches
- Implementation and configuration labor

---

## Risk Analysis

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Equipment delays | High | Early procurement, vendor communication |
| Configuration errors | High | Thorough testing, documentation review |
| VLAN misconfiguration | Medium | Validation testing before go-live |
| Wireless interference | Medium | Site survey, proper AP placement |
| Security vulnerabilities | High | Access control lists, firewalls, training |

---

## Communication Plan

### Stakeholders
- XYZ Company Management
- Branch Manager
- IT Department (HQ)
- Department Heads (Admin, Finance, Customer Service)

### Reporting Frequency
- Weekly: Project status updates
- Bi-weekly: Technical implementation reviews
- Upon completion: Final sign-off and handover

---

## Compliance & Standards

- **IEEE 802.11** (Wireless networking standards)
- **IEEE 802.1Q** (VLAN standards)
- **RFC 2131** (DHCP protocol)
- **Cisco Best Practices** for network design
- **Company IT Security Policies**

---

## Next Steps

1. **Review and Approve** this project overview
2. **Proceed to** Network Design & Architecture documentation
3. **Begin** VLAN and IP addressing planning
4. **Coordinate** equipment procurement
5. **Finalize** implementation timeline

---

## Document Information

| Property | Value |
|----------|-------|
| Document Title | Project Overview - XYZ Company Bonalbo Branch |
| Version | 1.0 |
| Status | Active |
| Last Updated | June 2026 |
| Author | Network Engineering Team |
| Review Status | Pending Approval |

---

## Related Documents

- [Network Design & Architecture](./NETWORK_DESIGN.md)
- [VLAN Configuration](./VLAN_CONFIGURATION.md)
- [DHCP & IP Addressing](./DHCP_IP_ADDRESSING.md)
- [Wireless Network Setup](./WIRELESS_NETWORK.md)
- [Implementation Guide](./IMPLEMENTATION_GUIDE.md)
- [Testing & Validation](./TESTING_VALIDATION.md)

---

**For questions or clarifications, contact the Network Engineering Team**
