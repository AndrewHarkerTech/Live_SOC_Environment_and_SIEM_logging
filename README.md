<h3>Live SOC and SIEM Logging/querying<h3>

- - -

<h4>Introduction</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="85%" width="85%" alt="Live SOC Project Visual Map"/>
</p>

<h4>Azure Resource Group and VM</h4>
Using your free Azure account, create a resource group. (This will be where the VM is stored.) Think of this as a virtual folder within the cloud. Then, create a virtual network and add your resource group to this network. Similar to your home router, a virtual network is a cloud "router" for your VM. Next, create your Windows VM inside the resource group. Ultimately, this is going to be the honeypot that we expose to the internet soon! Upon making the VM you will have access to a number of materials inside your Resource Group. A Public IP Address, Network Security Group (firewall), Network Interface (Ethernet port) and Disk will become available. 
<br />
<br />
<p align="center">
<img src="" height="85%" width="85%" alt="VM Firewall Rules"/>
</p>

<h4>Configure the Network Security Group (NSG)</h4>
Open the Network Security Group. Set ALL Inbound traffic to "Allow Any". (WARNING: This is a secure virtual environment. Any traffic that could potentially break into the VM would have access to no personal information. **DO NOT** set your firewall to this setting on your home-lab/personal/company endpoint.) Upon configuring properly, Azure will ask if you are sure, given the implications of network traffic danger, and you will accept.
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="80%" width="80%" alt="Live SOC Project Visual Map"/>
</p>

<h4>Diabling Windows VM Firewall</h4>
Windows, by default, has a host-based firewall called "Windows Defender Firewall". In addition to allowing all traffic to get through the VM's NSG, we also have to disable the host-based firewall that Windows inherently provides. To locate the Windows firewall, type "wf.msc" in the search bar. "wf" is short for Windows Firewall, and ".msc" is a file extension that Microsoft Management Console (MMC) snap-in file 
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="80%" width="80%" alt="Live SOC Project Visual Map"/>
</p>

<h4>Introduction</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="80%" width="80%" alt="Live SOC Project Visual Map"/>
</p>

<h4>Introduction</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="80%" width="80%" alt="Live SOC Project Visual Map"/>
</p>

<h4>Introduction</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="80%" width="80%" alt="Live SOC Project Visual Map"/>
</p>

<h4>Introduction</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="80%" width="80%" alt="Live SOC Project Visual Map"/>
</p>

<h4>Introduction</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="80%" width="80%" alt="Live SOC Project Visual Map"/>
</p>

<h4>Introduction</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="80%" width="80%" alt="Live SOC Project Visual Map"/>
</p>

<h4>Introduction</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img src="https://i.imgur.com/c7ytdeg.png" height="80%" width="80%" alt="Live SOC Project Visual Map"/>
</p>

<h2>Languages Used</h2>
- <b>PowerShell:</b> Extract RDP failed logon logs from Windows Event Viewer 

<h2>Utilities Used</h2>

- <b>ipgeolocation.io:</b> IP Address to Geolocation API

<h2>Attacks from China coming in; Custom logs being output with geodata</h2>

<p align="center">
<img src="https://i.imgur.com/LhDCRz4.jpeg" height="85%" width="85%" alt="Image Analysis Dataflow"/>
</p>

<h2>World map of incoming attacks after 24 hours (built custom logs including geodata)</h2>

<p align="center">
<img src="https://i.imgur.com/krRFrK5.png" height="85%" width="85%" alt="Image Analysis Dataflow"/>
</p>


<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
