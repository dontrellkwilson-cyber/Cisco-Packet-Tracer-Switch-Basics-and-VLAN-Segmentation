# Cisco Packet Tracer Switch Basics and VLAN Segmentation Lab

This Cisco Packet Tracer lab demonstrates how to configure basic settings on a Cisco Layer 2 switch and use VLANs to logically separate devices on a network.

The lab begins by placing two computers in the same subnet and confirming that they can communicate. VLAN 2 and VLAN 3 are then created, and each computer is assigned to a different VLAN. A second connectivity test confirms that devices in separate VLANs cannot communicate without Layer 3 routing.

## Lab Objectives

- Build a basic switched network in Cisco Packet Tracer.
- Assign static IPv4 addresses to two end devices.
- Verify connectivity before VLAN segmentation.
- Configure a hostname on a Cisco switch.
- Create and name VLANs.
- Configure switch ports as access ports.
- Assign access ports to different VLANs.
- Verify VLAN membership.
- Test connectivity after VLAN segmentation.
- Explain why devices in separate VLANs cannot communicate without routing.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS command-line interface
- Cisco 2960 Layer 2 switch
- IPv4
- ICMP
- Virtual LANs
- Ethernet access ports

## Network Topology

The network contains:

- One Cisco 2960 Layer 2 switch
- Two end devices
- Two Ethernet connections
- One access port assigned to VLAN 2
- One access port assigned to VLAN 3

```text
PC1 ---------------- Switch S1 ---------------- PC2
192.168.10.1          Cisco 2960                192.168.10.2
Fa0/1 - VLAN 2                                  Fa0/2 - VLAN 3
```

## Addressing Table

The VLAN assignments shown below represent the final configuration after VLAN segmentation was applied.

| Device | Interface | IPv4 Address | Subnet Mask | VLAN |
|---|---|---:|---:|---:|
| PC1 | FastEthernet0 | 192.168.10.1 | 255.255.255.0 | VLAN 2 |
| PC2 | FastEthernet0 | 192.168.10.2 | 255.255.255.0 | VLAN 3 |
| S1 | Fa0/1 | N/A | N/A | VLAN 2 |
| S1 | Fa0/2 | N/A | N/A | VLAN 3 |

No default gateway was configured because the lab did not include a router or multilayer switch. The initial connectivity test remained within the same IPv4 subnet and VLAN.

## Part 1: Configure the End Devices

Static IPv4 addresses were assigned to both computers.

### PC1 Configuration

```text
IPv4 Address: 192.168.10.1
Subnet Mask: 255.255.255.0
```

### PC2 Configuration

```text
IPv4 Address: 192.168.10.2
Subnet Mask: 255.255.255.0
```

Both computers were initially connected to ports in the default VLAN. Because they were in the same IPv4 subnet and VLAN, they could communicate through the switch.

## Part 2: Test Initial Connectivity

PC1 was used to ping PC2 before VLAN segmentation was configured.

```text
C:\> ping 192.168.10.2
```

### Initial Result

```text
Reply from 192.168.10.2
Reply from 192.168.10.2
Reply from 192.168.10.2
Reply from 192.168.10.2
```

The successful ping confirmed that:

- The Ethernet cables were connected correctly.
- The switch ports were operational.
- Both devices were in the same broadcast domain.
- Layer 1 and Layer 2 connectivity were working.

## Part 3: Configure the Switch Hostname

The Cisco IOS command-line interface was used to enter privileged EXEC mode and global configuration mode.

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname S1
```

After the hostname was configured, the command prompt changed from `Switch` to `S1`.

## Part 4: Create the VLANs

Two VLANs were created and given descriptive names.

```cisco
S1(config)# vlan 2
S1(config-vlan)# name Sales
S1(config-vlan)# exit

