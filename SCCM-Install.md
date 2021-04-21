# Virtual Machine Creation

* Download Windows Server 2019 ISO from [here](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019)
* Since VMWare Workstation uses "Easy Install," which can sometimes give some issues, we can use "I will install the operating system later" and click next
* Set the guest operating system to be "Microsoft Windows" version "Windows Server 2019" 
* Set the name and location of the VM. For my uses, I named the machine `SCCM01-CAL`
* The default settings for the disk capacity is fine. I also added four more drives: One 200gb, and three 40gb drives. These drives will host the databases needed to run the program. 
* Customize the hardware, and set the Custom VMNet to be the same as the second port on the pfSense firewall. 
* Right-click the newly created VM, and click "CD/DVD (SATA)." There, select "Use ISO image file" and set it to be the Windows Server 2019 ISO. 

# Configure Windows Server

* Boot up the VM, and click any key when it prompts to. 
* Click "Install"
* Select "Windows Server 2019 Standard Evaluation (Desktop Experience), and accept the license terms. 
* Do a custom install and install on the unallocated partition and hit next. 
* Allow to run through the setup, and create the administrator account and password. 
* Login as the newly created account. 
* To make things look and function within the VM a bit better, install VMWare Tools by  right-clicking the start menu and click "Run" 
* Enter `D:\setup.exe` and run the typical install. 
* When Server Manager launches, click "Local Server"
* Click the computer name to rename the computer. I set mine to be "AD01-CAL". Restart to apply settings. 

I personally prefer Google Chrome over Internet Explorer, so I installed that. 
* Within Server Manager, go to "Local Server"
* Click "on" next to "IE Enhanced Security Configuration", and set "Administrators" to be off. 
* Open Internet Explorer, search Google Chrome and download and install it. 

## Setting up Drives
The extra drives we setup earlier are not yet functional on the device. 
1) Hit the Windows key, and search "Create and format hard disk partitions"
2) For Disks 1-4, right click and create new simple volume.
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

## Create a share
1) On the SCCM01 machine, login as an admin user.
2) Create a folder somewhere on the machine that will be shared, and named something like "SHARE" or along those lines. Note that some of this may end up being accessible by general users, so try to only include things that are safe to include. 
3) Right click the created folder, and click "Properties" 
4) Click the "Sharing" tab
5) Click "Advanced Sharing" and accept any UAC Window that comes up
6) Check "Share this folder" 
7) Name the share. Feel free to set the number of simultaneous users, and set comments as needed. 
8) Click the "Permissions" button
9) For my use, I added my `SCCM-Admins` group and gave it full control. The permissions here are up to you, and can you can give "Change" or "Read" permissions to whomever you see fit. 
10) Click "Ok" and then "Ok" again. Note the network path. For me, it was `\\Sccm01-cal\share`
11) Click close. 

## Extracting the WIM file
1) Download your ISO from whichever source you get it from. I am using an Evaluation version of Windows 10 Enterprise, which I got from [here](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-10-enterprise)
2) Mount the ISO to your system. This can be off a flash drive, or just by right clicking the ISO and clicking "Mount" 
3) In the "sources" folder, look for `boot.wim` and `install.wim`. Copy both to the share created earlier. For organization, it may be best to create a "WIMs" folder, and then a folder in there for what version it is. 
4) Unmount the ISO file, as we won't need it from here. 

## Adding Operating System Images
1) Make sure logged in as sccmadmin account
2) Open the Configuration Manager Console
3) In the menu in the bottom left, click "Software Library"
4) Expand "Operating Systems" in the menu on the left, then click "Operating System Images"
5) In the toolbar at the top, click "Add Operating System Image" 
6) For "Path," browse to your shared network folder by entering it in the bar at the top (IE, `\\sccm01-cal\SHARE\WIMS\Win 10 Ent`).
7) Select the `install.wim` file and click "Open"
8) If the WIM can contain several versions, and you only want one, check "Extract a specific image index from the specificed WIM file" and select the Image Index you would like to use. Otherwise, skip this step. 
9) Select the architecture of the image. This will depend on what hardware you want it to be installed on, mainly the processor. For mine, I selected x64 as that is what I am working with. 
10) Select the language that the image is in, and then click next. 
11) Select a name for the image. This is fairly up to you, but best practice is likely to include what version of Windows 10 it is. 
12) Add a version if you choose. This is just to track versions if you need to update a WIM or anything like that. 
13) Add any comments about the WIM that you may need, then click next. 
14) It will have you confirm the settings, and then you can click next again. Once it completes, you will see a green checkmark and can click close. 

Now, we will need to distribute the content to our system so that it can be accessed by other devices. 
1) Right click the image, and click "Distribute content"
2) Click next
3) To specify the content destination, select the drop down for "Add" and select "Distribution Point." In bigger enviroments, there may be several distribution points, so you can use a group or a collection in that case. 
4) Find the distribution point that you want to hold the data, and click the box next to it so that it is checked. Then hit OK. 
5) Click next. The settings you are changing will appear to make sure you are changing what you need to change. If they are all good, click next. Once that is complete, you will see a green checkmark and can click close. 
NOTE: You may need to distribute your "Boot images" in much the same way. 

## Creating a Task Sequence
1) On the menu in the bottom left of the Configuration Manager Console, click "Software Library"
2) Expand the "Operating Systems" folder, and select "Task Sequences" 
3) In the top toolbar, select "Create Task Sequence" 
4) Select what type of task sequence you want to create. If this is just your first one to deploy windows to a machine, use "Install an existing image package" and click next. 
5) Name the Task Sequence. It might be best to name it what it is installing, similar to the WIM. For mine, I named it `0 Windows 10 Enterprise EVAL`, with the "0" first so that it as at the top of the list when we go to boot via PXE. 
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
16) Select if you would want updates to be installed during the imaging process. I did not want to, as I was working with a limited bandwidth, so I set "Do not install any software updates"
17) Add any applications you would like to install. These can always be edited later if you need to. 
18) Cofnrim the settings on the "Summary" page, and then click next. Once it completes, there will be a green checkmark and can click close. 
19) Distribute or Deploy the task sequence. 