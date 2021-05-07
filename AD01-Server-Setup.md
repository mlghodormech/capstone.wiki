# Active Directory Setup

## Virtual Machine Creation

1) Download Windows Server 2019 ISO from [here](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019)
2) Since VMWare Workstation uses "Easy Install," which can sometimes give some issues, we can use "I will install the operating system later" and click next
3) Set the guest operating system to be "Microsoft Windows" version "Windows Server 2019"  
4) Set the name and location of the VM. For my uses, I named the machine `AD01-CAL`
5) The default settings for the disk capacity is fine.  
6) Customize the hardware, and set the Custom VMNet to be the same as the second port on the pfSense firewall.  
7) Right-click the newly created VM, and click "CD/DVD (SATA)." There, select "Use ISO image file" and set it to be the Windows Server 2019 ISO.  

## Configure Windows Server

1) Boot up the VM, and click any key when it prompts to.  
2) Click "Install"
3) Select "Windows Server 2019 Standard Evaluation (Desktop Experience), and accept the license terms.  
4) Do a custom install and install on the unallocated partition and hit next.  
5) Allow to run through the setup, and create the administrator account and password.  
6) Login as the newly created account.  
7) To make things look and function within the VM a bit better, install VMWare Tools by  right-clicking the start menu and click "Run"  
8) Enter `D:\setup.exe` and run the typical install.  
9) When Server Manager launches, click "Local Server"
10) Click the computer name to rename the computer. I set mine to be "AD01-CAL". Restart to apply settings.  

I personally prefer Google Chrome over Internet Explorer, so I installed that.  

1) Within Server Manager, go to "Local Server"
2) Click "on" next to "IE Enhanced Security Configuration", and set "Administrators" to be off.  
3) Open Internet Explorer, search Google Chrome and download and install it.  

## Configure Active Directory

1) Within Server Manager, click "Manage" and "Add Roles and Features" Follow through the wizard, and install the "Active Directory Domain Services" role. Accept any additional features that it suggests. Restart the destination server automatically if required.  
2) Once complete, close the window. In the top left, there is a flag icon. Click that and click where it says "Promote this server to a domain controller"  
3) Select "Add a new forest" and set the root domain name. For me, I set it to be `cal.local` and click next.  
4) Enter the Directory Services Restore Mode password. This is used in case you lose access. It's best practice to use a different and secure password, typically a long one.  
5) Enter the Directory Services Restore Mode password. This is used in case you lose access. It's best practice to use a different and secure password, typically a long one.  
6) Complete the install wizard and then click "Install." It will likely restart.  
7) Log back in with the Administrator account.  
8) Within Server Manager, click "Tools" and "Active Directory Users and Computers"  
9) Expand the domain, and click "Users"
10) Create two new users, one that will be a general user account, and another that will be an Administrator account. I created `cal` and `cal-adm` and set the passwords for each, and unchecked "User must change password at next logon" since I will be using these accounts.  
11) Double click the admin account, and click the "Member of" tab.  
12) Click add, and type in "Domain Admins" and hit ok. Hit "OK" to close the window and apply the changes.  
13) Log out, and then log back in as the newly created admin account.  

## Setting up DHCP

DHCP is used to automatically assign IPs to devices that join the domain. This makes it a bit easier, so that we don't need to  assign an IP for each device.  

1) Click "Manage" and then "Add roles and features"
2) Click next, and then "Role-based or feature-based installation and click next
3) Select the AD server from the pool.  
4) Click "DHCP Server." Accept anything else it prompts you to install.  
5) We don't need to add any features
6) Click next, and then install.  
7) Once it installs, there should be a notification that says "Complete DHCP configuration" so click that
8) Set the user credentials, and then commit.  
9) Open the DHCP tool from "Tools"
10) Expand the AD server
11) Right click IPv4 and click "New scope"  
12) Name the scope. I named mine "VMs"
13) Set the start and end IP address. I set my info to the below:

```yaml
Start IP Address: 10.0.0.50
End IP Address: 10.0.0.100
Length: 24
Subnet mask: 255.255.255.0
```

14) We don't need any exclusions, so that can be skipped.  
15) Set the lease duration. Since these will be mostly Virtual Machines for me, I am going to set it to 1 day.  
16) Custoimize the settings
17) Set the gateway to the gateway of the network, for me was `10.0.0.1`
18) DNS should already be set, but make sure it is.  
19) We do not have any WINS servers for now, so just apply the scope now and click "Finish"  
