# Microsoft Endpoint Configuration Manager Install

## Virtual Machine Creation

1) Download Windows Server 2019 ISO from [here](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019)
2) Since VMWare Workstation uses "Easy Install," which can sometimes give some issues, we can use "I will install the operating system later" and click next
3) Set the guest operating system to be "Microsoft Windows" version "Windows Server 2019"  
4) Set the name and location of the VM. For my uses, I named the machine `SCCM01-CAL`
5) The default settings for the disk capacity are fine. I also added four more drives: One 200GB, and three 40GB drives. These drives will host the databases needed to run the program.  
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
10) Click the computer name to rename the computer. I set mine to be "SCCM01-CAL". Restart to apply settings.  

I personally prefer Google Chrome over Internet Explorer, so I installed that.  

1) Within Server Manager, go to "Local Server"
2) Click "on" next to "IE Enhanced Security Configuration", and set "Administrators" to be off.  
3) Open Internet Explorer, search Google Chrome and download and install it.  

Make sure to set the network settings, and include a static IP! A dynamically assigned IP address may cause issues later while booting from the network.  

## Setting up Drives

The extra drives we set up earlier are not yet functional on the device.  

1) Hit the Windows key, and search "Create and format hard disk partitions"
2) For Disks 1-4, right-click and create a new simple volume.
3) For the information, I set them below:

```yaml

Disk 1
Name: SCCM
Letter: D

Disk 2
Name: SQL DB
Letter: E

Disk 3
Name: SQL Temp DB
Letter: F

Disk 4
Name: SQL Logs
Letter: G
```

## Active Directory Preparation  

### Expanding the Schema

1) On the AD server, open up Active Directory Users and Computers (ADUC) and browse to your administrator user.  
2) Right-click the admin user, then click "Properties." Click the "Member Of Tab"
3) Click "Add" and search for "Schema Admins" and add that to your admin user.  
4) Log out of Windows and then back in.  
5) Mount the MECM ISO to the computer. If you have the ISO, you can just right-click it in Windows and click "Mount" or you can install it to a Flash Drive or CD.  
6) Open up a command prompt, and then browse to the Disk Drive. You can do this by entering `cd -d {LETTER}\` where {LETTER} is the letter of your disk drive.  
7) Enter `.\SMSSETUP\BIN\X64\extadsch.exe` to run a simple program that expands the schema of AD. This basically gives it more classes, attributes,and more, which are what some tools look at to determine settings.  
8) On the AD server, open the Server Manager and click Tools, then click "ADSI Edit"  
9) Expand the folder for your domain, and then find "CN=System"  
10) Right-click that, then select "New > Object"
11) Select the option for "Container." Name it "System Management" and then click next and finish.  
12) Click into "CN=System" and look for "CN=System Management." Right-click it, and select "Properties"
13) Select the "Security tab"
14) Click "Add"
15) Click "Object Types" in the search and make sure that "Computers" is selected.  
16) Search for your server's computer account and then click OK to add it.  
17) Find the machine in the list, and then in permissions, make sure that "Full control" has "Allow" checked.  
18) Click the "Advanced" button.  
19) Find your server account, and then click on it and select "Edit"  
20) In the window that pops up, make sure that "Type" is set to "Allow" and that "Applies to:" is changed to "This object and all descendant objects."  
21) Click OK on all open windows  

## Creating Users and Groups

MECM uses several different accounts in order to run everything it needs. These accounts are not created as part of the install. I didn't end up using all of them in my tests but had created them just in case I needed them.  

```yaml
Account Name: sccmadmin
Type: Domain Admin

Account Name: sccm-sql-service
Type: Domain User

Account Name: sccm-naa
Type: Domain User

Account Name: sccm-client-push
Type: Domain user

Account Name: sccm-sql-reporting
Type: Domain User

Account Name: sccm-domain-join
Type: Domain Admin

Group Name: SCCM-Admins
Members: All above accounts

Group Name: SCCM-SiteServers
Members: SCCM01-CAL server

