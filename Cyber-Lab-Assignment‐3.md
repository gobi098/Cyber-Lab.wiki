# Network and Port Scanning Using NMAP.

## Use the tool NMAP [Command line only] to perform the below task. Run Wireshark in the background and capture only the necessary packets to showcase for the corresponding question.

### a) Explain the subnet and use the NMAP Command to scan the services for the whole subnet.

A subnet serves as a logical partition within an IP network, enabling the segmentation of a larger network into more manageable sections to fulfill different needs like organization and security. Subnets are characterized by subnet masks, which dictate the range of IP addresses allocated to the subnet (ranging from 0 to 255).

`nmap -sV 192.168.150.11/24`

This command is used to perform a service version scan on all IP addresses within the specified subnet (192.168.150.0/24), starting from 192.168.150.1 to 192.168.150.254. -sV is the service enumeration flag.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/8149a313-8075-464d-a390-aecbc2283aee)

***

### b) What is a firewall, and mention its types. Use the NMAP command to detect that a firewall protects the host.

A firewall serves as a network security mechanism, either hardware or software-based, responsible for overseeing and regulating incoming and outgoing network traffic according to predefined security protocols. It establishes a protective barrier between a trusted internal network and potentially hazardous external networks like the internet, thwarting unauthorized access while permitting authorized communication.

**Packet Filtering Firewall**: This variety of firewall scrutinizes data packets traversing the network, filtering them based on predetermined parameters such as source and destination IP addresses, port numbers, and protocol types. While packet filtering firewalls are typically swift and effective, they may lack advanced inspection capabilities.

**Proxy Firewall**: Functioning as an intermediary between internal clients and external servers, a proxy firewall forwards client requests for internet resources and retrieves responses on their behalf. By operating at the application layer, this firewall type can scrutinize and manage both inbound and outbound traffic.

**Web Application Firewall (WAF)**: It is specifically to safeguard web applications from a range of cyber threats like SQL injection and cross-site scripting, WAFs function at the application layer of the OSI model. By analyzing HTTP and HTTPS traffic to web servers, they assess web requests and responses, allowing legitimate traffic while blocking or mitigating malicious or suspicious activities.

`nmap -sS -p22,80,1024 192.168.150.11`

This command instructs Nmap to conduct a TCP SYN scan ("-sS"), which is a stealthy scanning technique. It targets specific ports, namely port 22 (SSH), port 80 (HTTP), and port 1024, on the host with the IP address 192.168.150.11. This command aims to determine whether these ports are open, closed, or filtered, providing insights into the services running on the target system.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/4a85cd2c-e1fd-41f7-96c8-c0c2671e3627)

***

### c) Use the NMAP command to scan a network and determine which devices are running.

`nmap -sn 192.168.150.11/24`

This command utilizes Nmap with the "-sn" option, which stands for "ping scan" or "ping sweep." This command performs a host discovery scan on all IP addresses within the specified subnet (192.168.150.0/24), excluding port scanning. It sends ICMP echo requests to determine which hosts are online and responsive on the network.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/64285a75-1f32-4168-9e4a-d70a1a7ef677)


***

### d) What are vertical and horizontal scanning?

**Vertical scanning**, alternatively termed service scanning, entails scanning a solitary host to identify all accessible ports and the services active on each port. This method facilitates in-depth scrutiny of the host, encompassing details such as service versions, operating system, and pertinent data.

**Horizontal scanning**, or port scanning, encompasses scanning numerous hosts to pinpoint a particular open port or series of ports. This technique enables a rapid assessment of the network or hosts potentially harboring a specific service or vulnerability.

***

### e) Use the NMAP command to scan multiple hosts.

`sudo nano /etc/hosts`

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/f62460e9-7193-42fa-a7c8-a8d436467d56)

`nmap localhost epoch.thm`

This command is instructing Nmap to scan both the local machine ("localhost") and the host "epoch.thm" for open ports and services. This command aims to identify any accessible services and potentially vulnerable ports on both the local system and the specified remote host "epoch.thm".

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/02a34cb7-85f5-443e-8965-144513c28bae)

***

