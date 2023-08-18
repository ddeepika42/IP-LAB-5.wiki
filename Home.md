# 1.Perform the following steps to capture the DHCP traffic.
##  Windows Command Prompt application
![Screenshot (3)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/af121ba1-f067-4883-b30c-13a4c9c92d36)
![Screenshot (4)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/4fd8b1c5-985b-4ff7-b4ee-65e7d5895144)
![Screenshot (5)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/8ce5d34f-c6f2-4e32-9e99-293efa9aaddb)
![Screenshot (6)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/15c2630f-bc97-44be-98f5-4350fe6947f0)
![Screenshot (7)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/89c211ab-8a86-4453-b9a2-866f0c06d2d4)

## 2.Open the captured traffic file and given pcap file “dhcp”in Wireshark to answer the following questions. 
### a)Are DHCP messages sent over UDP or TCP?
![2 1](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/7b33f6b2-f9af-4591-9261-0f4bd64ab12d)

### b)Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.
![2 2(1)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/5bbbcc26-e075-48cb-866f-aefb0cdd0dc7)
1) Src – 68, Dst – 67
2) Dst – 67, Src – 68
3) Src – 68, Dst – 67
4) Dst – 67, Src – 68

### c)What is the link-layer (e.g., Ethernet) address of your host?
![2 3](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/b12591be-6c63-41b3-8f92-7bc9300309cf)

### d)What values in the DHCP discover message differentiate this message from the DHCP request message?
The message type value differentiates from the discover and request message, **1** is for discover and **3** is for request.

### e)What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?
![2 4(1)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/4d7afd16-3492-440d-8b04-f6ce167fb5a6)
The purpose of the Transaction-ID field is to differentiate between the groups of messages.

### f)A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.
Discover Src – 0.0.0.0, Dst – 255.255.255.255
Offer Src – 192.168.1.1, Dst – 255.255.255.255
Request Src – 0.0.0.0, Dst – 55.255.255.255
ACK DHCP – 192.168.1.1, Dst – 255.255.255.255

### g)What is the IP address of your DHCP server?
IP address of DHCP server :192.168.1.101
![2 7(1)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/04b3ca8b-2937-4c4c-8e6b-a91f117ac29f)

### h)What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.
![2 8(1)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/9d3e984e-3234-4888-aa04-1bed98b042e1)

### i)In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?
Since the IP is 0.0.0.0 it is telling us that there is no relay agent. If there were an IP there then we could give values in the trace.

### j)Explain the purpose of the router and subnet mask lines in the DHCP offer message.
The subnet mask line tells the client which subnet mask to use. The router line indicates where the client should send messages by default gateway.

### k)In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?
![2 9](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/08a7f055-5098-4a2e-8031-61f09268080a)

### l)Explain the purpose of the lease time. How long is the lease time in your experiment?
The purpose of the release message is to release the IP address back to the server.
There is no veriﬁcation that the release message has been received by the server.
If the message is lost, the client releases the IP address, but the server will not reassign that address until the clients lease on the address expires.

### m)What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?
The DHCP release message ends the users lease. Yes it does issue an achknowledgment of receipt and if its lost it will just continue to run until the lease expires.

### n)Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets.
Yes, they appear to be broadcasts sent out by the network to build up the known IP addresses by the clients network.
![2 10(1)](https://github.com/ddeepika42/IP-LAB-5/assets/59677495/5cb9dbbf-4756-434a-a285-c2371a08c72b)






