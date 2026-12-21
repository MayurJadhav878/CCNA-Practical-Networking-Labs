**HSRP Lab – First Hop Redundancy**

Project Description: Configure Hot Standby Router Protocol (HSRP) to provide gateway redundancy between two Cisco routers.

**IP Addressing**
Device	IP address
R1	192.168.10.2/24
R2	192.168.10.3/24
HSRP Virtual IP	192.168.10.1
PC1 Gateway	192.168.10.1

**A. R1 Configuration – Active Router**

enable
configure terminal

interface g0/0
 ip address 192.168.10.2 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
 no shutdown

end
write memory


**B. R2 Configuration – Standby Router**

enable
configure terminal

interface g0/0
 ip address 192.168.10.3 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 100
 standby 10 preempt
 no shutdown

end
write memory


**C. PC Configuration**
Configure the PC with:
ip 192.168.10.10/24 192.168.10.1


**Verification**
show standby brief
show standby
show ip interface brief


**Failover Testing**
1. Verify R1 is Active.
2. Verify R2 is Standby.
3. Ping the virtual gateway from PC1.
4. Shut down R1's LAN interface.
5. Check whether R2 becomes Active.
6. Verify PC1 can still reach the virtual gateway.

Expected Result: If the active router fails, the standby router takes over the virtual gateway role.
