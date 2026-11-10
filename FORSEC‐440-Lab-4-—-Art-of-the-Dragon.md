
# FORSEC-440 Lab 4 — Art of the Dragon
## Task 1: Kali File Transfer, Apache Setup, and Hostname Configuration

### Objective

Transfer the required lab files from Windows to Kali, verify that Apache is running, configure the Windows hosts file to resolve `remotesrv.lab`, and test connectivity between the Windows and Kali virtual machines.

### Virtual Machines Used

**Kali Linux**
- VM Name: `FOR-440-02-Kali-joseph.mayfield`
- VM ID: 4119
- Host: df-2
- IP Address: `10.2.10.120`

**Windows 11**
- VM Name: `FOR-440-02-Win11-joseph.mayfield`
- VM ID: 4194
- Host: df-1

---

### Step 1: Identify Kali's IP Address

On the Kali VM, I ran:

```bash
ip addr
```

The `eth0` interface showed:

```text
inet 10.2.10.120/24
```

Kali's IP address was confirmed as:

```text
10.2.10.120
```

### Step 2: Create the Public Directory

The lab instructions required the files to be transferred into `/home/kali/Public`.

I created the directory using:

```bash
mkdir -p /home/kali/Public
```

I verified that the directory existed:

```bash
ls -ld /home/kali/Public
```

The directory was successfully created and owned by the Kali user.

### Step 3: Verify SSH

Before transferring files, I checked the SSH service on Kali:

```bash
sudo systemctl status ssh
```

SSH was already active and running, so no additional configuration was necessary.

### Step 4: Transfer Files from Windows to Kali

I used SCP from the Windows PowerShell terminal to transfer the five required files to Kali.

**Transfer Dll1.dll:**

```powershell
scp "C:\FORSEC-440-Lab4\Dll1\Dll1.dll" kali@10.2.10.120:/home/kali/Public/
```

**Transfer RemoteDLLInjection.exe:**

```powershell
scp "C:\FORSEC-440-Lab4\E-RemoteDLLInjection\RemoteDLLInjection.exe" kali@10.2.10.120:/home/kali/Public/
```

**Transfer PE_Injection.exe:**

```powershell
scp "C:\FORSEC-440-Lab4\PE_Injection\PE_Injection.exe" kali@10.2.10.120:/home/kali/Public/
```

**Transfer RemoteFileExecution.exe:**

```powershell
scp "C:\FORSEC-440-Lab4\RFE\RemoteFileExecution.exe" kali@10.2.10.120:/home/kali/Public/
```

**Transfer Find-AllWindowTitles.ps1:**

```powershell
scp "C:\FORSEC-440-Lab4\Find-AllWindowTitles.ps1" kali@10.2.10.120:/home/kali/Public/
```

All five SCP transfers completed successfully.

### Step 5: Verify Transferred Files

On Kali, I ran:

```bash
ls -lh /home/kali/Public
```

The following five required files were present:

| File | Size |
|---|---:|
| `Dll1.dll` | 146 KB |
| `RemoteDLLInjection.exe` | 260 KB |
| `PE_Injection.exe` | 140 KB |
| `RemoteFileExecution.exe` | 283 KB |
| `Find-AllWindowTitles.ps1` | 2.8 KB |

Two additional files were already present in the directory:

- `beacon.exe`
- `implant.exe`

These were left in place.

### Step 6: Verify Apache

The lab required the Apache web server to be running on Kali.

I checked its status using:

```bash
sudo systemctl status apache2
```

The service showed:

```text
Active: active (running)
```

Apache was already running when checked, so no additional startup action was needed.

A warning appeared stating that Apache could not reliably determine its fully qualified domain name and was using `127.0.1.1`. This did not prevent the service from running.

### Step 7: Configure the Windows Hosts File

On the Windows 11 VM, I opened Notepad as Administrator.

I navigated to:

```text
C:\Windows\System32\drivers\etc
```

I changed the file filter to **All Files (*.*)** so the hosts file would be visible.

I opened the file named `hosts` and added the following entry at the bottom:

```text
10.2.10.120 remotesrv.lab
```

I saved the file using Ctrl + S without changing the existing entries or adding a `.txt` extension.

### Step 8: Test Hostname Connectivity

On the Windows 11 VM, I ran:

```powershell
ping remotesrv.lab
```

The expected destination address was:

```text
10.2.10.120
```

**Result:** The hosts file was configured and saved. The ping test still needs to be verified and documented with its successful output.

---

### Task 1 Progress

| Requirement | Status |
|---|---|
| Extract required lab files | Complete |
| Identify Kali IP address | Complete |
| Create `/home/kali/Public` | Complete |
| Verify SSH service | Complete |
| Transfer five required files | Complete |
| Verify transferred files | Complete |
| Verify Apache is running | Complete |
| Configure Windows hosts file | Complete |
| Successfully ping `remotesrv.lab` | Pending verification |
| Deliverable 1.1 screenshot | Pending |

### Deliverable 1.1

The lab requires a screenshot demonstrating successful connectivity to `remotesrv.lab`.

**Screenshot filename:**

```text
Deliverable-1.1-Ping-remotesrv-lab.png
```

<img width="545" height="259" alt="image" src="https://github.com/user-attachments/assets/fbb1a74f-8322-4bc3-ac42-567fd9a89a8c" />



The screenshot should show the PowerShell command and successful ping replies from `10.2.10.120`.

### Conclusion

The required lab files were successfully transferred from Windows to Kali using SCP. The files were verified in `/home/kali/Public`, SSH was confirmed active, and Apache was confirmed running. The Windows hosts file was configured to resolve `remotesrv.lab` to Kali's IP address.

The remaining requirement is to verify the ping and capture Deliverable 1.1 before proceeding to Task 2.
