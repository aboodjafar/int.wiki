iptables -I INPUT -p tcp -m tcp --dport 80 -j ACCEPT
service iptables save


Ok so I will keep it short. 
You can stop me anytime if you have any questions, I will be glad to answer.
I am working as a Linux system Admin for quite some years now, started with RedHat Enterprise Linux version 6. Lately started working with 7.5 and 7.6 as well. 
Also worked with other Linux distribution like CentOS, OEL and also worked with SUSE Enterprise linux version 11, 12 and 13 and also Debian based Ubuntu operating system version 14, So these are the different Linux distributions I have worked with so far. I worked on Solaris and AIX in the past as well but mostly working on Linux because of its open source capabilities and other companies are actually preferring Linux than other operating systems.
I worked through different phases of projects whether it could be deployment to provision related, where I have to sit with the project managers, gather all the requirements regarding the application environment, to build out the infrastructure from scratch like building out Dev, QA, Test, Staging, production and disaster recovery environment where ever applicable, and once we have the requirements we actually sit with them to get the Visio diagrams done, once the Visio diagrams are depicted based on that we actually get the servers build out and we take care of the core and layer products. Core products actually include backup software, monitoring software, and Antivirus software. Layer products actually include http, apache, apache tomcat, mongodb, mysql databases, php, LAMP stacks and third party vendor based applications.
Once these are installed and configured, we actually work with the application team to get them configured, once that is completed we actually do some IT security scans and find vulnerabilities and based on that we actually do the patching and finally handout the servers to production team. So, I have that kind of deployment and provisioning experience.
Also worked with couple of migration projects like P2V migration using VMware standalone converter. I have done v2v migrations as well, something like AWS management portal for vCenter which is actually used to convert VMware instances to EC2 Instances.
And other migration projects which I did was platform based migrations moving the application from Solaris to Linux and also did data migration project in which I have to move the data from one SAN                    (Storage area network) enclosure to different SAN enclosure and also for this migration we move servers from one data center to different data center and 
Also I am into IT Operations where I use to handle the incident tickets based on the alerts coming from the monitoring software like SCOM or Splunk.
Handeling problem tickets and doing the root cause analysis, applying the break fixes, worked on change tickets, service requests.
So that kind of experience I have.


Why you left you previous job?
I have been at AAA for more than one year now and have learned a lot from working with some amazing people but I feel my role and responsibilities are very limited. In my previous roles I was more into different technologies always learning new things but unfortunately my role is very limited in AAA. To advance my career and continue growing I think I need to move from my comfort zone and learn new things and face new challenges.
Why Cisco?
Based on the research I've done; this company is an industry leader in IT, networking and cybersecurity solutions. When I visited the company’s Web site, I found some impressive information about future projects that has been planned.
•	Cloud-based Collaboration App for Team Based Collaboration
•	Hybrid Solution for Kubernetes on Amazon Web Services
•	IoT Potential with Intent-based Networking

This is the company I've been looking for, a place where my background, experience and skills can be put to use and make things happen."
I think that I can improve a lot my skills working at Cisco by sharing ideas with other talented engineers and solving challenges in a bigger scale. 
Did you worked with customers before?
In all of my previous roles I have been into IT operations working on tickets, be on the call with the customers, working on their cases. I really like to solve issues of the customers it makes me happy and I believe this particular position is also into customer supporting kind of role where I am representing Cisco, so I think it will be a perfect fit for me. And it is my dream to work in Cisco.

