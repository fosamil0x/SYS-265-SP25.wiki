# Lab 01 | Network Management
### Work Summary
This lab involved getting the basics of a network monitoring machine up and runnning. At the moment, that meant configuring the firewall to enable SNMP, testing functionality on nmon01-luc, installing an SNMP server on web01, installing an SNMP server on AD01, installing SNMP tools on mgmt01-luc, enabling remote management on ad01-luc, and running a packet capture for more testing. I anticipate that this type of work is only just scratching the surface of network monitoring capabilities. 

### SNMP
The Simple Network Monitor Protocol is a protocol that allows for network monitoring by sending packets containing SNMP Get-Requests. It also allows for status checks and updates about systems in a fully customizable way. This can help us as Sys Admins by telling us when things are going a certain way within our environment (more to come for that in an upcoming group project). 

"In typical uses of [SNMP](https://en.wikipedia.org/wiki/Simple_Network_Management_Protocol), one or more administrative computers called managers have the task of monitoring or managing a group of hosts or devices on a [computer network](https://en.wikipedia.org/wiki/Computer_network). Each managed system executes a software component called an agent that reports information via SNMP to the manager."

### Interesting Topics From This Lab/Lecture

* One thing that I wanted to address in this lab was an issue I had with ssh. At a point, I had to ssh from mgmt01 > ad01 and it failed. I tried to create a firewall rule on ad01 that would allow TCP traffic over port 22, but that also failed. After some light research, I found that Windows Core (the OS on ad01) does not by default have ssh capabilities because it does not have OpenSSH installed. I was able to follow a guide and use the following commands through Powershell to resolve my issue:
     1. `New-NetFirewallRule -DisplayName 'ssh' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22`
     2. `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
     3. `Start-Service sshd`

* Another thing from this lab/lecture that I was caught up on was a community string. This is essentially a password or user ID that allows a device to access stats or management information. The community string acts as a method for authenticating SNMP requests, and any requests that fail are dropped. Something about this that seems faulty is that community strings are sent in plain text, which is incredibly insecure. This has been resolved with SNMPv3, an improved version of the protocol in comparison to the one we used in the lab. SNMPv3 requires a username and password, as well as an encryption key for authentication, which helps with security concerns. 

* The last thing that peaked my interest from this lab/lecture was the concept of the SNMP Trap. Traps are notifications that are sent from an SNMP agent to an SNMP manager. This information is sent without a request because it is a notification/alert that something has gone unexpected. For example, if a machine is running at a very high temperature or has tons of unexpected outbound traffic, an SNMP Trap can be configured to be sent to a management device via port 162/UDP in order to make the situation known. The trap message should contain information about what happened, including what exactly happened, when it happened, and how severe the event is. This can be a crucial piece of a puzzle when considering IR and digital forensics, as it may provide vital clues into what happened and how things went wrong. 