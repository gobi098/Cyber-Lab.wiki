## Use the arpspoof tool to perform the following attacks.

### a. Use ARP packets to perform the DNS spoofing attack. Whatever the website the user types, it should navigate to http://testphp.vulnweb.com/login.php as a part of the attack.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/6d76e01e-a6ff-4a63-a9a9-cffe71c5530a)

As a first step we need to perform scanning of available machines in the network by using the above command.

Here the victim address is 10.0.2.7 and the default gateway is 10.0.2.1

In next step we need to perform arp spoofing.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/c1bfbc97-21d2-47d9-a317-7c9bdf3a58ac)

The function behind this command is that we are conveying to the victim (10.0.2.15) that the MAC address associated with the ip address 10.0.2.1 is mine.

So after successfully performing this arpspoof when we check the arp table of the victim both default gateway and attacker’s ip will be same.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/057bd8a2-85b9-4267-88b3-3926f4d87574)

Now when the victim searches for a particular or any website it has to be redirected to the website decided by the attacker.

We are creating a file called dnsspoof.txt, where we are storing the domain name and corresponding IP address for DNS server to resolve.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/6ba1ede8-141b-407b-8a20-5a41edf30a2a)

The occurrence of dns spoofing can be found by sniffing the DNS requests made by thevictim using wireshark.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/31e624ee-b0d9-410a-afae-55ceb9e25d12)

Here when a DNS request is made by the victim, the request is transferred to the attacker instead of the DNS server or local resolver.

In the above image we can notice that the MAC source address and the MAC destination address are the victim's address and attacker’s address correspondingly. By this we can conclude that rthe DNS is spoofed.


***

### b.Use ICMP Packets to perform only DDOS attacks over the victim.

![1b1](https://github.com/gobi098/Cyber-Lab/assets/43345588/f6b4a3c4-56f2-45af-b4ea-0974279633a4)

![1b2](https://github.com/gobi098/Cyber-Lab/assets/43345588/53e9709b-5e9d-4356-95a7-24a1c7663277)

![1b2png](https://github.com/gobi098/Cyber-Lab/assets/43345588/56b52f97-c3d6-42fe-8696-d75d380b3f8e)


***

## 2. Use Splunk to answer the following questions:

### a. Capture these above attacks using Splunk in an active or passive method.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/025bfb2d-e220-44db-b39f-706520ba617c)

### b. Identify and Analyse the Indicator of Compromise for the attack.

DNS Spoofing:
* A sudden increase in DNS queries directed at specific domains or displaying unusual query patterns could indicate DNS spoofing.
* Instances where legitimate domains fail to resolve or resolve to unexpected IP addresses may signal DNS spoofing.

DOS Attack:
* A significant uptick in incoming network traffic beyond normal levels may be indicative of a DoS attack.
* Look for deviations from typical traffic behavior, such as a high volume of requests originating from a single source.

### c. Explore and create an Alert for similar attacks in the Future.

Setting up alerts involves defining a search query and Configuring actions to be taken when the specified conditions are met.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/b2462ab9-dd7e-461e-b57b-af03fc71c8fb)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/08a8684a-4b71-4fc1-9d6b-6c39afa9c2ab)

Scheduled alerts are set to run on a specific schedule and trigger alert when a specific criteria is met.

Real time alert is similar to scheduled alert but runs continuously in the background.


***

## 3.Use the given PCAP file to analyze and answer the following questions: Decrypt the traffic by cracking the password using appropriate tools and techniques. It is a must to mention briefly your method of cracking the password in the documentation. [HINT: password length – 16, Capital letter – 2, numerals – 6, It is a repetition of the same word as [CyberCyber].

![3a](https://github.com/gobi098/Cyber-Lab/assets/43345588/59abe586-4d7a-46a2-9b58-27e6e9120657)

![3b](https://github.com/gobi098/Cyber-Lab/assets/43345588/6ecfbe45-734b-451c-ab1a-b830c4171153)

![3c](https://github.com/gobi098/Cyber-Lab/assets/43345588/b9e489ab-dbd7-4fe6-9c62-f9f62cea76c8)

![3d](https://github.com/gobi098/Cyber-Lab/assets/43345588/50a85be3-55df-42fe-9a6f-9d0251d660cf)

![3e](https://github.com/gobi098/Cyber-Lab/assets/43345588/4e50d2fd-2c73-494a-a8f9-b5358c0ca8f0)

### b. Analyse the decrypted traffic using tools to identify the malicious/suspicious activity recorded in the WLAN.

![3f](https://github.com/gobi098/Cyber-Lab/assets/43345588/d55f7065-4928-495d-8431-47ecba883a0f)

![3g](https://github.com/gobi098/Cyber-Lab/assets/43345588/8c323916-e219-452b-8c8f-9628636311e3)


***



