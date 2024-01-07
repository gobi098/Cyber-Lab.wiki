# Installation and Configuration of System Incident and Event Management Tool(Splunk)

## Usage of SIEM Tool

* Real-time Monitoring and Alerting

* Log and Data Analysis

* Custom Dashboards and Reporting

* Real-Time Visualizations

***

## Components of SIEM Tool

1. Forwarders: Collect Data from various sources and send it to Splunk Indexer

2. Indexers: Store and Index the data for fast search and monitoring purpose

3. Search Head: Interface for users to search, visualize, and analyze data.

4. Splunk Apps/ Add-on: Plugin can be added for specific task.

5. Deployment Server: Manage configurations and updates across multiple Splunk Instances.

***

## Working of Components:

* Forwarders - collect data from sources.

* Indexers - store and index the data.

* Search Heads - provide the interface for users to interact with and analyze the indexed data.

***

## Features:

Search Processing Language (SPL) which allows complex querying and analysis.

Customized dashboards enables creation of customizable visualizations and dashboards.

Machine Learning Toolkit allows predictive analytics and anomaly detection.

Data Ingestion supports various data sources and formats (logs, metrics, etc.).

***

## Advantages:

Real-time Monitoring.

Scalability.

Can add multiple Plug-ins so we can create our own customized dashboards.

Powerful search Capabilities.

***

## Disadvantages:

Licensing costs can be significant for large-scale deployments.

Setting up and maintaining Splunk in a distributed environment can be complex.

Requires significant hardware resources, especially for large deployments.

There should be enough knowledge to work with search queries and other apps so effectively one can resolve the security breaches.

***

## Configuration and Installation

### Splunk Enterprise Edition (Windows)

We need to sign-in and download the Splunk Enterprise version in our windows(server machine)

![Screenshot 2024-01-07 210440](https://github.com/gobi098/Cyber-Lab/assets/43345588/2f2aba59-00ff-4ef5-a183-97c2add7e0f5)

### Splunk Universal Forwarder (Kali Linux)

We need to log-in and download the Splunk Universal Forwarder in our Linux(Host machine)

1.Extract the file.
 
![Screenshot 2024-01-07 210029](https://github.com/gobi098/Cyber-Lab/assets/43345588/90989b1a-b718-4be6-81aa-6778ee5671c5)

2.Start the Splunk.

![Screenshot 2024-01-07 210141](https://github.com/gobi098/Cyber-Lab/assets/43345588/59bd10cd-42fa-468c-b2de-79a301b35423)

3.Add the Forward Server.

![Screenshot 2024-01-07 210159](https://github.com/gobi098/Cyber-Lab/assets/43345588/8abd0f34-627c-49d2-80bd-d8b1f7ecf7fd)

4.Set the deploy poll.

![Screenshot 2024-01-07 210208](https://github.com/gobi098/Cyber-Lab/assets/43345588/17e40248-69ed-47d2-855e-445ffc294bff)

5.Give access to the /var/log files to Splunk.

![Screenshot 2024-01-07 210218](https://github.com/gobi098/Cyber-Lab/assets/43345588/9a3df59a-5e66-4b1b-92d7-9040058ca27b)

6.Restart the Splunk.

![Screenshot 2024-01-07 210245](https://github.com/gobi098/Cyber-Lab/assets/43345588/2856d3d3-adc1-4ce2-b4c7-3e495bfcef73)

7.Check The Status.

![Screenshot 2024-01-07 210259](https://github.com/gobi098/Cyber-Lab/assets/43345588/2e95149b-d978-4f16-845c-e7cde4eff6b4)

***

In Windows Machine if we open Splunk dashboard and navigate to Search & Reporting, we can see the logs. 

If we need to view the entire logs of a system, then enter index="main" in the search section.

Lets do an sample demo to verify whether the logs are updating. We install tree in linux so that it will be updated in log files.

![Screenshot 2024-01-07 210327](https://github.com/gobi098/Cyber-Lab/assets/43345588/8a4d7427-a73c-491e-b6ec-0b2899a6fa48)

Its perfectly updating.

![Screenshot 2024-01-07 210426](https://github.com/gobi098/Cyber-Lab/assets/43345588/70018517-95e8-47a4-82a9-362fb4246aef)

![Screenshot 2024-01-07 210358](https://github.com/gobi098/Cyber-Lab/assets/43345588/51b14d38-89e1-44cd-a57f-d426c4af6a10)

***












