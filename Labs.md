**Class Lab 1-1 - Network Connectivity testing (remote version)**

     ipconfig- Displays all the current TCP/IP network configuration values (type "ifconfig")
     ping- Tests if a particular host is reachable across an IP network (type "ping")
     tracert- determines the route to a destination by sending internet control message protocol (IMCP) packets to the destination 
             (type "tracert")
     nslookup- quires internet domain name servers (type "nslookup")


**Lab 2-1: Intro to Packet Tracer and Deploying/Pinging Devices**

     To deploy workstations and switches in packet tracer you select the device type in the bottom left and then click and drag the 
specific device. 

     To connect devices with cables you can either pick a specific cable or choose the lightning cable which will automatically choose the correct type. When you select a cable type then click on the devices you choose to connect and select the ports to plug the cables into. 

     To access the command line terminal on a PC select the pc and click on the desktop, from there select the command line icon.


**Lab 2-2 - Observing LAN Activity**

     In this lab, we observed network traffic using Wireshark. After running a ping command I was able to filter for IMCP traffic and record what happened. 


**Lab 3-1 - ARP Observation**

     To dump your arp cache in linux use the command ip -s -s neigh flush. To dump the arp cache in windows use the command arp -a.


**LAB 3-2 - Exploring Broadcast Domains**

     This lab was very similar to lab 2-2. I used Wireshark to observe network activity when pinging the Google DNS server.
