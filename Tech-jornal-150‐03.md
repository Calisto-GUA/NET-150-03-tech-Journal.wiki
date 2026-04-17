LAB 1.1
we enabled a new VM for windows 10 and we set up Kali, was well we ensured that wireshark was installed on the system.

after we set those up which were really easy we started out lab.

to start it we tested our ip address using ipconfig

the computers are quite slow and in the second half of the lab which I'm doing the google aspect of it timed out so many times

it timed out doing the google part which i think is quite interesting

we found out how to ping other people next to us and we found out how out ping website and our school, its actually really cool

what i found interesting was how the computers communicate with each other in the classroom when we pinged them,

overall I had fun with this lab as it expanded my knowledge about networking and how the computers communicate ajd it built upon the knowledge I already knew previously

-----------------------------------------------------------------------------------------------------------------------------------------------------------
LAB-2.1
This was lab 2-1, in this lab we used a simulation called packet tracer to ping virtual computers via ports.

A command that was used in this lab that I can use in the future is ping (an ip address).

some problems I ran into were inputting the wrong ip and gate info which someone helped me understand as I had not read the directions thoroughly enough and did only pc 0 rather than pc 1 and 0 which was my mistake but not a world ending mistake. as well i was confused on how to deploy the PC's and connect the cables. but i did later figure it out and it was easy once it made sense.

This lab tho overall was quite fun and easy, a part I did find confusing was setting up packet tracer environment for the lab. As a first time user is was a little hard to understand especially since the directions I felt weren't as thorough. Also the images looked a little bit different which did also confuse me but when it all clicked it made so much sense lol

I can use the information from this lab for my future as this type of networking will be really useful in my field.
---------------------------------------------------------------------------------------------------------------------------------------------------------
Lab 2.2

right now in the lab the programs aren't working as much, I currently find the instructions very unclear.

the more difficult part of the process was determining the default ip gateway.

We pinged the default gateway and it gave us the packets and the confusing part was getting there.

in the lab we set up Wireshark and learn how to ping and capture packets of information being sent.

I will definitely use the tools in this lab, mainly the "ping" and the "Ip route show" mainly because when it shows me the normal Ip gateway it is confusing because the screen displays 4 and its difficult to see which is the main one. this way it can help me make that easier on myself. The lab was confusing but I did actually find it quite interesting and that challenges made me learn more and it was kind of a learn as you go process. it also taught us how to go through Wireshark and figure out exactly what we are looking for. which wasn't as clear in the instructions and it obviously didn't help that I had put the wrong Ip address in before;. that's why the command that shows the default gateway i like because that's what really helped me get through the lab

we learned what amac address is and how its linked to a computer, its a unique set of numbers linked to a computers network interface

we also learned how to use wireshark, which is actually pretty easy. you select the network you want and then you can just click the shark button and it starts capturing all the pings. which we enabled using the control pannel.

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 3.1

This lab we used the pinging techniques we used in previous labs

we looked at ARP information and saw what was being transferred from one computer to another. we pinged each others computers to see the traffic that came through for both of them. this was a relatively short lab but I will however use the information learned. mainly for how a computer pings other ones as well its a good tool to see who is on what networks and who is who, so if I'm trying to see what people are sending or from what device they are on its easier too. it also gave me another opportunity to try new things with Wireshark and taught ,me how to clear my ip data cache with commands and find workarounds that will work of others don't.

We then tried to see how we can ping googles servers and see if we can tell them apart from our own to googles, which I found out is very hard unless the pings literally told me what my default port was.

---------------------------------------------------------------------------------------------------------------------------------------------------------

lab 3.2
We continued with pinging each others computers and pining the google address to see what happens with MAC addresses and seeing if they are the same or change

we pinged each other to see i9f there was any difference in the mac address then we pinged each other at the exact same and all it did was swap the source destination for each time like our computers were talking to each other. overall the skills used will be really helpful and the requests for how to get my ip address and identify what computer is what. this lab was really similar to what we worked on in the last lab.

