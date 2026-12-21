**1. NAT / PAT Lab**

**Project Description:**

Configure NAT and PAT on a Cisco router to allow private LAN devices to communicate with external networks using public IP addresses.
Topology and IP addressing

**Device	Interface	IP address**
R1	G0/0 (LAN)	192.168.10.1/24
R1	G0/1 (WAN)	203.0.113.1/30
ISP	G0/0	203.0.113.2/30
PC1	LAN	DHCP / 192.168.10.10

**A. NAT Configuration (Static NAT)**
Static NAT maps one private IP address to one public IP address.
enable
configure terminal

interface g0/0
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 no shutdown

interface g0/1
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 no shutdown

ip nat inside source static 192.168.10.10 203.0.113.10

ip route 0.0.0.0 0.0.0.0 203.0.113.2

end
write memory


**B. PAT Configuration (NAT Overload)****
PAT allows multiple private devices to share one public IP address using different port numbers.
access-list 1 permit 192.168.10.0 0.0.0.255

ip nat inside source list 1 interface g0/1 overload


**Verification**
show ip nat translations
show ip nat statistics
show access-lists


Expected Result: LAN devices can access external networks through the WAN interface using PAT.
