**SMTP Lab**

Project Description: Configure and test Simple Mail Transfer Protocol (SMTP) to understand how email messages are transmitted between email servers.

**Example IP addressing**
Device	IP address
R1 Gateway	192.168.10.1
Mail Server	192.168.10.10
PC1	192.168.10.20

**Server Configuration**
On your EVE-NG server VM or a supported email-server appliance:

1. Assign IP 192.168.10.10/24.
2. Configure gateway 192.168.10.1.
3. Enable SMTP service.
4. Create email accounts, for example:
   - user1@lab.local
   - user2@lab.local
5. Configure an email client with the mail server address.


**SMTP ports:**
25	SMTP server-to-server transfer
587	SMTP message submission
465	SMTP over implicit TLS

**Cisco Router Configuration**

Cisco IOS does not normally act as an SMTP mail server. It can, however, send email alerts through a configured SMTP server on supported IOS versions.
configure terminal

ip domain-name lab.local

ip name-server 192.168.10.10

ip smtp server 192.168.10.10

end


**Verification**
- Send an email from user1 to user2.
- Check whether the email reaches the recipient.
- Verify SMTP connectivity to the mail server.
- Check firewall rules for the required SMTP port.
  
Expected Result: Successful email transmission between configured email accounts.
