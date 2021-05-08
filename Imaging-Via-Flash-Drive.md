# Background

This is probably the easiest method to deploy Windows on a new device. Anyone can use this with a few free tools, and you don't even need a license to actually install it. There are a few different techniques that I will be going through below. 

## Install Steps

### Windows Media Creation Tool

Windows provides an easy tool to create a flash drive with the Windows 10 Operating system on it. The tool itself can be download [here](https://www.microsoft.com/en-us/software-download/windows10). To use the tool, all you need to do is launch the downloaded file, and follow the steps below:

1) When you first launch, it will say something along the lines of "Getting ready." For this, the tool is basically prepping itself to make sure that it has the permissions and files needed to create the tools.  
2) Once that is done, it will pop up a screen with the Terms of Service (TOS) for the tool, shown below and available as a Rich Text File [here](https://download.microsoft.com/download/C/0/3/C036B882-9F99-4BC9-A4B5-69370C4E17E9/EULA_MCTool_EN-US_6.27.16.rtf). Read through the TOS and click "Accept"

!["Terms and Service" Page](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD1.1.png?raw=true)

3) It will then show "Getting a few things ready" again. 
4) Next, it will show a page that says "What do you want to do?" shown below. Since we are making a flash drive to install Windows 10 on a different PC, we would want to select "Create installation media (USB flash drive, DVD, or ISO file) for another PC and then click "Next"

!["What do you want to do" Page](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD1.2.png?raw=true)

5) The tool will now prompt you to select the language, edition, and architecture you would like to have the Flash Drive install. By default, "Use the recommended options for this PC" will be checked, and that will take the specifications from your machine, and decide what would work best.  The "Architecture" field relates to what architecture the Central Processing Unit (CPU) is capable of. Depending on what version your CPU uses, you will want to select that "Architecture," or else you will have issues while installing. Select the information on this page that you need, and click "Next"

!["Select language, architecture, and edition" Page](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD1.3.png?raw=true)

6) The next page will ask you which media you want to use. If you are making a USB Device, it will need to be at least 8GB and you can select that. If you need to use a DVD to install windows, you can download it as an ISO to then use a tool (such as RUFUS). For this, we will be doing a USB Device.  

!["Choose which media to use" Page](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD1.4.png?raw=true)

7) You will need to have the Flash Drive connected to your machine. Once you do, it should show up in the next page as an option. If it is not big enough, it may not show at all. Click next

!["Select a USB flash drive" Page](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD1.5.png?raw=true)

8) The tool will now download Windows 10 and install it on the flash drive. When it completes, it will say "Your USB Flash drive is ready" and you can click "Finish." The tool will clean itself up and then end. You can safely eject the flash drive now.  

### Rufus

Rufus is a free and Open Source tool to apply an ISO file to a flash drive or disk. Some may prefer it over the Windows Media Creation Tool, as there are tools to make custom windows ISOs (See[WIM Witch](https://msendpointmgr.com/wim-witch/) or other similar tools). You can download it from [here](https://rufus.ie/en_US/)

1) Download your ISO from your source, such as Microsoft directly, or using a tool such as WIM Witch. You can download an ISO using the [Windows Media Creation Tool](https://github.com/mlghodormech/capstone/wiki/Imaging-Via-Flash-Drive#windows-media-creation-tool)
2) Open Rufus on your computer. You will see a screen like the below:

![Rufus Program at launch](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD2.1.png?raw=true)

3) If your flash drive wasn't already selected, you can select it in the first drop-down menu. 
4) Since we are installing Windows 10 with an ISO file, we want to keep the "Boot selection" option at "Disk or ISO image (Please select)." To the right of that is a "Select" button. Press that, and browse for the Windows ISO file you previously created.  
5) The display will change a bit to show some new options.  

![Rufus Program after uploading the Windows ISO file](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD2.2.png?raw=true)

6) For "Image option," we will keep it at the default "Standard Windows installation." The other option "Windows To Go" is a version of Windows that is entirely run off a flash drive, and in versions after Windows 10 2004, it is no longer supported. However, if you need to use that for a specific use case, there is some documentation available [here](https://docs.microsoft.com/en-us/windows/deployment/planning/windows-to-go-overview)
7) For "Partition Scheme" and "Target system," what we fill in will depend on what type of system we are planning to install Windows on. The partition scheme of "MBR: or "Master Boot Record" is used for devices that only operate on Basic Input / Output System (BIOS) devices. Devices that support this method are typically a bit older, and are sometimes referred to as "Legacy." GUID Partition Table or "GPT" is what most newer machines will use, as it has compatibility for using massive drives as boot devices (while MBR can't go above around 2TB). Select the one that your machines use. 
8) We can safely ignore "Show advanced drive properties," but they are listed below in case you have a need for them.  

![Rufus' Advanced Drive Properties](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD2.3.png?raw=true)

9) Under "Format Options," we can set information for the Flash Drive itself, such as the Name. Mostly everything here can be left at the defaults.  
10) Once all this information is filled out to your needs, and the "Status" shows as "READY," you can click start. It will prompt you to agree that all data on the drive will be deleted.  

![Rufus Confirm Wipe](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD2.4.png?raw=true)

