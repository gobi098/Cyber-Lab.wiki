## Use the arpspoof tool to perform the following attacks.

### a. Use ARP packets to perform the DNS spoofing attack. Whatever the website the user types, it should navigate to http://testphp.vulnweb.com/login.php as a part of the attack.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/6d76e01e-a6ff-4a63-a9a9-cffe71c5530a)

### As a first step we need to perform scanning of available machines in the network by using the above command.

### Here the victim address is 10.0.2.7 and the default gateway is 10.0.2.1

### In next step we need to perform arp spoofing.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/c1bfbc97-21d2-47d9-a317-7c9bdf3a58ac)

### The function behind this command is that we are conveying to the victim (10.0.2.15) that the MAC address associated with the ip address 10.0.2.1 is mine.

### So after successfully performing this arpspoof when we check the arp table of the victim both default gateway and attacker’s ip will be same.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/057bd8a2-85b9-4267-88b3-3926f4d87574)

### Now when the victim searches for a particular or any website it has to be redirected to the website decided by the attacker.

### We are creating a file called dnsspoof.txt, where we are storing the domain name and corresponding IP address for DNS server to resolve.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/6ba1ede8-141b-407b-8a20-5a41edf30a2a)

### The occurrence of dns spoofing can be found by sniffing the DNS requests made by thevictim using wireshark.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/31e624ee-b0d9-410a-afae-55ceb9e25d12)

### Here when a DNS request is made by the victim, the request is transferred to the attacker instead of the DNS server or local resolver.

### In the above image we can notice that the MAC source address and the MAC destination address are the victim's address and attacker’s address correspondingly. By this we can conclude that rthe DNS is spoofed.

