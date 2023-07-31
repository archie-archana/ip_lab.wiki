LAB 1 
1.Diable network Adapter


![image](https://github.com/archie-archana/ip_lab/assets/140914702/e03285e8-7361-4ecd-b60a-a76c15b57288)


2. Ipconfig – command
* Ifconfig is used to configure kernel network interfaces. This command displays current network configuration information ie,ip addresses, broadcast addresses and subnet.


![image](https://github.com/archie-archana/ip_lab/assets/140914702/650da65a-d450-4e08-94de-9de2f5ac3cc4)

* Ifconfig/all  - Displays ip and gateway informations along with DHCP information.


![image](https://github.com/archie-archana/ip_lab/assets/140914702/898cdba3-9c67-4b3a-bda0-1e137e9bad7d)


![image](https://github.com/archie-archana/ip_lab/assets/140914702/0f66e8ef-57fb-4093-b1b1-b9b1f187e3e9)

* Ipconfig/renew- in DHCP server we can release router its assigned IP address and get a new one from router.The command triggers at device  and the router or ISP assigns a new one.

![image](https://github.com/archie-archana/ip_lab/assets/140914702/e8d081fd-c96b-47ca-8253-f326ee016084)

* Ipconfig/release – The router release its assigned ip address and get a new one from ISP.


![image](https://github.com/archie-archana/ip_lab/assets/140914702/8639d291-59d6-4eed-866d-72a3336d9e7d)


A dns cache is a record of all queries(ip addresses) to DNS server from our browser.

* Flushdns command – helps in requesting an updates version of websites and prevents DNS cache poisoning in which black hat hackers gain maliciously gain access to our DNS cache.


![image](https://github.com/archie-archana/ip_lab/assets/140914702/451591a6-c229-4b22-95b4-13fafa6424e2)

* Ifconfig/showclassid adapter – DHCP user classes allow additional or modified dhcp option to be applied to subset of computers on network as identified class.
![image](https://github.com/archie-archana/ip_lab/assets/140914702/35a630d5-d874-48cd-8d4b-e8f0b3f336de)

The error is caused because the of manually setting static IP addreses.

* Ipconfig/setclassid adapter – to assign a class iD to system adapter.if no classid is specified the current id is removed

![image](https://github.com/archie-archana/ip_lab/assets/140914702/f7d775de-b6b0-404a-898f-cd7a6b4fb807)
This error occurred as the computer fails to require additional authentication from admin.

* Ifconfig/registerdns adapter – command update or create the DNS record on server.

![image](https://github.com/archie-archana/ip_lab/assets/140914702/a37a7770-ba61-4f32-8bc0-0b0f8d703e64)

* Ipconfig/? -  Displays all available option

![image](https://github.com/archie-archana/ip_lab/assets/140914702/f43e3b92-acbf-41cf-a785-0b373d865823)

 
 
## PING COMMAND 
PiNG command is used to check the network connectivity  between host and server. This command takes as input the IP address or the URL and sends a data packet to the specified address with the message ping  and get a response from the server/host this time is recorded.

![image](https://github.com/archie-archana/ip_lab/assets/140914702/f737368f-0ee4-47c1-a963-b14a24269098)

* CHANGING NUMBER OF ECHO REQUEST SENT
Four is default number of echo requeswt sent 
![image](https://github.com/archie-archana/ip_lab/assets/140914702/e318ac86-20c1-41ef-bc9b-89701f85c9be)

* CHANGING SIZE OF PING PACKET 
![image](https://github.com/archie-archana/ip_lab/assets/140914702/7d88ea49-9d9b-4cd6-afa0-578562cba897)

* CHANGING THE TIMEOUT OF PING RESPONSE
![image](https://github.com/archie-archana/ip_lab/assets/140914702/3f235177-eeae-4089-bfff-590b73d71be9)

* Set ‘do not fragment’ bit on ping
![image](https://github.com/archie-archana/ip_lab/assets/140914702/db749b0d-98ca-4208-a685-a7d522febcbf)




## TRACERT 
 The traceroute command is used to determine the path between two connections. Often a connection to another device will have to go through multiple routers. The traceroute command will return the names or IP addresses of all the routers between two devices.
 .
![image](https://github.com/archie-archana/ip_lab/assets/140914702/0b949acd-67fc-4e44-b88f-961afe720844)

NSLOOKUP 
Nslookup is the name of a program that lets users enter a [host](https://www.techtarget.com/searchnetworking/definition/host) name and find out the corresponding [IP address](https://www.techtarget.com/whatis/definition/IP-address) or domain name system ([DNS](https://www.techtarget.com/searchnetworking/definition/domain-name-system)) record. Users can also enter a command in nslookup to do a reverse DNS lookup and find the host name for a specified IP address.

![image](https://github.com/archie-archana/ip_lab/assets/140914702/3a835e20-8d26-458c-a2b4-245898db0e3e)

## NETSTAT 
The network statistics ( netstat ) command is a networking tool used for troubleshooting and configuration, that can also serve as a monitoring tool for connections over the network.

![image](https://github.com/archie-archana/ip_lab/assets/140914702/c8e20e8f-e457-4acc-a218-7ce979901066)

* Displaying Per Protocol Statistics

The netstat -s option displays per protocol statistics for the UDP, TCP, ICMP, and IP protocols.
![image](https://github.com/archie-archana/ip_lab/assets/140914702/d54e62c7-14b9-47fd-8dbb-f1a22f8f5678)
![image](https://github.com/archie-archana/ip_lab/assets/140914702/b3056d1d-0886-445b-ac4f-7f1b2245999d)

* Displaying Routing Table Status
The -r  of netstat displays the IP routing table

![image](https://github.com/archie-archana/ip_lab/assets/140914702/09bc7458-8e2a-4a05-8347-886dbe9c00bf)

* Displays Ethernet statistics
-e displays  the number of bytes and packets sent and received.
![image](https://github.com/archie-archana/ip_lab/assets/140914702/10ab594c-78b5-42a2-9031-bed2ee234e73)


* Displays all active TCP connections
-a Displays all active TCP connections and the TCP and UDP ports on which the computer is listening.
![image](https://github.com/archie-archana/ip_lab/assets/140914702/dcc9eb7a-4e6e-4978-949a-13bb53a9a0a6)

* Displays active TCP connections
-o Displays active TCP connections and includes the process ID (PID) for each connection.
connections for the protocol
![image](https://github.com/archie-archana/ip_lab/assets/140914702/25aef265-8b68-4831-829b-3edd65b53c35)

-p Shows connections for the protocol specified by Protocol.
![image](https://github.com/archie-archana/ip_lab/assets/140914702/ecb01918-a1f7-409b-bc39-efc104c4f542)



## ARP Command
The arp command is used to display or modify the ARP cache on a computer.

![image](https://github.com/archie-archana/ip_lab/assets/140914702/cf4072bc-9ecb-44e0-8a96-1ad600cb7640)