11) Once it is complete, the status will show "READY" with a green background, and you will be safe to eject the drive.  

## Installing Windows

Regardless of which method you used to create your Windows Installer flash drive, the install process will be mostly the same.  

I will note, however, that my testing is in a virtual machine, which sometimes is a bit different. I try to include bits that may be different on other devices!  

1) Connect the flash drive to your device with a USB device.  
2) Start to boot the device.  
3) Most devices will have a key to press while it is booting to get into BIOS.  At least on Dell computers, it is F12 or the DEL key, and I have seen others with the ENTER key.  
4) When prompted, go into the BIOS settings. If you are using a UEFI image, you will need to disable something called "Secure Boot." This will allow the device to boot to external USB drives.  

**NOTE: I would suggest turning this back on after the fact, to help avoid possible issues with security later on!**

5) Exit while saving changes if necessary.  
6) You may need to press the same key as before.  Once prompted, select your USB device. Depending on the type of device, it may show in several different ways. If you are using a device that is BIOS-compatible, you will want to select the "Legacy" version of the USB drive, while if the machine is UEFI compatible, you will want to select that option.  
7) It will show some Windows icons and loading screens as it preps to install the OS. Eventually, you will be prompted to select your language and other preferences. By default, everything is set to English and US, but you can change it here. Once that is ready, click next.  
8) Click the "Install Now" button.  
9) You may be prompted to enter an activation key. If you have one, enter it here. If you don't or have a server that manages Windows activation, click "I don't have a product key" to move on.  
10) Depending on the ISO you have, you may be prompted to select a version to install. For this, I am going to do "Windows 10 Pro"
11) Then click "Next" and then accept the license terms.  
12) You will then be prompted to decide which type of installation you want. "Upgrade" is used when you already have an OS and want to switch your versions. "Custom" is when you don't already have an OS, or want to start from scratch. We will be doing custom. 
13) Select the drive you want the OS to be installed to. Once you click next, it will start to install Windows.  
14) After that runs, you will be brought through a process called "Out of Box Experience," or OOBE. You will first be prompted to select your region, so select where you are located and click "Yes."  
15) Then, select the keyboard layout.  
16) If you like to use multiple layouts, you can add one. Otherwise, click "Skip"  
17) If your device does not have an Ethernet cord currently hooked to it, it may ask you to connect to a wifi network.  
18) Select how you would like to set it up. Since we are going to join it to a domain, we are gonna do "Setup for an organization"  
19) If you use a Microsoft account, you can sign in here. If you just use an OnSite Active Directory server, select "Domain join instead" in the lower left-hand corner.  
20) Give the user a name. I set mine to be ADM since this will be the local admin account after we join it to the domain.  
21) Set its password. The best bet is to set it to something secure, but one that you will remember.  
22) Confirm your password, and then answer the security questions.  
23) Read through the privacy settings and determine what you would like to have on or off. Typically, I disable everything.  
24) If you would like to use Cortana, Windows' digital assistant, you can choose to do so here. If not, click "Not now." You will have the option to enable it later if you decide otherwise.  
25) It will go through some loading, and then bring you to your Desktop.  

The OS is installed. However, if this is in a workplace environment, you are not yet joined to the domain.  

1) Click on the Folder icon on the bottom taskbar to open File Explorer.  
2) Right-click "This PC" and select "Properties"
3) You will see some info about the machine, as well as a button for "Rename this PC." However, I suggest scrolling down and selecting "Rename this PC (advanced)" as it will also allow you to join it to the domain all at once.  
4) Click "Change"  
5) Rename the computer if you would like to. Something memorable like {YOURNAME}-{DEVICE} is good, like "CAL-LAPTOP"  
6) Click on the "Domain" radio button under "Member of" and enter it your domain. In my case, this is `cal.local`  
7) It may prompt you to log in with Domain Admin credentials. If you do not have that, you may need to have your IT office do this part.  
8) Click ok, and then you will get a message that you will need to restart the computer. Go ahead and do so, and then you will be joined to the domain and can log in as a domain user.  

## Software Deployment

Now that the Operating System is installed, you may want to install programs that you use. There is a variety of ways to do this, such as going to the source of the application, downloading it, and then running the file and following its install method. Otherwise, in an Enterprise environment, you may want to use something called a "Script" to do so. Scripts are basically a file that has each line represent a step. Each of those steps does something different, like changing the directory, to launching a file. We will use this method below.  

1) Get your scripts from your source. I have some basic examples located in my [Github Repository here.](https://github.com/mlghodormech/capstone/tree/master/Flash%20Drive/Scripts) You will need the program installers for each, or can just use them as an example to make your own. I have all of these scripts on my Network Share, as well as the programs needed, so I am copying those to my machine.  
2) Find the script you want to run, right-click it, and select "Run as administrator"
3) If you run a script that installs programs "Silently" you will not see any specific prompts or windows appear as it installs. If it is not being installed silently, you will be walked through each step of the Install Wizards. Silent installs may be better for installing things in the background or to easily include things like license keys.  

## Pros

* Ease of use for one-off installs
* Not very expensive (just have to pay for the device, flash drive, and licenses.)

## Cons

* Can have security concerns
* Does not automatically join to a domain
* Does not add any specific software
