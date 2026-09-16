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

## Follow These Directions For Part 2 for Installing It On The Main Windows VM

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



**1. First Windows VM**

<img width="888" height="607" alt="image" src="https://github.com/user-attachments/assets/0eb2945f-78d1-4037-8989-e62921860f9a" />

<img width="1048" height="637" alt="image" src="https://github.com/user-attachments/assets/a2c8da88-5048-48b0-a0d4-a3e38c69a733" />

**2. Second Windows VM**

<img width="755" height="489" alt="image" src="https://github.com/user-attachments/assets/1f8afc83-b6ad-4722-9b8c-214536babf30" />

<img width="1006" height="499" alt="image" src="https://github.com/user-attachments/assets/585d4e11-b165-45ed-97cb-12807fd79b94" />

**3. Third Windows VM**

<img width="887" height="490" alt="image" src="https://github.com/user-attachments/assets/96fcc2c6-8587-4747-bdc7-6453b063783b" />

<img width="1004" height="790" alt="image" src="https://github.com/user-attachments/assets/77b36429-faa0-4040-a91d-05bafa908867" />

**4. Final Windows VM**

<img width="1026" height="796" alt="image" src="https://github.com/user-attachments/assets/0c735f17-79f9-4d1a-97c2-a5d842ab8031" />

<img width="1031" height="834" alt="image" src="https://github.com/user-attachments/assets/f8ceb54a-e54d-4210-99ae-29679c72d97c" />

### Deliverable #2 - Show proof that you have successfully installed Sysmon on all Windows Systems and that you have verified that the Sysmon logging is working correctly. (Look Above For Screenshots)

## Part 3: Installing and Configuring Velociraptor
This section involves setting up Velociraptor on the Ubuntu VM as a server. Velociraptor is a powerful open-source digital forensics and incident response tool. By installing and configuring it, you’ll establish a central platform to monitor and collect forensic data from endpoints in your environment.

**Follow these commands for setup:**

`sudo mkdir -p /opt/velociraptor`
`cd /opt/velociraptor`

`wget -O velociraptor https://github.com/Velocidex/velociraptor/releases/download/v0.77.2/velociraptor-v0.77.2-linux-amd64`

`chmod +x velociraptor`

`./velociraptor version`

`sudo ./velociraptor config generate -i`

`sudo sed -i 's/127.0.0.1/0.0.0.0/g' /opt/velociraptor/server.config.yaml`

`sudo grep -n "bind_address" /opt/velociraptor/server.config.yaml`

`sudo ./velociraptor --config server.config.yaml frontend`

<img width="1280" height="803" alt="image" src="https://github.com/user-attachments/assets/9bd8a8e9-1f5d-45a6-a7b0-b8f2a31b79ed" />

## Deliverable #3 - Provide proof of Velociraptor running on the Ubuntu server. (See Image Above)

`cd /opt/velociraptor`

`sudo ss -tulpn | grep -E '8000|8889'`

`nc -vz 127.0.0.1 8889`

`nc -vz 127.0.0.1 8000`

`./velociraptor --config server.config.yaml config client > client.config.yaml`

`ls -lh`

# Part 4: Deploy Velociraptor Agents

* Go to your Velociraptor Web Server

<img width="1287" height="870" alt="image" src="https://github.com/user-attachments/assets/3fd99a10-5903-49ef-9700-162c0c48d668" />

* Then do this:

<img width="928" height="531" alt="image" src="https://github.com/user-attachments/assets/13e62706-6cfa-4062-9a3d-7a460636ea43" />

* Then click Upload Files, find the vfs_path, and download the velcoiraptor windows-amd64.msi 

<img width="982" height="502" alt="image" src="https://github.com/user-attachments/assets/97f1a203-a235-4b3f-b45a-6a924f72aa4f" />

Go into PowerShell and run the commands below

<img width="974" height="240" alt="image" src="https://github.com/user-attachments/assets/5c89c765-75cd-4826-9dd6-1cfb49d3a672" />

<img width="1029" height="830" alt="image" src="https://github.com/user-attachments/assets/9bb80305-150b-4280-8e05-b7fe62dc4887" />

<img width="1248" height="608" alt="image" src="https://github.com/user-attachments/assets/6c9b7bf4-c8e7-44c0-9c36-f9070da6b408" />

<img width="1261" height="615" alt="image" src="https://github.com/user-attachments/assets/633f6283-b4eb-49bd-b0c3-4c39164708db" />




Then do it all over again on each other Windows VM




































