# Threat Analysis using XDR - Wazuh
## Installation of WAZUH
### 1.Click import appliance.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/3c31ca0f-380d-4da6-8146-81a7ef77e53e)

### 2.Choose the wazuh.ova file and finish import process.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/3aa298fb-5355-47a9-9cd9-321921b19cce)

### 3.Import finished.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/7787892a-35c3-4e68-a1e3-b34dc83762ca)

### 4.Start the WAZUH. And search for ip addresss.

`ipaddr `

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/bb662d8e-7eda-4bab-9d04-01e59ee676b6)

### 5.Open browser and insert the ip address of wazuh and access the servers webpage.
 
![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/f171b75b-39f6-49f0-81c9-d06d7a2bdc44)

### 6.Enter the credentials.

`Username:admin`
`Password:admin`

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/761c0afa-b617-4576-9068-c6b5f91626a8)

### 7.Open the agents machine, here I am using kali linux. And click add agent.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/560264f6-d620-4e33-9955-dd02a5ca1849)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/640282a5-fde0-418c-83c8-0aef99168ffa)

### 8.Copy the command and run it in kali linux terminal.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/e4f62e17-0876-4249-8f25-5fb5ceaa9b5b)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/e9d2fb55-3103-4dfe-b685-9334709fa93a)

### 9.Start the WAZUH agent.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/b1557140-7b1e-46ef-84de-4b02e7a43a85)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/bef03726-d199-43b1-90aa-27a95fb2e2e4)

Successfully we added an agent to the  wazuh dashboard.

### 10.To get the log files of kali click  Select Agents>Security Events>Events.

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/babc17df-4894-43e3-a3b3-d8f849c2a5a1)

## Configuring and running scans Permalink to this headline

Running vulnerability scans in Wazuh requires enabling the Vulnerability Detector module and setting the configuration for the scan. The Wazuh server has the Vulnerability Detector module disabled by default when you install it, while the Wazuh agent has Syscollector enabled by default. The following steps show how to configure the vulnerability detection components:
Add the following block of settings to your [shared agent configuration file](https://documentation.wazuh.com/current/user-manual/reference/centralized-configuration.html). You can find the file at `/var/ossec/etc/shared/default/agent.conf` on the Wazuh server. You can also configure these options in each agent ossec.conf configuration file:

```
<wodle name="syscollector">
   <disabled>no</disabled>
   <interval>1h</interval>  
   <os>yes</os>
   <packages>yes</packages>
   <hotfixes>yes</hotfixes>
</wodle> 
```

Enable the Vulnerability Detector module in the Wazuh server [configuration file](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/index.html) at `/var/ossec/etc/ossec.conf`. Set the value for the <enabled> tag to yes for the Vulnerability Detector module and every operating system you intend to scan. We have added a sample below:

```
<vulnerability-detector>
   <enabled>yes</enabled>
   <interval>5m</interval>
   <min_full_scan_interval>6h</min_full_scan_interval>
   <run_on_start>yes</run_on_start>

   <!-- Ubuntu OS vulnerabilities -->
   <provider name="canonical">
      <enabled>yes</enabled>
      <os>trusty</os>
      <os>xenial</os>
      <os>bionic</os>
      <os>focal</os>
      <os>jammy</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Debian OS vulnerabilities -->
   <provider name="debian">
      <enabled>yes</enabled>
      <os>buster</os>
      <os>bullseye</os>
      <os>bookworm</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- RedHat OS vulnerabilities -->
   <provider name="redhat">
      <enabled>yes</enabled>
      <os>5</os>
      <os>6</os>
      <os>7</os>
      <os>8</os>
      <os>9</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Amazon Linux OS vulnerabilities -->
   <provider name="alas">
      <enabled>yes</enabled>
      <os>amazon-linux</os>
      <os>amazon-linux-2</os>
      <os>amazon-linux-2023</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- SUSE Linux Enterprise OS vulnerabilities -->
   <provider name="suse">
      <enabled>yes</enabled>
      <os>11-server</os>
      <os>11-desktop</os>
      <os>12-server</os>
      <os>12-desktop</os>
      <os>15-server</os>
      <os>15-desktop</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Arch OS vulnerabilities -->
   <provider name="arch">
      <enabled>yes</enabled>
      <update_interval>1h</update_interval>
   </provider>

   <!-- AlmaLinux OS vulnerabilities -->
   <provider name="almalinux">
      <enabled>yes</enabled>
      <os>8</os>
      <os>9</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Windows OS vulnerabilities -->
   <provider name="msu">
      <enabled>yes</enabled>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Aggregate vulnerabilities -->
   <provider name="nvd">
      <enabled>yes</enabled>
      <update_interval>1h</update_interval>
   </provider>
</vulnerability-detector>
```

### Restart the manager to apply the changes.

`systemctl restart wazuh-manager`

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/2814ec88-7439-4ee1-8276-5d1d055cd1d8)

Try to fetch logs by installing simple application.
 
![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/8abc8cd5-0b98-43d5-855d-15f72754bc99)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/b79a27da-653b-4d36-acb9-9a5750584484)


***


## Detecting vulnerabilities

### For detecting vulnerabilities, we have used both windows and Ubuntu 16 (vulnerable version).

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/3ca71ecb-7a4b-4877-a31f-bb02675dc67c)

![image](https://github.com/gobi098/Cyber-Lab/assets/43345588/dabd23bc-851d-4996-a4c5-895ac3217520)
