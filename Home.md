
### Network and Port Scanning Using NMAP.

Use the tool NMAP [Command line only] to perform the below task. Run Wireshark in the background and capture only the necessary packets to showcase for the corresponding question.

### a) Explain the subnet and use the NMAP Command to scan the services for the whole subnet.

A subnet serves as a logical partition within an IP network, enabling the segmentation of a larger network into more manageable sections to fulfill different needs like organization and security. Subnets are characterized by subnet masks, which dictate the range of IP addresses allocated to the subnet (ranging from 0 to 255).

nmap -sV 192.168.150.11/24

This command is used to perform a service version scan on all IP addresses within the specified subnet (192.168.150.0/24), starting from 192.168.150.1 to 192.168.150.254. -sV is the service enumeration flag.

![305602228-8149a313-8075-464d-a390-aecbc2283aee](https://github.com/kishore0804/cyberlab_4/assets/109405629/7e4098ba-39d7-4f32-9d9c-f16f8aba7144)



### b) What is a firewall, and mention its types. Use the NMAP command to detect that a firewall protects the host.

A firewall serves as a network security mechanism, either hardware or software-based, responsible for overseeing and regulating incoming and outgoing network traffic according to predefined security protocols. It establishes a protective barrier between a trusted internal network and potentially hazardous external networks like the internet, thwarting unauthorized access while permitting authorized communication.

### Packet Filtering Firewall: This variety of firewall scrutinizes data packets traversing the network, filtering them based on predetermined parameters such as source and destination IP addresses, port numbers, and protocol types. While packet filtering firewalls are typically swift and effective, they may lack advanced inspection capabilities.

### Proxy Firewall: Functioning as an intermediary between internal clients and external servers, a proxy firewall forwards client requests for internet resources and retrieves responses on their behalf. By operating at the application layer, this firewall type can scrutinize and manage both inbound and outbound traffic.

### Web Application Firewall (WAF): It is specifically to safeguard web applications from a range of cyber threats like SQL injection and cross-site scripting, WAFs function at the application layer of the OSI model. By analyzing HTTP and HTTPS traffic to web servers, they assess web requests and responses, allowing legitimate traffic while blocking or mitigating malicious or suspicious activities.

nmap -sS -p22,80,1024 192.168.150.11

This command instructs Nmap to conduct a TCP SYN scan ("-sS"), which is a stealthy scanning technique. It targets specific ports, namely port 22 (SSH), port 80 (HTTP), and port 1024, on the host with the IP address 192.168.150.11. This command aims to determine whether these ports are open, closed, or filtered, providing insights into the services running on the target system.


### c) Use the NMAP command to scan a network and determine which devices are running.

nmap -sn 192.168.150.11/24

This command utilizes Nmap with the "-sn" option, which stands for "ping scan" or "ping sweep." This command performs a host discovery scan on all IP addresses within the specified subnet (192.168.150.0/24), excluding port scanning. It sends ICMP echo requests to determine which hosts are online and responsive on the network.



### d) What are vertical and horizontal scanning?

Vertical scanning, alternatively termed service scanning, entails scanning a solitary host to identify all accessible ports and the services active on each port. This method facilitates in-depth scrutiny of the host, encompassing details such as service versions, operating system, and pertinent data.

Horizontal scanning, or port scanning, encompasses scanning numerous hosts to pinpoint a particular open port or series of ports. This technique enables a rapid assessment of the network or hosts potentially harboring a specific service or vulnerability.


### e) Use the NMAP command to scan multiple hosts.

sudo nano /etc/hosts

![image](https://github.com/kishore0804/cyberlab_4/assets/109405629/a34e1c3e-20f7-4725-b5f5-f24fa683551a)

This command is instructing Nmap to scan both the local machine ("localhost") and the host "epoch.thm" for open ports and services. This command aims to identify any accessible services and potentially vulnerable ports on both the local system and the specified remote host "epoch.thm".

![305603164-02a34cb7-85f5-443e-8965-144513c28bae](https://github.com/kishore0804/cyberlab_4/assets/109405629/6b7655e6-59f4-40db-97eb-757703ac2c7c)

### f) Use NMAP commands to export the output in XML format.

nmap epoch.thm -oX xml.txt

This command directs Nmap to perform a scan on the host "epoch.thm" and save the results in XML format to a file named "xml.txt". This XML file will contain detailed information about the scan results, including open ports, services, and any other relevant data discovered during the scan. Similar flags are oG- grepable and oN-normal txt file.

### g) Use the NMAP command to get OS information about a host.

nmap -O 192.168.150.11

This command instructs Nmap to conduct a TCP/IP operating system detection scan on the target host with the IP address 192.168.150.11. This scan attempts to determine the operating system running on the target by analyzing various network characteristics 


![305607373-c2910b32-6636-437c-8b0e-bcc49d0a1f04](https://github.com/kishore0804/cyberlab_4/assets/109405629/d7c1561e-eb59-4ba7-8acd-add3b6811eba)



### h) Explain ping sweeping and Perform ping sweeping using Nmap.

Ping Sweeping is a method of network reconnaissance utilized to ascertain the presence of active and responsive IP addresses within a network.

This technique entails dispatching a sequence of ICMP echo request messages, commonly referred to as pings, to a set of IP addresses, typically in a consecutive manner, in order to discern the accessible and reachable ones.

nmap -sn 192.168.150.11/24

This command instructs Nmap to perform a ping scan ("-sn") on all IP addresses within the specified subnet range (192.168.150.11/24). This scan aims to identify which hosts are online and responsive without conducting port scanning.