S1(config)# vlan 3
S1(config-vlan)# name Finance
S1(config-vlan)# exit
```

### VLAN Information

| VLAN ID | VLAN Name | Purpose |
|---:|---|---|
| 1 | default | Default switch VLAN |
| 2 | Sales | Sales department devices |
| 3 | Finance | Finance department devices |

## Part 5: Verify VLAN Creation

The VLAN database was checked using the following command:

```cisco
S1# show vlan brief
```

The output confirmed that VLAN 2 and VLAN 3 were active and available for port assignment.

Expected VLAN information:

```text
VLAN  Name       Status
1     default    active
2     Sales      active
3     Finance    active
```

At this point, the new VLANs existed, but the computer-facing ports still needed to be assigned to them.

## Part 6: Configure Access Ports

FastEthernet0/1 was assigned to VLAN 2 for the Sales network.

```cisco
S1(config)# interface fastethernet 0/1
S1(config-if)# switchport mode access
S1(config-if)# switchport access vlan 2
S1(config-if)# exit
```

FastEthernet0/2 was assigned to VLAN 3 for the Finance network.

```cisco
S1(config)# interface fastethernet 0/2
S1(config-if)# switchport mode access
S1(config-if)# switchport access vlan 3
S1(config-if)# exit
```

The `switchport mode access` command configured each interface as a Layer 2 access port.

The `switchport access vlan` command assigned each interface to its designated VLAN.

## Part 7: Verify Port Assignments

The VLAN configuration was verified again.

```cisco
S1# show vlan brief
```

The expected port assignments were:

```text
VLAN  Name       Status    Ports
1     default    active    Fa0/3-Fa0/24, Gi0/1-Gi0/2
2     Sales      active    Fa0/1
3     Finance    active    Fa0/2
```

This confirmed that:

- Fa0/1 was assigned to VLAN 2.
- Fa0/2 was assigned to VLAN 3.
- The remaining switch ports stayed in VLAN 1.

## Part 8: Test Connectivity After VLAN Segmentation

PC1 attempted to ping PC2 again after the access ports were assigned to separate VLANs.

```text
C:\> ping 192.168.10.2
```

### Final Result

```text
Request timed out.
Request timed out.
Request timed out.
Request timed out.
```

The failed ping was expected.

Although both computers still had IPv4 addresses in the same subnet, they were placed in separate VLANs. Each VLAN creates a separate Layer 2 broadcast domain.

The Layer 2 switch cannot forward traffic directly between VLAN 2 and VLAN 3.

Communication between the VLANs would require separate IPv4 subnets for each VLAN, appropriate default gateways, and a Layer 3 device capable of routing between them.

Common inter-VLAN routing methods include:

- Router-on-a-stick using an 802.1Q trunk
- A multilayer switch configured with switched virtual interfaces
- A router with separate physical interfaces for each VLAN

## Verification Commands

The following commands can be used to verify the switch configuration:

```cisco
show vlan brief
show interfaces status
show interfaces switchport
show running-config
```

## Troubleshooting

### Devices Communicate Before VLAN Configuration but Not Afterward

This is the expected result when the devices are assigned to separate VLANs and no Layer 3 routing device is present.

### A Port Does Not Appear Under the Correct VLAN

Verify the interface configuration:

```cisco
S1# show interfaces switchport
```

Reapply the access-port configuration when necessary:

```cisco
S1(config)# interface fastethernet 0/1
S1(config-if)# switchport mode access
S1(config-if)# switchport access vlan 2
```

### A VLAN Does Not Appear in the VLAN Table

Verify that the VLAN was created:

```cisco
S1# show vlan brief
```

Create the VLAN again when necessary:

```cisco
S1(config)# vlan 2
S1(config-vlan)# name Sales
```

## Skills Demonstrated

- Cisco switch CLI navigation
- Basic Cisco IOS configuration
- IPv4 host configuration
- Layer 1 and Layer 2 connectivity testing
- VLAN creation and naming
- Access-port configuration
- VLAN membership verification
- ICMP connectivity testing
- Network segmentation
- Basic network troubleshooting
- Understanding broadcast domains
- Understanding the need for inter-VLAN routing

## Key Takeaways

- Devices in the same VLAN and IPv4 subnet can communicate through a Layer 2 switch.
- VLANs divide a physical switch into separate logical networks.
- Access ports carry traffic for one VLAN.
- Devices assigned to different VLANs are placed in separate broadcast domains.
- A Layer 2 switch cannot route traffic between VLANs.
- Inter-VLAN communication requires a router or multilayer switch.
- Each routed VLAN should normally use its own IPv4 subnet and default gateway.

## Possible Lab Expansion

This lab can be expanded by adding:

- Router-on-a-stick configuration
- An 802.1Q trunk link
- Default gateways for each VLAN
- Separate IPv4 subnets for VLAN 2 and VLAN 3
- Inter-VLAN routing
- Additional switches and trunk ports
- DHCP services for each VLAN
- VLAN security and unused-port shutdown

## Screenshots

### Network Topology

<p align="center">
  <img width="1013" height="391" alt="Cisco Packet Tracer topology containing one Cisco switch and two connected PCs" src="https://github.com/user-attachments/assets/ee5fdd07-d06c-46c9-a34a-305b5d7e7064" />
</p>

### Host IP Configuration

<p align="center">
  <img src="https://github.com/user-attachments/assets/4ba629b4-9f32-4d12-a4ac-6e72d0e78833" width="49%" alt="PC1 static IPv4 address configuration" />
  <img src="https://github.com/user-attachments/assets/e01a8750-4076-4813-b338-03ca2f35c467" width="49%" alt="PC2 static IPv4 address configuration" />
</p>

### Initial Connectivity Test

<p align="center">
  <img width="743" height="769" alt="Successful initial ping from PC1 to PC2 before VLAN segmentation" src="https://github.com/user-attachments/assets/fd16ff8b-bb70-4562-a01f-fbc8e90dd25a" />
</p>

### Basic Switch Configuration

<p align="center">
  <img width="649" height="671" alt="Cisco IOS basic switch configuration and S1 hostname assignment" src="https://github.com/user-attachments/assets/adf899d4-85b6-4197-a8cd-0c11299bbde7" />
</p>

### VLAN Creation

<p align="center">
  <img width="677" height="686" alt="Cisco IOS configuration showing the creation of Sales VLAN 2 and Finance VLAN 3" src="https://github.com/user-attachments/assets/914643e5-b616-4ce6-8658-23de2014ba73" />
</p>

### VLAN Port Assignment

<p align="center">
  <img width="650" height="660" alt="Cisco switch access-port assignments for Sales VLAN 2 and Finance VLAN 3" src="https://github.com/user-attachments/assets/794ca50f-5d0f-4625-920f-3f314c94e28a" />
</p>

### Connectivity Test After Segmentation

<p align="center">
  <img width="651" height="660" alt="Failed ping between PC1 and PC2 after the devices were assigned to separate VLANs" src="https://github.com/user-attachments/assets/b4bef451-1f9b-418d-9927-0a121fafd872" />
</p>

## Conclusion

This lab demonstrated how VLANs can be used to logically segment devices connected to the same physical switch. PC1 and PC2 could communicate before VLAN assignment because they were in the same broadcast domain. After Fa0/1 and Fa0/2 were assigned to separate VLANs, communication failed because the Layer 2 switch lacked a mechanism to route traffic between the VLANs.

The results confirmed that the switch configuration and VLAN segmentation operated as expected.

## Lab Documentation

- [View the complete Cisco Packet Tracer Switch Basics and VLAN Segmentation Lab PDF](https://github.com/user-attachments/files/30029880/Cisco-Packet-Tracer-Switch-Basics-and-VLAN-Segmentation.pdf)