```

Afterward, open up the local user manager by searching `lusrmgr.msc`. Then, go to "Groups" and open "Administrators." Add both the SCCM-Admins group and the SCCM-SiteServers group as admins. From here, it is best to log out and start using the SCCM admin account

### Firewall Configuration

MECM uses specific ports in order to network boot, run SQL, and more. I found an easy script to do this, included in this [Guide](https://systemcenterdudes.com/complete-sccm-installation-guide-and-configuration/), which was also a fantastic resource when I had issues with the install process. I have also included the script in my [Github repository](https://github.com/mlghodormech/capstone/blob/master/SCCM/FirewallConfig.bat). Once downloaded, you just need to be logged in on the SCCM server as an Administrator, and then right-click the script and select "Run as Administrator."  

### Installing Windows Features

MECM also needs some different Roles in order to manage Windows Update, create images, and more. These can all be installed similarly to how DHCP was installed on AD01, however, a PowerShell script can be a lot easier. I have created one and included it in my [Github Repository](https://github.com/mlghodormech/capstone/blob/master/SCCM/InstallRolesAndFeatures.ps1) that installs all needed features.  

### Installing the Windows ADK

As part of creating images and customizing them, MECM requires that the Windows ADK be installed. You can download it from Microsoft's [website](https://docs.microsoft.com/en-us/windows-hardware/get-started/adk-install). You will also need "Windows PE add-on for the ADK," which is available in the same location.  

1) Run the main ADK installer.  
2) Set the install path. The default path is usually fine.  
3) Feel free to join the Customer Experience Improvement Program (CEIP) if you would like. I did not choose to do so since this was a testing server.  
4) Accept the license terms.  
5) Select "Deployment Tools" and "User State Migration Tool (USMT)" and click install.  
6) After that is installed, install the Windows Preinstallation Environment (Windows PE) using the Windows PE installer.  

After all of that, make sure that the server has had all Windows Updates run and installed. 

### Create a share

MECM requires that programs and things it accesses be on a UNC network path.  This can be created really on either machine, but just to keep it organized, I kept it on the SCCM01 server.  

1) On the SCCM01 machine, log in as an admin user.
2) Create a folder somewhere on the machine that will be shared, and named something like "SHARE" or along those lines. Note that some of this may end up being accessible by general users, so try to only include things that are safe to include.  
3) Right-click the created folder, and click "Properties"  
4) Click the "Sharing" tab
5) Click "Advanced Sharing" and accept any UAC Window that comes up
6) Check "Share this folder"  
7) Name the share. Feel free to set the number of simultaneous users, and set comments as needed.  
8) Click the "Permissions" button
9) For my use, I added my `SCCM-Admins` group and gave it full control. The permissions here are up to you, and can you can give "Change" or "Read" permissions to whomever you see fit.  
10) Click "Ok" and then "Ok" again. Note the network path. For me, it was `\\Sccm01-cal\share`
11) Click close.  


## Installing SQL Server

MECM uses SQL Server as a database to manage what files are located where, configuration settings, and more.  

1) Download the installer [here](https://www.microsoft.com/en-us/evalcenter/evaluate-sql-server-2019?filetype=EXE). I used the EXE method as I was installing it on a local server.  
2) Launch the installer
3) Select a custom install
4) Provide the path that you would like the installer to install to. This can be on the C drive.  
5) Once that completes, run "SETUP.EXE" from the folder you had it install to.  
6) Click the "Installation" tab on the right.  
7) Select "New SQL Server stand-alone installation"
8) Let it run its checks, and then continue.
9) On the "Installation Type" page, select "Perform a new installation of SQL Server 2019" 
10) If you have a product key, you can provide it here. Otherwise, you can use "Evaluation" for a trial of the software.  
11) Agree to the license terms.  
12) Check "Use Microsoft Update to check for updates".  
13) For features, select "Database Engine Services." Then, in the bottom section, change everything to be on the D drive we had created earlier. All you need to do is change the "C" to a "D" and it will create the paths. 
14) Select "Default Instance" and it will fill the rest out.  
15) Set all of the services to run using the `sccm-sql-service` account we created earlier. Change all start-up types to be "Automatic"
16) Make sure that `SQL_Latin1_General_CP1_CI_AS` is selected on the Collation tab. 
17) On the next page, set the Authentication mode to be "Windows authentication mode." Click "Add" and add the SCCM-Admins group created earlier. 
18) On the data directories tab, switch the drive letters. The data root and backup directory should be on the D drive in my situation, while the Database is on E and database logs are on F.  
19) On the "TempDB" tab, set the below:

```yaml
Number of files: 1
Initial Size (MB): 15,036
Total initial size (MB): 15036
Autogrowth (MB): 512
Total Autogrowth (MB): 512
Data directories: E:\SQL_database
Initial Size (MB): 7,518
Autogrowth (MB): 512
Log Directory: F:\SQL_Logs
```

20) Click install.  
21) After it is installed, go back into the "SETUP.exe" from before and click on the "Installation" tab.  
22) Select "Install SQL Server Management Tools." It will open your browser and bring you to the SQL Server Management Studio download page.  
23) Download the file, then launch it.  
24) Change the install path to the D drive, then click install.  
25) Back on the Installation tab, select "Install SQL Server Reporting Services" and download it from there.  
26) Click "Install Reporting Services"  
27) If you have a product key, enter it here. Otherwise, choose a free evaluation edition.  
28) Accept the license terms, and keep everything else at the defaults.  
29) Download the most recent Cumulative Update from [here](https://www.microsoft.com/en-us/download/details.aspx?id=100809).  
30) Launch that installer. Keep everything at the defaults, and give it time while it installs. It may need a restart.  

### SPN Configuration

Since we set up SQL Server using our sccm-sql-service account, we need to make sure that AD knows. I created a script to run this with my setups needs, located in my [Github Repository](https://github.com/mlghodormech/capstone/blob/master/SCCM/SPN.bat).  

## SQL and Database Setup

MECM requires at least 8GB of memory, so we will set that in SQL Server.  

1) Open the SQL Server Management Studio
2) Right-click the top node, and click "Properties"
3) Select the memory tab, and set the minimum server memory to be 8192, or 8GB. Then, set the Maximum server memory to around 80% of your total RAM that the server has.  

### Databse Sizing

The size of the database really will depend on how many clients, processors, and RAM that we will be working with. This can be a pain, but luckily, Kent Argerlund has created a [spreadsheet](https://blog.ctglobalservices.com/configuration-manager-sccm/kea/system-center-2012-configuration-manager-sql-recommendations/) that you can use to determine how much space you need. Download the spreadsheet, and in the blue cells, input your information. The other cells will autofill based on that information. For mine, I set for 100 clients, 2 processors, 1 core, and 12GB of RAM.  

### Create the Database

We will need to create the Database that MECM uses. I created a script that will set up the Database for us, located [here](https://github.com/mlghodormech/capstone/blob/master/SCCM/CREATEDB.sql). Edit it to change the database name (mine is currently set to CM_CAL since my name is three letters, which is the size it needs to be), then change the Size and Filegrowth portions to be what the spreadsheet had given you.  Run that in SQL Management Studio, and it should create the database. After, right-click it, and go to its Properties. From there, make sure that the paths are properly set, and change the owner to `sa`.  

Next, we will resize the Temporary DB based on what the spreadsheet returned. Once again, I created a [script to do this](https://github.com/mlghodormech/capstone/blob/master/SCCM/EditTempDB.sql). Once again change the numbers to match the spreadsheet, and then run it. Afterward, go into its Properties and set the owner to `sa`.  

### Network Communications

SQL uses specific ports. We want to make sure those are all set properly.  

1) Open SQL Server Configuration Manager.  
2) Expand "SQL Server Network Configuration" and then "Protocols for MSSQLSERVER"
3) Right-click "TCP/IP" and select "Properties"
4) Make sure that Keep-Alive is enabled, and then set "Listen All" to "No"
5) On the IP Addresses tab, make sure that IP1 has the server's IP set, is active and enabled, and that the TCP port is set to 1433.  
6) For each of the other IPs, including IP all, make sure they are active, but not enabled, with TCP port 1433 set.  
7) Hit the Windows button to open the menu, then search for "Services"
8) Find the SQL Server Service, and then restart it.  

## MECM Install

After SQL Server is set up, we are just about ready to install MECM onto the server. First, open an administrator command prompt, and enter `cd /d {drive-letter}` where {drive-letter} is the letter of the MECM iso file. Then, run `.\SMSSETUP\BIN\X64\prereqchk.exe /AdminUI` to run the Prerequisite Check. It should be completed successfully, but if not, review and correct any errors.  After, reboot the server to make sure that everything is ready to go.  

Now, for the actual install process.  

1) Mount the MECM iso, and run "Splash.hta"
2) Click "Install"
3) Click next, and then on "Getting Started," select "Install a Configuration Manager Primary site" and click next again.  
4) If you have a product key, you can enter it here. Otherwise, you can install an evaluation edition.  
5) Accept the Microsoft Software License Terms and then the Product license terms.  
6) On Preqreuisite Downloads, select a path to download the prerequisite files. You can just do "C:\Temp" and then delete it after the install.  
7) Select the language you want to install in, then what languages you want the Client to support. 
8) On the "Site and Installation Settings" page, fill out the info. The site code will be the three-letter name you set for the Database before. Then, for site name, you can name it whatever you are comfortable with users seeing. The installation folder can be kept at the default.  
9) On the next page, select "Install the primary site as a stand-alone site" If a warning appears, click yes.  
10) Fill out the Database information from before. SQL Server will be the Fully Qualified Domain Name or FQDN of the server, so in my case, `sccm01-cal.cal.local`. The instance name can be blank for default, and then the Database name will be what you set before. Mine was "CM_CAL". Keep Service broker port the same.  
11) Enter paths to where the Data and Log files will be. Might be easier to have them on your SCCMDB drive and SCCMLogs drive.  
12) The SMS Provider can be kept as the default.  
13) Select "Configure the communication method on each site system role." I would not require HTTPS unless you have a Certificate server setup.  
14) On the Site System roles screen, Install both a management point and distribution point to the same server.  
15) Read through the Usage data and click next.  
16) Select "Yes, let's get connected" on the Service Connection Point screen. 
17) Review settings, and then click Next. It will then run the Prerequisite Check. If that succeeds, click "Begin Install."  

After that completes, you may need to restart the server. Otherwise, MECM is now installed!  

## Extracting the WIM file

The ISO includes a WIM file, which basically provides instructions for installing the operating system.  

1) Download your ISO from whichever source you get it from. I am using an Evaluation version of Windows 10 Enterprise, which I got from [here](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-10-enterprise)
2) Mount the ISO to your system. This can be off a flash drive, or just by right-clicking the ISO and clicking "Mount"  
3) In the "sources" folder, look for `boot.wim` and `install.wim`. Copy both to the share created earlier. For organization, it may be best to create a "WIMs" folder, and then a folder in there for what version it is.  
4) Unmount the ISO file, as we won't need it from here.  

## Adding Operating System Images

1) Make sure logged in as the sccmadmin account
2) Open the Configuration Manager Console
3) In the menu in the bottom left, click "Software Library"
4) Expand "Operating Systems" in the menu on the left, then click "Operating System Images"
5) In the toolbar at the top, click "Add Operating System Image"  
6) For "Path," browse to your shared network folder by entering it in the bar at the top (IE, `\\sccm01-cal\SHARE\WIMS\Win 10 Ent`).
7) Select the `install.wim` file and click "Open"
8) If the WIM can contain several versions, and you only want one, check "Extract a specific image index from the specified WIM file" and select the Image Index you would like to use. Otherwise, skip this step.  
9) Select the architecture of the image. This will depend on what hardware you want it to be installed on, mainly the processor. For mine, I selected x64 as that is what I am working with.  
10) Select the language that the image is in, and then click Next.  
11) Select a name for the image. This is fairly up to you, but best practice is likely to include what version of Windows 10 it is.  
12) Add a version if you choose. This is just to track versions if you need to update a WIM or anything like that.  
13) Add any comments about the WIM that you may need, then click next.  
14) It will have you confirm the settings, and then you can click next again. Once it completes, you will see a green checkmark and can click close.  

Now, we will need to distribute the content to our system so that it can be accessed by other devices.  

1) Right-click the image, and click "Distribute content"
2) Click next
3) To specify the content destination, select the drop-down for "Add" and select "Distribution Point." In bigger environments, there may be several distribution points, so you can use a group or a collection in that case.  
4) Find the distribution point that you want to hold the data, and click the box next to it so that it is checked. Then hit OK.  
5) Click next. The settings you are changing will appear to make sure you are changing what you need to change. If they are all good, click next. Once that is complete, you will see a green checkmark and can click close.  
NOTE: You may need to distribute your "Boot images" in much the same way.  

## Setting up PXE Boot

PXE Boot is what MECM will use to Network Boot. You have to enable it in the system in order for it to boot.  

1) Open up the MECM Client
2) In the lower left-hand corner, select "Software Library"
3) Expand "Operating systems" and click "Boot Images"
4) Right-click the boot image of the architecture you use and select properties.  
5) Click the "Data source" tab. Check "Persist content in the client cache," "Enable binary differential replication," and "Deploy this boot image from the PXE-enabled distribution point." If you would like, you can set a custom background on the "Customization" tab.  
6) Now, click the "Administration" tab in the lower left-hand corner.  
7) Expand "Site Configuration" and then click "Servers and Site System Roles"
8) Click your MECM server.  
9) Click the "PXE" tab.  
10) On this page, check everything besides "Enable a PXE responder without Windows Deployment Service".  
11) Set the PXE Password, and allow the server to respond to PXE requests on all network interfaces. We only have one, so that's fine for us, but in other setups, you might want to restrict it to specific interfaces.  

## Creating a Task Sequence

1) On the menu in the bottom left of the Configuration Manager Console, click "Software Library"
2) Expand the "Operating Systems" folder, and select "Task Sequences"  
3) In the top toolbar, select "Create Task Sequence"  
4) Select what type of task sequence you want to create. If this is just your first one to deploy windows to a machine, use "Install an existing image package" and click next.  
5) Name the Task Sequence. It might be best to name it what it is installing, similar to the WIM. For mine, I named it `0 Windows 10 Enterprise EVAL`, with the "0" first so that it is at the top of the list when we go to boot via PXE.  
6) Add a description
7) Add a boot image. This will depend on the architecture of the machine it is intended to be installed on. Click next
8) Browse for the Image Package that you would like to use. If it has multiple versions accessible to it, you can select a specific version to install.  
9) Take a look at the rest of the settings in that section. By default, both options are checked, but you can change them as needed.  
10) If you have a product key, enter the information in
11) The last option on the page is to "Randomly generate the local administrator password and disable the account on all supported platforms (recommended)." I would keep it at this for security reasons, but if you do need to change it, you can do so here. You can also create a local admin account as part of an answer file.  
12) The next page is to configure the network. Set the domain, as well as the OU that you want the computer to be placed in during imaging. I created one called "Employee Machines" and set it to drop the machine there.  
13) Select the account that has permissions to join the domain that we added earlier, and provide its password. Click next.  
14) For "Install the Configuration Manager client", you can keep it at the defaults.  
15) On "Configure state migration," there are quite a few options. These will come into play if you reimage a machine that already has had Windows installed on it. For my use, these would be all new machines, so I unchecked "Capture user settings and files" and "Capture Microsoft Windows settings." For a reimaged machine, I typically will still uncheck those options, and then later use the "User State Migration Tool" to move data. Keeping "Capture network settings" checked will carry over the network, such as the domain, computer name, and OU that the machine was in.  
16) Select if you would want updates to be installed during the imaging process. I did not want to, as I was working with limited bandwidth, so I set "Do not install any software updates"
17) Add any applications you would like to install. These can always be edited later if you need to.  
18) Confirm the settings on the "Summary" page, and then click Next. Once it completes, there will be a green checkmark, and can click close.  
19) Distribute or Deploy the task sequence.  

## Adding Software

Adding Software to install through MECM is pretty straightforward. However, an important note is that MECM requires that software be installed "silently," which means that it has no interaction for the user.  If the program is typically installed with a .MSI file, it will automatically contain flags to do so. If it is a .EXE file, it will depend on the program, and you will need to check their documentation for that.  

1) Open up the MECM Client
2) In the lower left-hand corner, select "Software Library"
3) Expand "Application Management" and click "Applications"  
4) Click "Create Application" in the top right.  
5) If it is using a .MSI file, browse to the file on the UNC share we created earlier.  

For an .MSI file:

1) Select the file and it will just do most of the work!  
2) After importing, you can set the general information, such as the version, name, etc. If you need to install it for the whole system, or just for one user, you can select that in the drop-down.  

For a script or an .EXE file:

1) Select "Manually specify the application information" and click next.  
2) Set the general information like the name, version, etc.  
3) Set the information you want to show to users in Software Center.  
4) Add a deployment type.  
5) Select "Script installer"  
6) Name the program
7) Browse to the location of the EXE or script
8) Set the installation program to be the EXE or script. If it is an EXE, make sure it has the flags for silent installs.  
9) Set a detection method. In some cases, it could be easiest to just have it detect the program in Program Files after install.  

## Installing an OS using MECM

Now that it is all set up, you can now install an OS to a machine using MECM.  

1) Connect power and an Ethernet cord to your device.  
2) Start to boot the device.  
3) Most devices will have a key to press while it is booting to get into BIOS.  At least on Dell computers, it is F12 or the DEL key, and I have seen others with the ENTER key.  
4) Select whichever option has IPv4 and is NOT "Legacy." This will vary based on the equipment. If you do not see it, you may have to go into the BIOS settings and "Enable network stack"
5) When prompted, press the ENTER key.  
6) It will download the boot image and prep the environment.  
7) When prompted, enter the password you set before.  
8) Select the Task Sequence you would like to install.  
9) Let it do its thing!  

## Pros

* Devices can be set up almost completely automatically
* Lots of customization with programs
* Can have multiple different Task Sequences to install for different situations. 

## Cons

* Requires licenses
* Requires some server space for MECM and the SQL Server
* If there is a network issue, may lose access to PXE.  
