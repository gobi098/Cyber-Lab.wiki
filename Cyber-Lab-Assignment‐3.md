# LAN based Insider Attack

## ICMP Redirect

ICMP redirect messages serve as notifications from routers to hosts, indicating improved routes for reaching specific destinations. Whenever a router identifies a more efficient path for a packet compared to the current one in use, it dispatches an ICMP redirect message to the source host. This message advises the host to forward subsequent packets directly to the superior next-hop router.

### DNS Spoofing

ICMP redirect DNS spoofing occurs when an adversary transmits fraudulent ICMP redirect messages to the target's system. This fraudulent action prompts the victim's routing table to be altered, directing DNS traffic through the attacker's infrastructure. Consequently, the attacker gains the ability to intercept and alter DNS queries and responses, enabling potential redirection of the victim to harmful websites or the extraction of confidential data.

![ICMPDNS3](https://github.com/gobi098/Cyber-Lab/assets/43345588/9b2af23f-cd27-4b24-a5bf-8982a232b2e2)


![ICMPDNS1](https://github.com/gobi098/Cyber-Lab/assets/43345588/4d5251db-1302-4dfd-b30c-597f3857706b)


![ICMPDNS2](https://github.com/gobi098/Cyber-Lab/assets/43345588/d3b2b275-9858-48c8-95c2-152100a042b3)


![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/c92b2d61-aa9c-4e4d-952b-53a8999966b8)

***

### DOS Attack

An ICMP redirect Denial of Service (DoS) attack involves an adversary flooding a target network or system with forged ICMP redirect messages. These messages are crafted to deceive the victim's devices into updating their routing tables excessively, leading to network congestion or service disruption. By overwhelming the victim's routing infrastructure with false redirection information, legitimate network traffic may be misrouted or dropped, causing a denial of service to legitimate users or services.

![ICMPDNS1](https://github.com/gobi098/Cyber-Lab/assets/43345588/f4c5c4c3-3df6-47ba-a82f-fe325b01970e)

![ICMPDOS2](https://github.com/gobi098/Cyber-Lab/assets/43345588/1eec5a35-d8b0-4e16-9aa4-2cd32f03900a)

***

## ARP Poisoning

ARP poisoning is a cyber attack where an attacker sends false Address Resolution Protocol (ARP) messages over a local area network (LAN). These messages are designed to associate the attacker's MAC address with the IP address of a legitimate device on the network, such as the default gateway or another host. The purpose of ARP poisoning is usually to intercept or modify data packets passing between two networked devices. 

### DNS Spoofing

ARP poisoning DNS spoofing is a cyber attack method wherein an assailant merges Address Resolution Protocol (ARP) poisoning with Domain Name System (DNS) spoofing techniques to tamper with DNS queries and responses within a local network.

![DNS2](https://github.com/gobi098/Cyber-Lab/assets/43345588/7590d22d-4e57-4b12-b713-6ba32cb0b56a)

![DNS3](https://github.com/gobi098/Cyber-Lab/assets/43345588/38306466-99ea-4411-b61a-7a1f546a90e3)

![DNS1](https://github.com/gobi098/Cyber-Lab/assets/43345588/56bd00eb-f76a-4418-98c8-467b9bf19646)

***

### DOS Attack

An ARP poisoning Denial of Service (DoS) attack is a malicious tactic where an attacker floods a network with forged Address Resolution Protocol (ARP) messages. These messages are designed to corrupt the ARP caches of devices within the network, causing confusion and disruption in communication. As a result, legitimate devices may be unable to communicate effectively, leading to network congestion or even complete network downtime.

![DOS1](https://github.com/gobi098/Cyber-Lab/assets/43345588/ed3464e6-ccd0-4fe1-9d90-86400da68392)

![DOS2](https://github.com/gobi098/Cyber-Lab/assets/43345588/2ab966a7-9258-40be-80fd-ee9c3b78e8a7)

***