Network commands:
1.	VNStat: It is used to monitor network traffic from the console. You can monitor all the network interfaces. You can collect all traffic needed from any configured interface. And with the VNStat output we can generate console graphics.
2.	Ping: ICMP Protocol. Used to check the connectivity between two nodes. And you can also measure the speed and latency time. And you can also set the number of packages to send for monitoring purpose. 
Command: ping –n 3 localhost
3.	Traceroute: We use this tool to know the travelling path of a package through the network. It tells us where the package is going through (like through machines, switches, routers) and check that the network is working properly. 
Command: traceroute –n 4.4.4.4
4.	ROUTE: It shows and manipulate IP routing table. You can add and delete a route and gateways. 
Command to add: route add -net 10.10.10.0/24 gw 192.168.0.1 
Command to delete: route del -net 10.10.10.0/24 gw 192.168.0.1
5.	Arp: This network command is used to change and view the ARP table, which contains the mappings between the IP address and the MAC address. 
Command: arp –a
6.	Curl and wget: These are essential commands to do HTTP, HTTPS or FTP requests to remote servers. It allows you to download files or whole web pages
7.	Netstat: It shows all the TCP and UDP connections and ports which are open on a server, routing table information, gateway etc. To check routing table info use –r. Example: netstat -rnv Command: netstat –tulpn
8.	DIG: Domain information groper. It is used to query DNS related information like A record, CNAME, MX Record etc. It is used to troubleshoot DNS related query. Command: dig www.bankofamerica.com
9.	Whois: It is used to query data domians, to find out who owns the domain.
10.	Ssh: It is used to connect to a remote server. It used port 22.
11.	TCPDump: It is a packets sniffer or package analyzer tool which is used to capture or filter TCP/IP packets that received or transferred over a network on a specific interface. You can dump output to file so then you can analyse it with more powerful sniffers and graphical interfaces such as Wireshark. For Windows, you must use WinDump. Command: tcpdump – i eht0
12.	Ngrep: Typically used to process files generated by tcpdump, wireshark, etc.
13.	NMAP: It is a network scanner. It is used to determine which hosts are alive in a network and to do different ways of scanning.
14.	Netcat: It is used to send or receive information about a connection. For example, a WEB request to a service would be something as simple as: Example: echo -e “GET http://pandorafms.com HTTP/1.0\n\n” | nc pandorafms.com 80
15.	IPtraf: Used to obtain traffic statistics. It is used to analyse real-time traffic passing through an interface.
16.	Difference between TCP and UDP:
Acronym: Transmission control protocol VS User datagram protocol
17.	TCP is connection-oriented Protocol and UDP is connectionless protocol. What it means is TCP does a 3 way handshake (SYN, SYN-ACK, ACK) before making a connection and UDP is connectionless so it doesn’t do a 3 way handshake.
With TCP there is absolute guarantee that the data transferred remains intact and arrives in the same order in which it was sent but in UDP there is no guarantee that the message or packets sent would reach at all.
TCP is suited for applications that require high reliability and transmission time is less critical. UDP is suitable for applications that need fast, efficient transmissions such as in games.
18.	Difference between FTPS and SFTP: They are two completely different protocols.
FTPS is FTP with SSL for security. It uses a control channel and opens new connections for the data transfer. As it uses SSL, it requires a certificate.
SFTP (SSH File Transfer Protocol/Secure File Transfer Protocol) was designed as an extension of SSH to provide file transfer capability, so it usually uses only the SSH port for both data and control.
In most SSH server installations you will have SFTP support, but FTPS would need the additional configuration of a supported FTP server.
19.	How to flush memory cache?
sync; echo 3 > /proc/sys/vm/drop_caches - Free pagecache, dentries and inodes in cache memory
sync; echo 2 > /proc/sys/vm/drop_caches - Free dentries and inodes
sync; echo 1 > /proc/sys/vm/drop_caches - Free pagecache only
19.	What is Swap space? 
Swap space in Linux is used when the amount of physical memory (RAM) is full. If the system needs more memory resources and the RAM is full, inactive pages in memory are moved to the swap space. While swap space can help machines with a small amount of RAM, it should not be considered a replacement for more RAM. Swap space is located on hard drives, which have a slower access time than physical memory.
swapon –s – It shows the swap disks
free – It shows both memory and swap usage
20.	How to clear swap space?
swapoff -a && swapon –a
21.	What is Linux Kernel? 
Every Operating system uses a kernel. Without a kernel you can’t have an operating system. Basically the kernel’s job is to talk to the hardware and software, and to manage the system’s resources as best as possible. It talks to the hardware via the drivers that are included in the kernel. This way, when an application wants to do something (say change the volume setting of the speakers), it can just submit that request to the kernel, and the kernel can use the driver it has for the speakers to actually change the volume. The kernel is highly involved in resource management. It has to make sure that there is enough memory available for an application to run, as well as to place an application in the right location in memory.
22.	What is GUI? 
GUI stands for graphical user interface. It is user-friendly coz it consists of icons and images. Let’s say if you are using an operating system, and you get alert window opens up on any error or for notification which is a type of user interface. 

