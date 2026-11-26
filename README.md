# Packet Tracer - Switch Security Configuration

## 📌 Project Overview

This repository contains the complete configuration documentation, VLAN mappings, and Cisco IOS CLI commands for the **Packet Tracer - Switch Security Configuration** lab.

The objective of this lab is to harden Layer 2 access switches (**SW-1** and **SW-2**) by implementing secure 802.1Q trunks with DTP disabled, isolating unused ports in a blackhole VLAN, configuring Port Security (static and sticky MAC learning with `restrict` violation mode), enabling DHCP Snooping with rate limiting, and deploying Rapid PVST+ PortFast and BPDU Guard.

## 📋 VLAN Table

| Switch | VLAN Number | VLAN Name | Port Membership | Network |
| :--- | :--- | :--- | :--- | :--- |
| **SW-1** | 10 | `Admin` | `F0/1`, `F0/2` | `192.168.10.0/24` |
| **SW-1** | 20 | `Sales` | `F0/10` | `192.168.20.0/24` |
| **SW-1** | 99 | `Management` | `F0/24` | `192.168.99.0/24` |
| **SW-1** | 100 | `Native` | `G0/1`, `G0/2` | None |
| **SW-1** | 999 | `BlackHole` | All unused | None |
| **SW-2** | 10 | `Admin` | `F0/1`, `F0/22` | `192.168.10.0/24` |
| **SW-2** | 20 | `Sales` | `F0/10` | `192.168.20.0/24` |
| **SW-2** | 99 | `Management` | `F0/24` | `192.168.99.0/24` |
| **SW-2** | 100 | `Native` | None | None |
| **SW-2** | 999 | `BlackHole` | All unused | None |

## ⚙️ Configuration Instructions & CLI Commands

### Part 1: Create a Secure Trunk

1. Connect port **`G0/2`** on **SW-1** to port **`G0/2`** on **SW-2** using a copper straight-through cable in Packet Tracer.
2. Create **VLAN 100** named **`Native`** on both switches.
3. Configure **`G0/1`** and **`G0/2`** as static trunks, disable DTP negotiation (`switchport nonegotiate`), and assign **VLAN 100** as the native VLAN on both switches.

#### SW-1 Configuration
```cisco
SW-1> enable
SW-1# configure terminal
SW-1(config)# vlan 100
SW-1(config-vlan)# name Native
SW-1(config-vlan)# exit

SW-1(config)# interface range g0/1 - 2
SW-1(config-if-range)# switchport mode trunk
SW-1(config-if-range)# switchport nonegotiate
SW-1(config-if-range)# switchport trunk native vlan 100
SW-1(config-if-range)# exit
```

#### SW-2 Configuration
```cisco
SW-2> enable
SW-2# configure terminal
SW-2(config)# vlan 100
SW-2(config-vlan)# name Native
SW-2(config-vlan)# exit

SW-2(config)# interface range g0/1 - 2
SW-2(config-if-range)# switchport mode trunk
SW-2(config-if-range)# switchport nonegotiate
SW-2(config-if-range)# switchport trunk native vlan 100
SW-2(config-if-range)# exit
```

---

### Part 2: Secure Unused Switchports

On **SW-1**, create **VLAN 999** named **`BlackHole`** (case-sensitive), move all unused switchports (`F0/3 - 9`, `F0/11 - 23`) into VLAN 999 in static access mode, and administratively shut them down.

```cisco
SW-1(config)# vlan 999
SW-1(config-vlan)# name BlackHole
SW-1(config-vlan)# exit

SW-1(config)# interface range f0/3 - 9, f0/11 - 23
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport access vlan 999
SW-1(config-if-range)# shutdown
SW-1(config-if-range)# exit
```

---

### Part 3: Implement Port Security

On **SW-1**, activate port security on all active access ports (`F0/1`, `F0/2`, `F0/10`, `F0/24`) with:
* **Maximum MAC addresses:** `4`
* **Sticky MAC learning:** `switchport port-security mac-address sticky`
* **Violation mode:** `restrict` (drops packets from unauthorized MACs, logs a Syslog message, and increments the violation counter without disabling the port)
* **Static MAC address on `F0/1`:** Statically configure the connected PC's MAC address (replace `<PC-MAC-ADDRESS>` with the host's actual MAC address, e.g., `0001.0001.0001`)

```cisco
SW-1(config)# interface range f0/1 - 2, f0/10, f0/24
SW-1(config-if-range)# switchport port-security
SW-1(config-if-range)# switchport port-security maximum 4
SW-1(config-if-range)# switchport port-security mac-address sticky
SW-1(config-if-range)# switchport port-security violation restrict
SW-1(config-if-range)# exit

SW-1(config)# interface f0/1
SW-1(config-if)# switchport port-security mac-address <PC-MAC-ADDRESS>
SW-1(config-if)# exit
```

---

### Part 4: Configure DHCP Snooping

1. On **SW-1**, enable DHCP snooping globally, configure the trunk ports (`G0/1 - 2`) as **trusted**, and rate-limit untrusted access ports (`F0/1 - 2`, `F0/10`, `F0/24`) to **5 DHCP packets per second**.
2. On **SW-2**, enable DHCP snooping globally and for **VLANs 10, 20, and 99**.

#### SW-1 Configuration
```cisco
SW-1(config)# ip dhcp snooping

SW-1(config)# interface range g0/1 - 2
SW-1(config-if-range)# ip dhcp snooping trust
SW-1(config-if-range)# exit

SW-1(config)# interface range f0/1 - 2, f0/10, f0/24
SW-1(config-if-range)# ip dhcp snooping limit rate 5
SW-1(config-if-range)# exit
```

#### SW-2 Configuration
```cisco
SW-2(config)# ip dhcp snooping
SW-2(config)# ip dhcp snooping vlan 10,20,99
SW-2(config)# exit
```

---

### Part 5: Configure PortFast and BPDU Guard

1. On **SW-1**, enable **PortFast** and **BPDU Guard** on all active access ports (`F0/1 - 2`, `F0/10`, `F0/24`).
2. On **SW-2**, enable **PortFast by default** for all access ports (`spanning-tree portfast default`).

#### SW-1 Configuration
```cisco
SW-1(config)# interface range f0/1 - 2, f0/10, f0/24
SW-1(config-if-range)# spanning-tree portfast
SW-1(config-if-range)# spanning-tree bpduguard enable
SW-1(config-if-range)# end
SW-1# copy running-config startup-config
```

#### SW-2 Configuration
```cisco
SW-2(config)# spanning-tree portfast default
SW-2(config)# end
SW-2# copy running-config startup-config
```

## 🔍 Verification Commands

Run these commands in Privileged EXEC mode (`#`) to verify all security configurations:

```cisco
! Verify static trunks, DTP status, and Native VLAN 100
show interfaces trunk
show interfaces g0/1 switchport

! Verify VLANs 100 (Native) and 999 (BlackHole) port assignments
show vlan brief

! Verify Port Security settings, sticky MACs, and violation mode
show port-security
show port-security interface f0/1
show port-security address

! Verify DHCP Snooping trust states, rate limits, and active VLANs
show ip dhcp snooping

! Verify PortFast and BPDU Guard operational states
show spanning-tree summary
show spanning-tree interface f0/1 detail
```