there weren't any problems with the lab since it was quick.

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 4.1 and 4.2

In this lab we have been exploring our ip addresses and how to identifying them and then we learned how to code them in binary, as well how to identify what the levels were of each and what components were the most useful to us. For the second Lab I personally was not mentally or physically Ok which dud lead to me having trouble during it. the main trouble I had ws using the software as for me atleast it isnt as user friendly and is somewhat confusing. a problem I had as well was the virtual connection wasnt exactly connecting because in the lab there are 2 circles and if both are green it has connection. I had the issue of where 1 would connect and the other would stay red. asking the person next to me tho did help my issue which I am thankful for. overall this lab did teach me very well about IP addresses and how they are used and how we can calculate other components using the IP address, altho binary is still a mystery to me lol. 

---------------------------------------------------------------------------------------------------------------------------------------------------------


Lab 5-1

in this lab we ran a simulation in packet tracer where we pinged a computer from another one and aw how it was pinged and how to set the IP addresses for the computers

We had to individually set up the IP addresses for every computer which was a tedious process but it did really teach us some useful information. we had to set up the switches and routers so that we were able to ping the other computer even though we had 5. we only wanted to ping one and that one was across the board from us so not directly next to us. we had multiple to act as like a real world scenario where there wont just be 2 computers and you would have to go look around for that other computers IP. The lab did teach me very useful tips and tricks on IP addresses that I can definitely see myself using in future classes. knowing how to connect systems together is a great tool and a very useful one that I will use through school. Mainly with switches and routers

----------------------------------------------------------------------------------------------------------------------------------------------

Lab 6.1

In this lab we set up packet tracer and we made our own networked based on a model given to us in class. we had to assign everything from scratch for this lab including subnets and IP addresses.
I'd say what was most challenging was if you had an issue with a IP address you had to go back and look for what could have been messed up. altho I did find a command which helped me do that quicker when i only had 2 issues. The tedious part was inputting every individual IP address and subnet mask. it was actually pretty fun tho and exploring on my own did allow me to find things to make it easier for myself. i did discover how to add the ip addresses from the routers for my pcs so i did not have to click on each individual. that information i will carry on with me. it was fun to calculate the ip addresses and subnets and was very useful to use the chart to help aid with the process.

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 7.1

In this lab we used our windows vm to use wireshark to ping and capture packets. the question that was asked of us for this lab is how do we think that the traceroute finds the paths between the netowrks and the source. now I assume that it goes from router to router almost bouncing around until it hits its destination. maybe like a trial and error until it hits the target. which would be the no reply errors until it gets the one that it needs. then when it gets to the destination it can follow the same path and reply to the ping and tracert request.

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 8.1

In this lab we learned how to create static routes which connected networks and computers that weren't connected which allowed us to ping them which was the issue we were trying to solve where they were un-ping-able giving the message "destination unreachable". when configuring you have to first enable the router by using "enable" then go into the terminal by typing "config terminal". you first do the the ip route then your network destination address and then the subnet mask and next hop ip address for the remote network and router. then that should allow you to create a static network and you can test that by seeing if you are able to ping another pc on a different network with a different default gateway address.

This lab was actually really useful and some of the information used I used on the final which was a good pre knowledge thing im not sure the word for it. But knowing this will definitely be easier for future labs if i encounter this issue :)


---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 8.2

In this lab we worked more on static routing and did another version where we needed to ping and create static routes. overall I was able to use knowledge from last class for this lab and I did have to learn a few troubleshooting steps myself to make sure that it all worked. I did have some trouble but I feel that I did gain those valuable troubleshooting steps in exchange for the issues I had.

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 9.1

In this lab we learned how to use RIPv2 in routing protocols. we first though had to make sure that the