Advantages:
It provides easiness for non-technical people.
Drag and drop features
User-friendly
Looks nicer than the text interface 
Disadvantages:
Slower than the command line tools
High cost. Nice looking designs are difficult to make and may also cost extra hardware support. Like high-quality games consume a lot of device space and memory
Makes the systems slow coz it consume lot of memory
23.	Three kinds of permissions in Linux? 
So every files or directories in Linux have 3 different permissions which are read, write and execute. And every file or directory has 3 owners. One is for User, one is for group and one is for others. With read permissions you can just read the file and you can check the contents in the directory. With write permissions you can edit the file and make changes. With execute permissions you can run the scripts. You can change the permissions with chmod
24.	Why Linux is considered more secured than other operating systems?
Privileges of accounts: In Windows users by default have access to everything in the system because they are given administrator rights. If the virus will be able to penetrate their system, they can quickly gain access to important parts of the system. On the other hand, in Linux, they have a lower access rights, and even if the virus penetrates it can only access local files and folders, the system will remain safe.
Firewall: We can use Firewall to enhance the security. We can use IPTables in RHEL 6 and in RHEL 7 we can use firewalld. It allows you to create a more secure environment for the execution of any command or access the network.
Better Auditing system: In Linux various file access and system calls can be seen in the log events. So if anyone tries to get in the security of the system files then his security breaches can be reviewed by the administrator. The failed login attempts and other security breaches can also be recorded on the disk which can be viewed by the administrator later.
25.	What is OSI model and what are the 7 layers?
https://searchnetworking.techtarget.com/definition/OSI 
OSI (Open system Interconnection) model. It defines how the applications communicate over a network. The main concept of OSI is that the process of communication between two endpoints in a network can be divided into seven distinct groups.
Physical Layer
Data link layer
Network layer
Transport layer
Session Layer
Presentation Layer
Application Layer
26.	What is DHCP and how does it work? 
DHCP stands for Dynamic Host Configuration Protocol. DHCP server is used to provide unique IP address and automatically configure other network information. For example when you build the server it come up with the DHCP IP which we don’t usually configure. If you want to assign the IP we need to configure it manually and provide the static IP.
27.	What is Firewall? 
A firewall is a network security device that monitors incoming and outgoing network traffic and decides whether to allow or block specific traffic based on a defined set of security rules. A firewall can be hardware, software, or both.
28.	Dynamic and Static IP? 
Dynamic IP: A dynamic IP address is an IP address that is assigned automatically by the system to a device when it is connected to the network. It always changes when the devices or server reboots. 
Static IP: A static IP is a permanently assigned IP address by an ISP to a device connected to a network. Static IP addresses are more reliable when it comes to name resolution. Due to this reason, it is better to use static IP addresses with web servers and FTP servers
29.	What is SNMP?

Simple Network Management Protocol (SNMP) is an application-layer protocol used to manage and monitor network devices. It is used to configure network devices routers, switches, servers, IoT devices, printers, scanners.

Components: 
1)	SNMP Manager: It is a Centralized console to which agents feed information. It will actively request agents to send updates via SNMP at regular intervals
2)	SNMP Agent: This program runs on the hardware or service being monitored, it collects data about various metrics like bandwidth use or disk space.
3)	SNMP-managed devices and resources: These are the nodes or devices on which an agent runs.
4)	Management information base (MIB): This database is a text file (.mib) that describes all objects used by a particular device that can be queried using SNMP. This database must be loaded into the NMS so that it can identify and monitor the status of these properties. It contains all the OID (object identifier) information



