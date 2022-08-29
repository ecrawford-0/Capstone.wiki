Below are two ideas for the capstone project:

*** 
### Near Field Communication
**Definition**

Near Field Communication (NFC) refers to data transfer between two devices within close physical proximity to each other. NFC is based on radiofrequency identification (RFID) to send and receive data.

**Overview**

We are interested in studying NFC due to recent events of family members' information being leaked due to vulnerabilities in NFC technology. We want to know how the technology works, how data is transferred, and how it is exploited.

**Description**

Below a list of what we plan on doing with this capstone:
* Research and Investigate NFC/RFID communication and technology 
* Capture data with Wireshark
* Perform Tests 
  * Bob walks by Alice with an RFID skimmer device, can he grab her info?
  * Blaise's wallet is RFID protected, what does this protection look like? Is some data still sent or is all data blocked? IS the data scrambled?
  * Are all RFID protected products created equal? 
* Research Tap-to-Pay, is it more secure than a swipe or an insert?
  * Perform Tests 
    * Test range of tap-to-pay device. Can it be intercepted? 
* Brainstorm ways of how to strengthen NFC Security 



***
### Velociraptor 
**Definition**

Velociraptor is an advanced digital forensics and incident response software. Velociraptor allows someone to monitor a remote host and query information from the Operating System.

**Overview**

Velociraptor is a very powerful tool that can be used by DFIR or SOC to manage client endpoints, pull suspicious files, look for or be alerted to malicious activity, and conduct forensic investigations. Velociraptor utilizes its own custom query language called Velociraptor Query Language (VQL) to query an OS to locate information. Blaise has used Velociraptor extensively for Duane Dunston's System Security class as well as testing it as a new Managed Service asset for the Leahy Center.  With it being a non-industry standard, open-source software with many promising features, it would be interesting to strain its upper limits.

**Description**

The capstone would test Velociraptor's many different features, finds its limitations, and contrast to the industry standard equivalent.

Velociraptor Features:
* VQL Hunting
* Remote Shell
* Virtual Filesystem of remote host
  * This includes being able to edit the registry
* Event Monitoring
* Client Quarantining
* Client Resource Monitoring 

Potential Scope:
* Activity Alerting
  * The Velociraptor Query Language can look for certain activity and send out a server alert 
  * These alerts can be easily ingested to an Elastic or Splunk stack
* Incident Response
  * Use Velociraptor to respond to client machine being attacked
  * Use Velociraptor to conduct after-the-fact investigations of host affected by malware or ransomware


