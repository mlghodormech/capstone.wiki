# Set up the VM
* Download the most recent version of pfSense [here](https://www.pfsense.org/download/)
* In VMWare Workstation, create a new VM. 
* Select "Typical" for the configuration type and click next
* For the operating system, select "Installer disc image file (iso):", browse to and select the pfSense ISO and click next. 
* Name the machine. For my use, I named it `FW01-CAL`. If you would like to change the location, you can do so here as well. Otherwise, click next. 
* Keep the default disk size, and split the virtual disk into multiple files. Click next. 
* On the review page, click "Customize Hardware..." 
* Click the network adapter, and change its connection type to "Bridged"
* Click add, and then add another network adapter 
* On that network adapter, change the connection to custom, and select whichever "VMnet" is marked as "Host-only." In my case, it was `VMnet1`
* Click finish to create and power on the new virtual machine

# Setup the Firewall
* Allow to boot up, and hit enter to accept the license agreement. 
* On the menu, click "ok" to install pfSense
* Continue with the default keymap
* Install using the "Auto" option
* Click no when prompted for manual configuration, and then allow it to reboot. 
* When rebooted, enter `1` to assign interfaces 
* Do not setup VLANs
* Set the WAN interface to use `em0` and the LAN interface to use `em1`
* Once applied, enter `2` to set IPs
* For my use, the WAN server can stay on dhcp. Enter `2` to change the IP of the LAN server. 
* Set the IP to what you would like it to be. For the purposes of my project, I set it to be `10.0.0.1` with a 24-bit subnet mask. 
* Do not set an upstream gateway address, or an IPv6 address. 
* Do not enable DHCP server on LAN, or revert to HTTP
* Switch to your AD Server. 
* Right click on the network icon, and click "Open Network & Internet settings" 
* Click "Change adapter options"
* Right click "Ethernet0" and select "Properties"
* Double click "Internet Protocol Version 4 (TCP /IPv4)"
* Select "Use the following IP address" and set the IP information. I set mine as below:
```yaml
IP Address: 10.0.0.2
Subnet Mask: 255.255.255.0
Default Gateway: 10.0.0.1
Preferred DNS Server: 10.0.0.1
Alternate DNS Server: 8.8.8.8
```
* Hit ok on all windows to close out of them. 
* Open Internet Explorer, and browse to the IP of the firewall. In my case, I went to `https://10.0.0.1`. Bypass any security errors that appear. 
* Sign in to pfSense. The default username is `admin` and the default password is `pfsense`. 
* Start the Wizard
* On screen 2, set the hostname. For mine, I set it to be `FW01-CAL`
* Set the domain to be what your domain will be set to be. For mine, I set it to be `cal.local`
* Keep page 3 at defaults. 
* On Page 4, scroll down to "RFC1918" and uncheck the box. 
* On page 5, confirm that the IP and subnet mask for the LAN is properly set. 
* On page 6, change the password to the firewall. This is highly recommended, as keeping at the default means that it is easier for an outside actor to access it. 
* Reload all settings. Once it completes, you should be able to browse out to the internet. 