Versions:
Version 1: Only requires a plaintext community. The biggest downsides are that it does not support 64 bit counters, only 32 bit counters, and that it has little security.
Version 2: Its key advantage over previous versions is the Inform command. Unlike Traps, which are simply received by a manager, Informs are positively acknowledged with a response message. If a manager does not reply to an Inform, the SNMP agent will resend the Inform.
Other advantages include:
•	improved error handling
•	improved SET commands
Version 3: The most recent iteration of SNMP, version 3, includes security enhancements that authenticate and encrypt SNMP messages as well as protect packets during transit.
SNMP Commands:
Configure Cisco IOS devices (routers/switches):
Check SNMP Agent status: # show snmp
To configure SNMP: # config t – It will say enter configuration commands
To enable traps: # snmp-server enable traps
Configure a read only community: # snmp-server community public ro
Configure read-write community: # snmp-server community private rw
End: # end
After configuring you can do a snmpwalk to test the SNMP configuration
# snmpwalk –v 3 –c public IP ADDRESS
Command: # show running config – to display running configuration 
ASR (Aggregation services Routers 9K) device. I used to login to device to capture packets and analyze the data in wireshark. Wireshark extension: .pcap


Oracle: Select, from queries
Update tables
Alter tables
Delete tables

You did a great job of answering and explaining your project.
I feel I have  A, B, and C and am very interested in pursuing this position. I am available immediately and would certainly accept if offered the position. I was wondering if you had any additional questions or concerns about my fit for the opportunity?

1.	What is the one thing you cannot work without, when working on this role?

2.	Where do you see yourself 5/10yrs from now?
Ans:  Owing to my interest and hard work, I see myself at manager level/executive level, managing important portfolios of this company.
3.	Tell me about yourself?

4.	Tell me about a time where you performed under enormous pressure.
Ans: On my last project my co-worker had family emergency and needed to leave immediately leaving a important project. My project manager handed me the same project and expected to complete within the deadline. I requested and was granted a reduction in my daily work , I dedicated myself to the special project and completed it with the given time. My manager greatly appreciated my work and gave me a pay raise.
5.	Why cisco?

6.	Tell me your ability to work under pressure.
Ans: I keep myself calm and focus on multi-tasking while being patient.
7.	What are your expectation from this job?
Ans: Professional advancement and good future 
8.	Describe your management style 0r how do you manage work?
Ans: I will constantly keep tab of assigned work with my sub- ordinates and seniors, finish the assigned project before deadline.
9.	Are you a team player or like to work individually?
Ans: I having experience working both side in my previous projects. I was a successful team player by co operating with my team members, have work individually also where I was allotted my tasks and successfully completed them.
10.	What are your strengths?
Ans:  I am a quick learner , adapt to change in company culture , strong subject knowledge , great communication skills , great team player.
11.	What are your weakness?
Ans:  
12.	What position do you prefer in a Team on working on a project?
Ans: It doesn’t matter till I learn something new in every project.
13.	Why should we hire you?
Ans:  I am an independent deep thinker, exceptionally organized. I like the vision and mission of the company . If you hire me it will be a great platform to showcase my skills ,Whatever goals I set , I ensure them to complete them within the stipulated time. I believe I will do well in this, I have all relevant skills and experience , I also have the drive , interest , determination to make a real success of this role. I am very good Team player that motivates others to achieve the company’s goal.
14.	What motivates you to do best at your job ?
Ans: Challenge , Achievement  and recognition. I have always felt its important for me personally , company and the clients to provide a positive customer service.
15.	Do you think you are over qualified for this position?
Ans: No, It is not like that, I am sure I am the perfect candidate for this post. 

16.	Tell me about a time when you failed?
I was managing a project for one of our biggest clients in my previous company, and I was so eager to please them that I told them we could finish the project within 2 weeks. I thought this was doable, but it ended up taking 3 weeks and they were not happy. Looking back, I realized I should have been more conservative in my estimate to the client. I realized that a client isn’t going to be upset if you’re clear about the timeline in advance, but they are going to be disappointed if you promise something and then don’t deliver. So I took this experience and used it to become much better at managing expectations of clients during projects I oversee. For example, on the next project with a different client, I told them it’d take 4 weeks and we finished in 3. They were very happy about this.” 

17) Weakness
My greatest weakness is that I sometimes have trouble saying ‘no’ to requests and end up taking on more than I can handle. In the past, this has led me to feeling stressed or burnt out. To help myself improve in this area, I use a project management app so I can visualize how much work I have at any given moment and know whether or not I have the bandwidth to take on more.”


