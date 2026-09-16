# Preparing the Kingdom!

**Objective:**
* By the end of this lab, you will:
* Verify access to all Virtual Machines (VMs) in the GOAD environment.
* Install and configure Sysmon on all Windows systems to collect logs.
* Install and configure Velociraptor on the Ubuntu VM.
* Deploy the Velociraptor agent on all Windows VMs.

## Part 1: Verify Access to the GOAD Environment

**Log in to the GOAD Environment:**
* Open your web browser and navigate to our lab environment.
  * Use your Champlain College credentials to log in.

<img width="1918" height="1030" alt="image" src="https://github.com/user-attachments/assets/c4bac496-db9f-4478-aa71-60e0a6ec8e59" />

**Verify Access to the Virtual Machines (VMs):**
* Ensure you have access to the following VMs:

**GOAD 5 VMs:**
* These are pre-configured Windows servers that you’ll be using throughout the course.
 *Note their IP addresses and their host names.

<img width="676" height="650" alt="image" src="https://github.com/user-attachments/assets/0d45abe3-89dc-41b4-a071-cb872db810f2" />

**Windows 11 Client:**
 * Verify you can log in using the credentials provided.
  * Creds: user1/Passw0rd!

<img width="1673" height="631" alt="image" src="https://github.com/user-attachments/assets/1bd584a9-4be4-4ddb-8221-2359b9a8d5d1" />

**Kali Linux VM:**
* Login and confirm you can access it.
  * This will serve as your Threat Actor system.
   * Creds: vagrant/forensics

<img width="1684" height="708" alt="image" src="https://github.com/user-attachments/assets/7da6b228-d9aa-4793-a4e6-211f51946c26" />

**Ubuntu VM:**
* Login via SSH or the terminal console.
  * This VM will be used to install Zeek and Velociraptor.
   * Creds: user1/forensics

<img width="1909" height="704" alt="image" src="https://github.com/user-attachments/assets/1a58e16e-8637-4877-b1ec-f4f293593711" />

### Deliverable #1 - Show proof that you have successfully accomplished all of the tasks above.

## Part 2: Install Sysmon and Configure Logging

In this part, you will install Sysmon (System Monitor) on all Windows systems in your environment. Sysmon provides detailed logs of system activity, including process creation, network connections, and file changes. By setting up Sysmon, you’ll gain visibility into system behaviors, which is essential for identifying suspicious activities and conducting forensic analysis. You are required to use Sysmon Config Pusher to simplify the deployment of Sysmon configurations across multiple systems.

**Download Sysmon:**
 * Visit the official Sysinternals page: 
   https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon.
 * Download the Sysmon executable and the Sysmon Configuration file:
      * Use this recommended configuration: [Sysmon Config](https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml)

**Download Sysmon Config Pusher**
Sysmon Config Pusher can be downloaded from here: 
https://github.com/LaresLLC/SysmonConfigPusher/releases


Now, use the URL below to figure out how to install and deploy Sysmon Configurations.
https://www.lares.com/blog/introducing-sysmon-config-pusher/

## Follow These Directions For Part 2

`New-Item -ItemType Directory -Path C:\Sysmon -Force`

`Set-Location C:\Sysmon`

`Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "C:\Sysmon\Sysmon.zip"`

`Expand-Archive -Path "C:\Sysmon\Sysmon.zip" -DestinationPath "C:\Sysmon" -Force`

`Invoke-WebRequest -Uri "https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml" -OutFile "C:\Sysmon\sysmonconfig.xml"`

`Set-Location C:\Sysmon`

`.\Sysmon64.exe -accepteula -i .\sysmonconfig.xml`

`.\Sysmon64.exe -c`

`Get-Service Sysmon*`

`Start-Process notepad.exe`

`ping google.com`

`Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 20 |`
    `Format-Table TimeCreated, Id, Message -Wrap`


For our class we will be using the Sysmon configuration found here:
https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml

**Note: Please make sure you download the configuration file listed; otherwise, you will get different results!**
















