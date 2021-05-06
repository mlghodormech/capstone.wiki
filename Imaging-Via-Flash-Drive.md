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

5) The tool will now prompt you to select the language, edition, and architecture you would like to have the Flash Drive install. By default, "Use the recommended options for this PC" will be checked, and that will take the specifictions from your machine, and decide what would work best.  The "Architecture" field relates to what architecture the Central Processing Unit (CPU) is capable of. Depending what version your CPU uses, you will want to select that "Architecture," or else you will have issues while installing. Select the information on this page that you need, and click "Next"

!["Select language, architecture, and edition" Page](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD1.3.png?raw=true)

6) The next page will ask you which media you want to use. If you are making a USB Device, it will need to be at least 8GB and you can select that. If you need to use a DVD to install windows, you can download it as an ISO to then use a tool (such as RUFUS). For this, we will be doing a USB Device.  

!["Choose which media to use" Page](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD1.4.png?raw=true)

7) You will need to have the Flash Drive connected to your machine. Once you do, it should show up in the next page as an option. If it is not big enough, it may not show at all. Click next

!["Select a USB flash drive" Page](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD1.5.png?raw=true)

8) The tool will now download Windows 10 and install it to the flash drive. When it completes, it will say "Your USB Flash drive is ready" and you can click "Finish." The tool will clean itself up, and then end. You can safely eject the flash drive now.  

### Rufus

Rufus is a free and Open Source tool to apply an ISO file to a flash drive or disk. Some may prefer it over the Windows Media Creation Tool, as there are tools to make custom windows ISOs (See[WIM Witch](https://msendpointmgr.com/wim-witch/) or other similar tools). You can download it from [here](https://rufus.ie/en_US/)

1) Download your ISO from your source, such as Microsoft directly or using a tool such as WIM Witch. You can download an ISO using the [Windows Media Creation Tool](https://github.com/mlghodormech/capstone/wiki/Imaging-Via-Flash-Drive#windows-media-creation-tool)
2) Open Rufus on your computer. You will see a screen like the below:

![Rufus Program at launch](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD2.1.png?raw=true)

3) If your flash drive wasn't already selected, you can select it in the first drop down menu. 
4) Since we are installing Windows 10 with an ISO file, we want to keep the "Boot selection" option at "Disk or ISO image (Please select)." To the right of that is a "Select" button. Press that, and browse for the Windows ISO file you previously created.  
5) The display will change a bit to show some new options.  

![Rufus Program after uploading the Windows ISO file](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD2.2.png?raw=true)

6) For "Image option," we will keep it at the default "Standard Windows installation." The other option "Windows To Go" is a version of Windows that is entirely run off a flash drive, and in versions after Windows 10 2004, it is no longer supported. However, if you need to use that for a specific use case, there is some documentation available [here](https://docs.microsoft.com/en-us/windows/deployment/planning/windows-to-go-overview)
7) For "Partition Scheme" and "Target system," what we fill it will depend on what type of system we are planning to install Windows on. The partition scheme of "MBR: or "Master Boot Record" is used for devices that only operate on Basic Input / Output System (BIOS) devices. Devices that support this method are typically a bit older, and is sometimes refered to as "Legacy." GUID Patition Table, or "GPT" is what most newer machines will use, as it has compatiablity for using massive drives as boot devices (while MBR can't go above around 2TB). Select the one that your machines use. 
8) We can safely ignore "Show advanced drive properties," but they are listed below in case you have a need for them.  

![Rufus' Advanced Drive Properties](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD2.3.png?raw=true)

9) Under "Format Options," we can set information for the Flash Drive itself, such as the Name. Mostly everything here can be left at the defaults.  
10) Once all this information is filled out to your needs, and the "Status" shows as "READY," you can click start. It will prompt you to agree that all data on the drive will be deleted.  

![Rufus Confirm Wipe](https://github.com/mlghodormech/capstone/wiki/Screenshots/FD2.4.png?raw=true)

11) Once it is complete, the status will show "READY" with a green background, and you will be safe to eject the drive.  

## Installing Windows

## Software Deployment

## Pros

## Cons
