# Network-Security-Groups-NSGs-and-Inspecting-Traffic-Between-Azure-Virtual-Machines-with-Wireshark

In this tutorial, we observe various network traffic to and from Azure Virtual Machines with Wireshark as well as experiment with Network Security Groups. 



Environments and Technologies Used

Microsoft Azure (Virtual Machines)
Remote Desktop
Various Command-Line Tools
Various Network Protocols (SSH, RDH, DNS, HTTP/S, ICMP)
Wireshark (Protocol Analyzer)
Operating Systems Used 

Windows 10 (21H2)
Ubuntu Server 20.04
Actions and Observations



Welcome to my tutorial on Network Security Groups and Inspecting Network Protocols. First you will need to create two VMs on Azure. One machine will be a Linux machine and the other will be a Windows 10 machine. Both will have two cpus and they must be on the same VNET. Once that is done go on the Windows machine and download Wireshark. I will attatch a link to the wireshark download. https://www.wireshark.org/download.htmlOnce installed open Wireshark and filter for ICMP Traffic only. ICMP is a network layer protocol that relays messages concerning network connection issues. Ping uses this protocol, ping tests connectivity between hosts. When we filter wirehsark to only capture ICMP packets and ping the private IP address of our linux machine we can visually see the packets on wireshark. 



<img width="1914" height="662" alt="image" src="https://github.com/user-attachments/assets/f9d04f5b-d6bb-4747-a0ba-ab14ab0fb594" />


We can inspect each individual packet and see the actual data that is being sent in each ping. the picture below demonstrates just that. 



<img width="1558" height="320" alt="image" src="https://github.com/user-attachments/assets/d73e1896-ec3c-4d08-a1af-8b92e0962152" />


In the next portion of the lab we will perpetually ping the Linux machine with the command ping -t. This will continually ping the machine until we decide to stop it, while the Windows machine is pinging the Linux machine we will go to the Linux machine and block inbound ICMP traffic on it's firewall. Once we do that we will stop recieving echo replys from the Linux machine. We will block ICMP by creating a new Network Security Group on the Linux machine that will be set to block ICMP. We can allow the traffic by allowing ICMP on the Linux Network Security Groups page on Azure. 



<img width="1896" height="479" alt="image" src="https://github.com/user-attachments/assets/44fb4014-334b-4047-ba6b-5cfa1f1e55b3" />




<img width="1900" height="421" alt="image" src="https://github.com/user-attachments/assets/07e09ca0-3443-4fa4-a5d5-0f0ae6887f10" />


Next we will use our Windows machine to SSH to the Linux machine. SSH has no GUI it just gives the user access to the machines CLI. We will set the wireshark filter to capture SSH packets only. When we ssh into the Linux machine with the command prompt "ssh labuser@10.0.0.5" we can see that wireshark starts to immediately capture SSH packets.



<img width="1820" height="644" alt="image" src="https://github.com/user-attachments/assets/66b8fe31-a200-4462-9420-32918ffe3aa9" />




Now we will use wireshark to filter for DHCP. DHCP is the Dynamic Host Configuration Protocol this works on ports 67/68. It is used to assign IP addresses to machines. We will request a new ip address with the command "ipconfig /renew". Once we enter the command wireshark will capture DHCP traffic.



<img width="1902" height="470" alt="image" src="https://github.com/user-attachments/assets/cc9a354e-6b4e-456c-9010-83087b479433" />




Time to filter DNS traffic. We will set wireshark to filter DNS traffic. We will initiate DNS traffic by typing in the command "nslookup www.google.com" this command essentially asks our DNS server what is google's IP address.



<img width="1750" height="911" alt="image" src="https://github.com/user-attachments/assets/79ca2c74-c47b-4d26-9d62-2e00e6a982d9" />




Lastly we will filter for RDP traffic. When we enter tcp.port==3389 traffic is spammed non stop because we are using Remote Desktop Protocol to connect to our Virtual Machine. 



<img width="1489" height="620" alt="image" src="https://github.com/user-attachments/assets/b530d12c-d52d-48ca-8a03-416ee41f5393" />
