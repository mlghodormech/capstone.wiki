# Microsoft Azure - InTune

Azure is Microsoft's cloud based version of Active Directory. Since it is cloud based, it can be accessed from anywhere, as long as the user has internet. Part of the Azure suite is InTune, which is their fully cloud equivalant of Microsoft Endpoint Configuration manager. It is fairly similar to MECM, however, has some differences with installing programs. It will handle .MSI files the same way, but .EXEs need to be converted to a specific file type for InTune to be able to handle it. Additonally, InTune offers a service  called "AutoPilot" which allows an administrator to upload "hashes," or information unique to a machine, to Azure. When that device is set up for first time use and hits the Out of Box Experience, it will be customized to the company. Additionally, it can be setup to install specific programs while it does this process. This requrires an Azure infrastructure, which I was not able to set up for this project.  

## Pros

* Accessible anywhere with an internet connection
* Autopilot means laptops can just be shipped to users, without too much work on the IT side.  

## Cons

* Licensing has costs associated  
* Some programs require extra work in order to get installed using InTune.  
* If the user can not connect to the internet on setup, they may not be able to access the device.  
