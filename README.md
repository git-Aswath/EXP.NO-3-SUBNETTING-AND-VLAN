# EXP.NO-3-SUBNETTING-AND-VLAN
## AIM
To study and implement subnetting and Virtual LAN (VLAN) configuration using Cisco Packet Tracer and understand how to divide a network into smaller networks and configure communication between VLANs.
## REQUIREMENTS
- Computer system
- Cisco Packet Tracer software
- Router
- Layer 2 switches
- PCs
- Ethernet cables
  
## THEORY
Subnetting:

Subnetting is the process of dividing a large network into smaller networks called subnets. It helps to utilize IP addresses efficiently, reduce network traffic, and improve network management.

VLAN (Virtual Local Area Network):

A VLAN is a logical grouping of devices within a network, regardless of their physical location. It divides a single physical network into multiple logical networks.

Advantages of VLAN:
- Improves network security.
- Reduces broadcast traffic.
- Provides better network management.
- Improves network performance.

 ## PROCEDURE
Part A: Subnetting
Consider the network address:

192.168.1.0/24

Divide it into 4 subnets.

Subnet calculation:
- Default subnet mask: 255.255.255.0
- Required subnets: 4
- Borrowed bits: 2
- New subnet mask: 255.255.255.192
- New CIDR: /26
Subnet table:
Subnet	Network Address	Usable IP Range	Broadcast
1	192.168.1.0	.1 – .62	.63
2	192.168.1.64	.65 – .126	.127
3	192.168.1.128	.129 – .190	.191
4	192.168.1.192	.193 – .254	.255
  Part B: VLAN Configuration
Step 1: Create the topology
Step 2: Assign IP addresses
Step 3: Configure VLANs on the switch
Step 4: Assign switch ports to VLANs
Step 5: Verify VLAN configuration
Step 6: Test connectivity
# PROGRAM
```
enable
configure terminal

vlan 10
name ADMIN
exit

vlan 20
name STUDENTS
exit

vlan 30
name STAFF
exit

interface range fastEthernet 0/1-5
switchport mode access
switchport access vlan 10
exit

interface range fastEthernet 0/6-10
switchport mode access
switchport access vlan 20
exit

interface range fastEthernet 0/11-15
switchport mode access
switchport access vlan 30
exit

end
write memory
```
# CIRCUIT DIAGRAM


<img width="1584" height="1002" alt="image" src="https://github.com/user-attachments/assets/e45267b9-d13c-4956-bef7-20b5e11feb54" />


# OUTPUT


<img width="1436" height="1080" alt="image" src="https://github.com/user-attachments/assets/55674ab9-823d-48f5-827d-ca9d3bc66870" />


# RESULT

Thus, subnetting was performed successfully by dividing the given network into four subnets, and VLANs were created and configured successfully using Cisco Packet Tracer.