f) Use NMAP commands to export the output in XML format.

`nmap epoch.thm -oX xml.txt`

This command directs Nmap to perform a scan on the host "epoch.thm" and save the results in XML format to a file named "xml.txt". This XML file will contain detailed information about the scan results, including open ports, services, and any other relevant data discovered during the scan. Similar flags are oG- grepable and oN-normal txt file.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/2458b43e-1d17-4ba5-8bde-054b658023fc)

***

### g) Use the NMAP command to get OS information about a host. 

`nmap -O 192.168.150.11`

This command instructs Nmap to conduct a TCP/IP operating system detection scan on the target host with the IP address 192.168.150.11. This scan attempts to determine the operating system running on the target by analyzing various network characteristics and responses.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/c2910b32-6636-437c-8b0e-bcc49d0a1f04)


***

h) Explain ping sweeping and Perform ping sweeping using Nmap.

Ping Sweeping is a method of network reconnaissance utilized to ascertain the presence of active and responsive IP addresses within a network.

This technique entails dispatching a sequence of ICMP echo request messages, commonly referred to as pings, to a set of IP addresses, typically in a consecutive manner, in order to discern the accessible and reachable ones.

`nmap -sn 192.168.150.11/24`

This command instructs Nmap to perform a ping scan ("-sn") on all IP addresses within the specified subnet range (192.168.150.11/24). This scan aims to identify which hosts are online and responsive without conducting port scanning.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/958138a8-0f81-4639-8ec8-8ed061f5faa3)

***

### 1. What is a web application firewall? How do you use Nmap to detect a WAF? Perform WAF fingerprint detection using NMAP.

A web application firewall (WAF) is to protect web applications from a multitude of attacks, such as SQL injection, cross-site scripting (XSS), and other vulnerabilities inherent to web applications. Positioned at the application layer of the OSI model, WAFs meticulously scrutinize HTTP and HTTPS traffic destined for web servers. They assess both incoming web requests and outgoing responses, effectively filtering out potentially malicious or suspicious traffic while permitting legitimate traffic to traverse Unobstructed.

`nmap --script http-waf-detect 192.168.150.11 -Pn`

This command utilizes Nmap to run the HTTP WAF detection script against the IP address 192.168.150.11, while disabling host discovery ("-Pn"). This script is designed to identify if a web application firewall (WAF) is present on the target system.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/3536f5ee-8fd3-48b8-8617-97d841a7f5ee)

As our target is a vulnerable machine lacking a web application firewall, we have the freedom to execute various types of attacks without encountering any protection measures.

***

### 2. What is EXIF data? Try to find EXIF data of images on a website using NMAP NSE. 

EXIF (Exchangeable Image File Format) data serves as a standardized format for embedding metadata within image files. This metadata offers valuable insights into the characteristics and context of each photo, aiding users in organizing and managing their image files more effectively.

`nmap --script http-exif-spider -p 80 -Pn 192.168.150.11`

This command employs Nmap to execute the HTTP EXIF spider script on port 80 of the IP address 192.168.150.11, while also disabling host discovery ("-Pn"). This script is designed to extract EXIF (Exchangeable Image File Format) metadata from web servers, providing insights into image files accessible via HTTP.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/89a2a243-f54f-4a62-95f0-e5bb4b77989f)

***

### 3. Use NMAP NSE to find all subdomains of the website.

`nmap --script dns-brute.nse amrita.edu`

This command utilizes Nmap to execute the DNS brute-force script against the domain "amrita.edu". This script is designed to perform a brute-force search for subdomains associated with the specified domain by systematically trying various combinations of subdomain names.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/0d15eaa3-636f-4357-8525-e80bfd54e9eb)

***

### 4. Perform a vulnerability scan on the target host using NMAP NSE.

`nmap -sV --script=vuln 192.168.150.11`

This command employs Nmap to conduct a service version scan ("-sV") on the IP address 192.168.150.11 while also running vulnerability detection scripts ("--script=vuln"). This command aims to identify the versions of services running on the target host and also checks for known vulnerabilities associated with those services.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/585837f3-a007-4939-affb-db1c35d9e492)


***