To configure RIPv2 on a Cisco router, you first enter global configuration mode and type router rip to enable the RIP routing protocol. Next, you specify version 2 to ensure the router uses RIPv2, which supports subnet masks and multicast updates. Finally, you use the network command followed by each directly connected network address to tell the router which networks to advertise to its neighbors. Once this is configured on all routers, they will automatically share routing information with each other and update their routing tables without any manual static route entries needed.

I did have some issues but that was setting up the lab mainly with some obvious miss inputs for the IP addresses for example. which using show IP route allowed me to easily fix. overall I had very minimal issues with the lab and my computers were all able to ping eachother in the end which was the main part. i was confused when a rip file didnt show up but it just took it a few for it to show up properly.

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 9.2

In this lab we set up OSPFv2 in packet tracer so we could directly connect the networks together

In this lab I set up OSPFv2 on three routers called R1, R2, and R3 so that they could automatically learn about each other's networks instead of having to manually type in static routes. To do this I went into each router and used the router ospf 1 command, then told each router which networks it was directly connected to using network statements with wildcard masks. Once everything was configured the routers were able to find each other and share routing information, which I verified by running show ip ospf neighbor and seeing a FULL state next to each neighbor. I also ran show ip route ospf which showed me all the routes each router learned, and I could see that closer networks had a lower cost while networks that were farther away had a higher cost.

some issues that I encountered were just the typical ones of trying to send a packet and it failing at first but then I tried again and it only needed to fail once to work. and of course knowing me I had a relatively large amount of typos but going back I was able to correct them and continue on smoothly through the lab

---------------------------------------------------------------------------------------------------------------------------------------------------------

lab 10.1


In this lab, I configured a Cisco 3560 Multilayer Switch to route packets between three different subnets by assigning IP addresses to each of its interfaces and using it as the default gateway for all three PCs

To set the IP and subnet mask on the switch, I clicked on it, went to the Config tab, and selected each FastEthernet interface one at a time since every interface needed its own unique IP address and subnet mask. I also had to make sure IP Routing was enabled or else the switch wouldn't route traffic between the different subnets. To observe the packets moving through the network, I clicked the Simulation button in the bottom-right corner of Packet Tracer, which opened up a panel where I could step through each packet one at a time. Since there were way too many protocols showing up by default, I clicked "Show All/None" to clear everything out and then used "Edit Filters" to check only the ICMP box so I could focus on just the ping packets I needed to analyze

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 10.2

In this lab, I built a simple network in Packet Tracer by placing four PCs and a 2950-24 switch into the workspace and assigning each PC its own IP address on the same subnet. Before connecting any cables, I explored how the devices had no IP addresses and empty ARP and MAC address tables since no communication had taken place yet. After connecting each PC to the switch using straight-through Ethernet cables, I was able to successfully ping between all four computers, which caused the switch to learn and store each PC's MAC address in its address table. Overall, this lab helped me understand how switches learn MAC addresses through network traffic and how devices on the same subnet can communicate directly without needing a router

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 10.3
In this lab, I configured a two-network topology in Packet Tracer using a router to connect a laptop on the Foster network to a server on the Skiff network, then analyzed HTTP traffic using Simulation Mode

To use Simulation Mode, I clicked the stopwatch icon in the bottom-right corner of Packet Tracer, which let me step through packets hop-by-hop using the Capture/Forward button and inspect the Layer 2 and Layer 3 details of each packet like MAC addresses and IP addresses

To save a router's configuration so it survives a reboot, I clicked on the router, went to the Config tab, and hit the Save NVRAM button, which writes the running config to memory so nothing is lost when the router is power cycled

One useful tip I picked up is that when a ping fails, it helps to ping the router's interface first before pinging the final destination, since this helps narrow down exactly where the connection is breaking. I also learned to always check that the port status is turned on for each router interface in the Config tab, since Packet Tracer leaves them off by default and this is one of the most common reasons pings fail. Another trick is to use the automatic lightning bolt cable tool instead of manually picking cable types, since Packet Tracer will automatically choose the correct cable and prevent connection errors

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 11.1


