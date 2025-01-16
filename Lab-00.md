# Lab 00 | Routing and Windows
### Work Summary
This lab involved getting the basics of our vCenter environments up and running for SYS 265. This was similar to the first few weeks of SYS 255, but all at once. One major difference is that we have multiple Windows Server VMs now, with one being a Windows Core AD and a Windows 2019 "Management" server. In a more familiar fashion, there is also a pfsense firewall VM and a regular windows workstation VM. 

### Configurations
The current setup is very similar to what the beginning of SYS 255 looked like. We have a LAN network (10.0.5.0/24) that currently has a few Windows Server VMs and a workstation. These devices are all domain joined to firstname.local (luc.local in my case) and it will only grow as the course goes on. I also have a firewall which acts as the default gateway for the LAN. This firewall has both a WAN network adapter and a LAN network adapter. 

### Interesting Topics From This Lab

* One thing that I wanted to look further into was DNS PTR records. These DNS records are specifically for providing a name from an IP address. These are for reverse lookups. The reason that I wanted to learn more about these records is because I had an issue with deliverable 5 of this lab. Specifically, the task was to enumerate all PTR records in Powershell. An issue I had was with the -ZoneName flag of this command. However, after some help from Michael (Thanks Michael), I was able to find that the -ZoneName flag had to be changed from what I used for A records. The command that worked for me was `Get-DnsServerResourceRecord -ZoneName 5.0.10.in-addr.arpa -ComputerName ad01-luc -RRType PTR`. Overall, I learned about PTR records and how they operate.

* Server Core 

* Something else that I learned about from this lab was configuring a new local administrator account on a machine. Similar to my point above, I have seen people doing this at the Leahy Center, but I had not done it myself. Thankfully, the process isn’t too complicated. One hiccup that I did have here was that Windows kept saying that it was unable to find the group “administrator” when I tried to add my new local admin account to the administrator group from the account’s properties page. I was able to get around that by going to the group administrator’s properties page and adding my new local admin account from that window. 


### Lessons Learned
* Be patient and stay focused; there are lots of numbers, strings of text, and areas where I found myself going too quickly or carelessly. This ended up causing some issues, like misconfiguring an IP address in my firewall and spelling commands wrong. Save yourself time and do things right on attempt #1 by being patient.