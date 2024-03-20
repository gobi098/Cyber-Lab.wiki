## Take metasploitable2 Linux and exploit any 2 existing vulnerabilities

## We need to use two VMs for this lab: the Kali Linux and the Metasploitable2-Linux.

### Setting up the Environment for Metasploit on Kali Linux:

Before we use the Metasploit framework, we need to setup the environment such as starting the database for it in Kali Linux.

Metasploit Framework uses PostgreSQL as its database,

`$ service postgresql start`

We can verify that PostgreSQL is running by executing the following command:

`$ service postgresql status`

Then we need to create and initialize the msf database by executing the following command:

`$ msfdb init`

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/3ef9c796-7979-436a-a19c-1bdccd06ac7b)

### Starting Metasploit Framework:

Launch the Metasploit Console by click on the Metasploit icon or type

`$ msfconsole`

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/2b501489-ff70-4e8d-8377-e02699650e35)

### Identifying the Attacking Target:

![msp1](https://github.com/gobi098/Cyber-Lab/assets/43345588/e0de9140-4b35-4d20-9260-72de7b4fdce0)

IP Address: 192.168.43.11

### Launching Attacks Using Metasploit Framework: Using Vsftpd v2.3.4 Backdoor to Attack

To uncover the vulnerabilities in the metasploit kali or on another os we use nmap.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/00d0c1e5-2f64-4ecd-b54c-372df5d81ff5)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/83baabc0-f49f-48e7-883f-d45c9febe1e6)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/9c0569bd-8293-4546-a42e-46c26ff81fe0)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/83692973-df0b-4c0f-8b8a-b57462b6b0a6)

### Vulnerability 2:

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/a96e8015-4ea0-4db6-ad6b-486deaaa746a)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/f46bcda5-0f89-4a2b-a4f9-a0243b4e2492)

Narrow down the search by entering search samba 

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/b61d0a39-e12f-4067-abb7-7b6dfafefef7)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/ba4e0f30-3b02-46ae-b2af-6ef3be0bc1db)

We got access to the root shell.


***








