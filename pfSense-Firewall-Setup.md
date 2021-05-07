# pfSense Firewall Setup

## Set up the VM

1) Download the most recent version of pfSense [here](https://www.pfsense.org/download/)
2) In VMWare Workstation, create a new VM.  
3) Select "Typical" for the configuration type and click next
4) For the operating system, select "Installer disc image file (iso):", browse to and select the pfSense ISO and click next.  
5) Name the machine. For my use, I named it `FW01-CAL`. If you would like to change the location, you can do so here as well. Otherwise, click next.  
6) Keep the default disk size, and split the virtual disk into multiple files. Click next.  
7) On the review page, click "Customize Hardware..."  
8) Click the network adapter, and change its connection type to "Bridged"
9) Click add, and then add another network adapter  
10) On that network adapter, change the connection to custom, and select whichever "VMnet" is marked as "Host-only." In my case, it was `VMnet1`
11) Click finish to create and power on the new virtual machine

## Setup the Firewall

1) Allow to boot up, and hit enter to accept the license agreement.  
2) On the menu, click "ok" to install pfSense
3) Continue with the default keymap
4) Install using the "Auto" option
5) Click no when prompted for manual configuration, and then allow it to reboot.  
6) When rebooted, enter `1` to assign interfaces  
7) Do not setup VLANs
8) Set the WAN interface to use `em0` and the LAN interface to use `em1`
9) Once applied, enter `2` to set IPs
10) For my use, the WAN server can stay on dhcp. Enter `2` to change the IP of the LAN server.  
11) Set the IP to what you would like it to be. For the purposes of my project, I set it to be `10.0.0.1` with a 24-bit subnet mask.  
12) Do not set an upstream gateway address, or an IPv6 address.  
13) Do not enable DHCP server on LAN, or revert to HTTP
14) Switch to your AD Server.  
15) Right click on the network icon, and click "Open Network & Internet settings"  
16) Click "Change adapter options"
17) Right click "Ethernet0" and select "Properties"
18) Double click "Internet Protocol Version 4 (TCP /IPv4)"
19) Select "Use the following IP address" and set the IP information. I set mine as below:

```yaml
IP Address: 10.0.0.2
Subnet Mask: 255.255.255.0
Default Gateway: 10.0.0.1
Preferred DNS Server: 10.0.0.1
Alternate DNS Server: 8.8.8.8
```

20) Hit ok on all windows to close out of them.  
21) Open Internet Explorer, and browse to the IP of the firewall. In my case, I went to `https://10.0.0.1`. Bypass any security errors that appear.  
22) Sign in to pfSense. The default username is `admin` and the default password is `pfsense`.  
23) Start the Wizard
24) On screen 2, set the hostname. For mine, I set it to be `FW01-CAL`
25) Set the domain to be what your domain will be set to be. For mine, I set it to be `cal.local`
26) Keep page 3 at defaults.  
27) On Page 4, scroll down to "RFC1918" and uncheck the box.  
28) On page 5, confirm that the IP and subnet mask for the LAN is properly set.  
29) On page 6, change the password to the firewall. This is highly recommended, as keeping at the default means that it is easier for an outside actor to access it.  
30) Reload all settings. Once it completes, you should be able to browse out to the internet.  
