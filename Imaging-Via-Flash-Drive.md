# Background
This is probably the easiest method to deploy Windows on a new device. Anyone can use this with a few free tools, and you don't even need a license to actually install it. There are a few different techniques that I will be going through below. 
# Steps
## Windows Media Creation Tool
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

8) The tool will now download Windows 10 and install it to the flash drive. When it completes, it will say "Your USB Flash drive is ready" and you can click "Finish." The tool will clean itself up, and then end. 


## RUFUS

# Software Deployment

## Pros
## Cons