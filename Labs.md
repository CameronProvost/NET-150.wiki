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


**Lab 4-1 - Simple Routing Lab (Packet Tracer for Spring 2022)**
     
To set up a gateway address on a workstation in packet tracer click on the workstation and sleet configure. Then click the gateway address box and input the gateway address. 

To set the IP address and subnet mask on different ports on a switch you need to configure the individual switch. Click on the specific port and input the corresponding IP address and subnet mask. 

To enter simulation mode click the simulation button in the bottom right and click the play button to begin the simulation. 

To select different types of packets to view in simulation mode you can select the boxes for specific traffic.


**Lab 4-2 Observing ARP in Packet Tracer**

In this lab, we observed arp tables and traffic on a local area network. 


**Lab 4-3 Simple 2-Network Packet Tracer Lab**

I used simulation mode to show each step of the process when I connected to a server on a different network. 
To save the configuration on a router you need to ensure that after you input the addresses you turn that port on so traffic can flow.


**Lab 5-1 Simple Routing Packet Tracer**

In this lab we were given a preconfigured network in packet tracer. The lab asked us to record the address of all systems in a table. Simulation mode was then used to moniter a packet moving across the network. 


**Lab 6-1 Subnetting Charts**

This was a quiz lab in which we had to assign proper address given cetain subnetting configurations.


**Lab 6-2 Simple Subnetting Packet Tracer**

In this lab we implemented a subnetting scheme into packet tracer and tested connectivity. The scheme was very similar to the one we configured in Lab 6-1.


**Lab 7-1 Simple Subnet Design**

This lab was similar to Lab 6-1 where we had to configure a subnetting table given a network address.


**Lab 7-2 Simple Subnet Design Packet Tracer**

In this lab we used the subnetting table from the prvious lab and implimented it into packet tracer and ensured everything was connected and working properly.  


**Lab 8-1 Tracing Routes**

This was a quiz lab in which we had to examine tracroute commands connecting to different servers. The servers were each in a different part of the world and we were asked to look at the differences between each location.


**Lab 9-1 Packet Tracer Static Routing**

In this lab we used packet tracer to configure static routing between networks. The command R1(config)#ip route Network address 2 SubnetMask Network address 1 was the primary command used to enable connectivity. This command is used to tell the routers where the next op is which connects the network. 

With the staic routing commands I had difficultly at first specifying the correct networks. When I did make a mistake I switch the router off to revert back to the orignial configuration state and tried again. 

**Lab 9-2 Packet Tracer Static Routing 2**

This lab was similar to the last one however we had to create our own network and assign adresses. We also had to configure static routing for edge routers. The command used in Lab 9-1 was used in the lab as well for configuration. 

**Lab 10-1 RIP Lab**

This lab was very similar to Lab 9-1 however RIP was used to configure routes. To do this commands are needed within the terminal of the routers.(See below)

router rip
version 2 
(Then enter the address for all connected networks)
network(enter network here)
network(enter network 2 here)

With Rip routing I didn't have any issuse with the commands. 

**Lab 10-2 RIP Roouting Packet Tracer 2**

In this lab we had to enable RIP in a network we had to assign adresses to. The same commands were used as in Lab 10-1 but with the new network addresses.


**Lab 11-1 VLANs in Packet Tracer**

In this lab we created VLANs on a netwrok packet tracer. To start the VLANs were created on each switch where the name and number had to be specified. Then Specif ports had to be assigned to the different VLANs. The systems on these VLANs must be connected to the corresponding port. The nubmers of the VLANs had to be listed as access ports on the swicth through the config GUI. The GigibitEthernet ports on the switches had to be changed to trunk mode and the new VLANs had to be enabled. Once everything was set up properly the systems on a VLAN were able to ping each other. 

I didn't have any trouble shooting issuses in this lab.

**Lab 11-2**

In this lab we used the same packet tracer file as Lab 11-1 and enabled the router to allow communication between VLANs. 

