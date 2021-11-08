# Ros Tutorial

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/Screenshot%20(1).png?raw=true)


## 1. Install Wsl

### 1. Check that Your windows is compatible 

you must be running Windows 10.

Open Settings --> System --> About

* For x64 systems: Version 1903 or higher, with Build 18362 or higher.
* For ARM64 systems: Version 2004 or higher, with Build 19041 or higher.

> note: if the version or the build is lower try installing the updates

### 2. Open PowerShell as Administrator

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/PowerShellImage.jpg?raw=true)

### 3. Run This Commands

 ``` dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart ```

``` dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart ```


### 4. Download the Linux kernel update package

* download form this [link](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

* run the file and this should be the output 

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/Linux%20kernel%20update%20package.jpg?raw=true)

> if you get another massage or failure try restarting your pc or updating it


 
 



