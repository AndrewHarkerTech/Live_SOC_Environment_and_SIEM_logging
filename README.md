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
<img width="640" height="287" alt="Resource Group Azure" src="https://github.com/user-attachments/assets/686c8976-1219-40b0-99d8-bd63ace4cf83" />
</p>

<h4>Configure the Network Security Group (NSG)</h4>
Open the Network Security Group. Set ALL Inbound traffic to "Allow Any". (WARNING: This is a secure virtual environment. Any traffic that could potentially break into the VM would have access to no personal information. **DO NOT** set your firewall to this setting on your home-lab/personal/company endpoint.) Upon configuring properly, Azure will ask if you are sure, given the implications of network traffic danger, and you will accept.
</b>
<br />
<br />
<p align="center">
<img width="1146" height="365" alt="1)DANGER_NSG_Config" src="https://github.com/user-attachments/assets/bff4538f-11ac-47eb-8092-2686dc645a43" />
</p>

<h4>Diabling Windows VM Firewall</h4>
Windows, by default, has a host-based firewall called "Windows Defender Firewall". In addition to allowing all traffic to get through the VM's NSG, we also have to disable the host-based firewall that Windows inherently provides. To locate the Windows firewall, type "wf.msc" in the search bar. "wf" is short for Windows Firewall, and ".msc" is a file extension that Microsoft Management Console (MMC) snap-in file 
</b>
<br />
<br />
<p align="center">
<img width="1044" height="781" alt="2)Win10_VM_wf msc" src="https://github.com/user-attachments/assets/9c61478d-3c4f-4fef-8b24-61e8c47793fd" />
</p>

<h4>Windows VM Event Viewer</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img width="1440" height="857" alt="3)Win10_VM_EventViewer" src="https://github.com/user-attachments/assets/3d01b961-7479-4a74-a318-930786bc77a3" />
</p>

<h4>Sentinel Data Connector</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img width="1435" height="614" alt="4)Sentinel_Data_Connector" src="https://github.com/user-attachments/assets/c556d433-c59e-4893-8829-f81355afef35" />
</p>

<h4>Log Forwarding and KQL query</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img width="1387" height="594" alt="5)Log_Forwarding_and_KQL" src="https://github.com/user-attachments/assets/49fdca1d-0ca9-45be-a88a-7d4419538611" />
</p>

<h4>Log Streamlining</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img width="1434" height="664" alt="6)Log_Streamlining" src="https://github.com/user-attachments/assets/6a4c89d4-17a8-497d-ba75-967fc0628916" />
</p>

<h4>Sentinel Watchlist Configuration</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img width="1188" height="561" alt="7)Sentinel_Watchlist_Config" src="https://github.com/user-attachments/assets/49d566f4-90a9-47f1-b2ef-3fe4484e13e8" />
</p>

<h4>Single IP Query</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img width="1374" height="585" alt="8)Single_IP_Query" src="https://github.com/user-attachments/assets/ea8d4e78-64eb-41e9-bdd9-c8ee742971bd" />
</p>

<h4>Sentinel Map Workbook Configuration (json)</h4>
In this lab, I set up a basic home SOC in Azure from scratch. Using a free Azure subscription, I discuss creating a virtual machine (VM), opening it to the internet as a honeypot, and forwarding logs to a central repository. Then, I show how to integrate these logs to Microsoft Sentinel to analyze real-world attack data.
</b>
<br />
<br />
<p align="center">
<img width="1648" height="618" alt="9) Sentinel_Map_Workbook_Configuration" src="https://github.com/user-attachments/assets/db836533-077f-4f40-935f-179fa40c1c93" />
</p>

<h2>Languages Used</h2>
- <b>PowerShell:</b> Extract RDP failed logon logs from Windows Event Viewer 

<h2>Utilities Used</h2>

- <b>ipgeolocation.io:</b> IP Address to Geolocation API

<h2>World map of incoming attacks after 24 hours (built custom logs including geodata)</h2>

<p align="center">
<img width="1212" height="483" alt="10)World_Map" src="https://github.com/user-attachments/assets/649dea4d-4d79-42f7-90a6-6d85e19aa8c6" />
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
