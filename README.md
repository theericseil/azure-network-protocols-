<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>
This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 11 Pro (21H2)

<h2>High-Level Deployment and Configuration Steps</h2>
Setup Domain Controller in Azure

1. Create a Resource Group

2. Create a Virtual Network and Subnet

3. Create the Domain Controller VM (Windows Server 2022) named “DC-1”

4. After VM is created, set Domain Controller’s NIC Private IP address to be static

5. Log into the VM and disable the Windows Firewall (for testing connectivity)

<img src="Resource Group-01.png" alt="osTicket logo"/>

<img src="Virtual Network-01.png" alt="osTicket logo"/>

<img src="osticket-post12.png" alt="osTicket logo"/>

Setup Client in Azure

1. Create the Client VM (Windows 11 Pro) named “Client-1”

2. Attach it to the same region and Virtual Network as DC-1

3. After VM is created, set Client-1’s DNS settings to DC-1’s Private IP address

4. From the Azure Portal, restart Client-1

5. Login to Client-1
   
7. Attempt to ping DC-1’s private IP address

8. Ensure the ping succeeded

9. From Client-1, open PowerShell and run ipconfig /all

10. The output for the DNS settings should show DC-1’s private IP Address

<img src="Client-DNS1.png" alt="osTicket logo"/>

<img src="Client-1-PI.png" alt="osTicket logo"/>

<img src="DC-1-A.png" alt="osTicket logo"/>

<img src="DC-1-B.png" alt="osTicket logo"/>

<h2>Deployment and Configuration Steps</h2>
Install Active Directory

1. Login to DC-1 and install Active Directory Domain Services

2. Promote as a DC: Setup a new forest as mydomain.com (can be anything, just remember what it is)

3. Restart and then log back into DC-1 as user: mydomain.com\labuser

Create a Domain Admin user within the domain

1. In Active Directory Users and Computers (ADUC), create an Organizational Unit (OU) called “_EMPLOYEES”

2.Create a new OU named “_ADMINS”

3. Create a new employee named “Jane Doe” (same password) with the username of “jane_admin” / Cyberlab123!

4. Add jane_admin to the “Domain Admins” Security Group

5. Log out / close the connection to DC-1 and log back in as “mydomain.com\jane_admin”
   User jane_admin asadmin account

Client Admin Side

1. Login to Client-1 as the original local admin (labuser) and join it to the domain (computer will restart)

2. Login to the Domain Controller and verify Client-1 shows up in ADUC

3. Create a new OU named “_CLIENTS” and drag Client-1 into there


Create a bunch of additional users and attempt to log into client-1 with one of the users

1. Login to DC-1 as jane_admin

2. Open PowerShell_ise as an administrator

3. Create a new File and paste the contents of the script into it

4. Run the script and observe the accounts being created

5. When finished, open ADUC and observe the accounts in the appropriate OU　(_EMPLOYEES)
   attempt to log into Client-1 with one of the accounts (take note of the password in the script)

__

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />
