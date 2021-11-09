

![](https://developer-tech.com/wp-content/uploads/sites/3/2021/10/windows-subsystem-for-linux-wsl-microsoft.png)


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

* download from this [link](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

* run the file and this should be the output 

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/Linux%20kernel%20update%20package.jpg?raw=true)

> if you get another massage or failure try restarting your pc or updating it

### 6. Run This Command 
``` wsl --set-default-version 2 ```

### 6. Install Ubuntu 18.04 from [ Microsoft Store](https://www.microsoft.com/en-eg/p/ubuntu-1804-lts/9n9tngvndl3q?rtc=1#activetab=pivot:overviewtab)
![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/ubuntuStore.jpg?raw=true)

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/ubuntuStore2.jpg?raw=true)

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/ubuntuStore3.jpg?raw=true)

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/ubuntuStore4.jpg?raw=true)

### 7. Lunch the app and choose your Name and Pass 

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/ubuntuName.jpg?raw=true)


## 2. Install Windows New Terminal 

### [Go to this link to install ](https://www.microsoft.com/en-eg/p/windows-terminal/9n0dx20hk701?rtc=1#activetab=pivot:overviewtab)

### Open it and press the Down Arrow button and Choose Ubuntu 18.04 

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/Terminal.jpg?raw=true)

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/Terminal2.jpg?raw=true)



## All Good 👍 

**Now You Have Ubuntu running in your Windows Machine 👍**

[**Go To The Next Step**](https://github.com/technoo0/ROS_Install_Tutorial/wiki/Install-ROS)




 
 



