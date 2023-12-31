
# Information Gathering
## Amass
It is an open-source tool used for network mapping and information gathering.

Used For:
* Subdomain Enumeration.
* Network Mapping.
* Attack Surface Discovery.
* Vulnerability Assessment.
* Threat Intelligence Integration.
* Penetration Testing.
* Bug Bounty Hunting.
* Security Research.
* Incident Response.

`amass enum -d google.com -log debug.txt -v`

amass: This is the command-line tool for Amass.

enum: This is the Amass subcommand used for enumerating subdomains.

-d google.com: Specifies the target domain for which you want to enumerate subdomains. In this case, it's set to google.com.

-log debug.txt: This parameter instructs Amass to log debugging information to a file named debug.txt. The debug log will contain detailed information about Amass's activities, which can be useful for troubleshooting if any issues arise.

-v: This flag stands for "verbose." When used, it makes Amass output more detailed information during its execution. It provides additional insights into the process, which can be helpful for understanding what Amass is doing at each step.

![Screenshot 2023-12-31 120206](https://github.com/gobi098/Cyber-Lab/assets/43345588/8738b3d1-4633-45a9-a63d-f0c2c851486d)

![Screenshot 2023-12-31 120225](https://github.com/gobi098/Cyber-Lab/assets/43345588/ec1165ae-05ed-4705-9e95-e9427828a2f3)

![Screenshot 2023-12-31 120500](https://github.com/gobi098/Cyber-Lab/assets/43345588/f69b4f63-0c2b-4bcd-950b-bb3492cdefea)


***

## NetDiscover

It is a simple tool that allows us to discover active hosts on our network. It works by sending ARP requests and then listening for the responses to identify live hosts.

`sudo netdiscover`

![Screenshot 2023-12-31 184544](https://github.com/gobi098/Cyber-Lab/assets/43345588/f074ec12-1893-47b9-a308-c45ba3bc1da9)

***

## Nmap

nmap (Network Mapper) is a open-source tool for network discovery and security auditing. It's commonly used for port scanning, service version detection, and vulnerability assessment.

`nmap -oN scan_results.txt 192.168.117.244`

![Screenshot 2023-12-31 185349](https://github.com/gobi098/Cyber-Lab/assets/43345588/cba1a59c-934f-44e1-b0fc-947db42e4951)

***

# Vulnerability Analysis 

## Legion

Legion tool is a semi-automated network penetration testing framework. Legion is very easy to operate. 

It has the feature of real-time auto-saving of project results and tasks.

Automatic detection of  CVEs (Common Vulnerabilities and Exposures)

We have installed a vulnerable Virtual machine to test the Legion tool.

![Screenshot 2023-12-31 221047](https://github.com/gobi098/Cyber-Lab/assets/43345588/3260af10-8f0b-47f9-8f59-abc8564f323f)

![Screenshot 2023-12-31 221059](https://github.com/gobi098/Cyber-Lab/assets/43345588/4e8ef2ab-b34b-4333-993e-a8cf412c6325)

***


## NSE(NMap Scripting Engine)

Nmap Scripting Engine (NSE) is a feature of Nmap that allows us to write and execute scripts to automate a variety of tasks during the scanning process.
 
Nmap scripts are written in the Lua programming language and are used for tasks such as service version detection, vulnerability detection, and more.

![Screenshot 2023-12-31 222409](https://github.com/gobi098/Cyber-Lab/assets/43345588/d1127089-dea1-4457-8543-bff37e614905)

![Screenshot 2023-12-31 222421](https://github.com/gobi098/Cyber-Lab/assets/43345588/7726e7e3-92cc-45dc-9ec9-f7ce327395f0)

`sudo nmap -sC`
>  Nmap will conduct a scan that includes the default script scan on the specified target(s). This can be a quick way to gather additional information about the target, including service version detection and potential vulnerabilities.

![Screenshot 2023-12-31 222452](https://github.com/gobi098/Cyber-Lab/assets/43345588/ae8b3bda-d17b-4ca1-9331-65c5f22a38b9)

***

# Web Application Analysis

## Burp Suite


Burp Suite is a cybersecurity tool used for web application security testing. 

It provides various features for assessing the security of web applications, including scanning for vulnerabilities, manipulating and analyzing web traffic.

![Screenshot 2023-12-31 224457](https://github.com/gobi098/Cyber-Lab/assets/43345588/9a151dd0-8226-4a98-b896-e6ecdaa27788)

![Screenshot 2023-12-31 224250](https://github.com/gobi098/Cyber-Lab/assets/43345588/b37b7779-a75c-41b5-b8b1-81bc5c25d39b)

***