In this lab, I configured VLANs across three floor switches in Cisco Packet Tracer, assigned PCs to their correct VLANs, set up trunk links between switches, and verified that PCs on the same VLAN could ping each other while PCs on different VLANs could not.

i learned to create VLANs on a Cisco 2960 switch using the VLAN Database section under the Config tab, where you assign a VLAN number and name like ENG, MKT, or ACT, and I didn't realize at first that adding them to the database doesn't do anything by itself since you still have to assign ports to them separately. Those ports are called access ports, and I configured them on the FastEthernet interfaces where the PCs plug in, setting Fa0/1 to VLAN 10, Fa0/2 to VLAN 20, and Fa0/3 to VLAN 30 on every floor switch, which was tricky because plugging a PC into the wrong port would put it in the wrong VLAN and break the pings. I actually ran into that exact issue with MKT-PC2 and fixing the port assignment was what finally got things working. On top of that I also had to configure trunk ports on the GigabitEthernet interfaces connecting the switches together, which carry traffic from all three VLANs at once, and the 2nd floor switch was the most involved since it connects to both other switches and needed both GigabitEthernet 0/1 and 0/2 set as trunks with VLANs 10, 20, and 30 allowed

---------------------------------------------------------------------------------------------------------------------------------------------------------

11.2 LAB

In this lab, I configured a secure wireless LAN in Packet Tracer using WPA2 encryption and connected three laptops to a web server through a wired router.

I started by setting up the WRT300N wireless router through its GUI, configuring a static WAN IP of 192.168.1.2, enabling DHCP starting at 192.168.0.100 for the wireless clients, and setting WPA2-Personal with AES encryption along with a hidden SSID so the network wouldn't show up in a normal wireless scan. Since the SSID broadcast was disabled, I had to go into each laptop's PC Wireless application, create a new profile called "Wireless Access," manually type in the exact SSID and passphrase, select WPA2-Personal as the security method, and set it to obtain an IP address automatically through DHCP, which assigned each laptop a unique address in the 192.168.0.0 network. After all three laptops were connected wirelessly I configured the wired router by going into its CLI and setting up both FastEthernet interfaces with their correct IP addresses, then added a static route so the router knew to send any traffic destined for the 192.168.0.0 subnet over to the wireless router at 192.168.1.2. I also had to make sure the web server had a static IP of 192.168.30.10 with the correct default gateway pointing back to the wired router, and verified that its HTTP service was turned on so it could actually serve web pages. Finally I tested the full end-to-end connection by opening the web browser on Laptop2 and Laptop3 and successfully loading the web server page at 192.168.30.10, which confirmed that traffic was flowing correctly all the way from the wireless clients through both routers to the server.

---------------------------------------------------------------------------------------------------------------------------------------------------------

Lab 13.1

In this lab, I worked through five different network troubleshooting challenges using Cisco Packet Tracer, practicing how to identify and fix connectivity issues across a variety of network setups. In Challenge 1, I found that Skiff Laptop was missing its default gateway and simply entering 192.168.1.1 fixed the ping between the two laptops. Challenge 2 was straightforward since the red link lights immediately showed me that a router interface was shutdown, and running no shutdown on the CLI brought everything back up. Challenge 3 was the trickiest for me because everything at Layer 3 looked correct, but it turned out the two cables on the router were swapped between the wrong interfaces, which I fixed by deleting and reconnecting them properly. Challenge 4 taught me about static routing since the problem was a missing route on Router3, and I had to manually add it using the ip route command in the CLI to get all the PCs communicating. Finally in Challenge 5 I learned about VLANs for the first time, where Guest Laptop 2 was assigned to the wrong VLAN on the 2nd Floor Switch, and I fixed it by reassigning the port to VLAN 20 using the switchport access vlan 20 command. 

---------------------------------------------------------------------------------------------------------------------------------------------------------