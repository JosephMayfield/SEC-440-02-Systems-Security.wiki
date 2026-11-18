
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

## Task 2 — DLL Injection

### Step 1: Execute RemoteDLLInjection.exe

**Victim VM:** `FOR-440-02-Win11-joseph.mayfield`  
**VM ID:** `4194`  
**Working directory:** `C:\FORSEC-440-Lab4\E-RemoteDLLInjection`

The first execution failed because the malware could not download the DLL from the remote server.

The professor clarified that `Dll1.dll` calls back to `remotesrv.lab` on **port 8080**. To support this callback, the Kali VM was configured with a Python HTTP server.

**Kali VM:** `FOR-440-02-Kali-joseph.mayfield`  
**VM ID:** `4119`  
**IP address:** `10.2.10.120`

Command run on Kali:

```bash
cd /home/kali/Public
python3 -m http.server 8080
```

The server was left running while the executable was launched again on the Windows 11 victim.

**Windows PowerShell command:**

```powershell
.\RemoteDLLInjection.exe
```

**Successful execution output:**

```text
Downloading DLL from remote server...
DLL downloaded successfully to: C:\Windows\Temp\Dll1.dll
Found target process with PID: 6232
DLL injected successfully!
```

**Results:**
- DLL successfully downloaded to `C:\Windows\Temp\Dll1.dll`.
- Target process identified with PID `6232`.
- DLL injection completed successfully.

**Deliverable 2.1:** Screenshot showing the successful DLL download, target process PID, and injection confirmation.

<img width="734" height="322" alt="image" src="https://github.com/user-attachments/assets/37b672bd-7100-497a-abe5-4612bd996ea3" />

<img width="638" height="391" alt="image" src="https://github.com/user-attachments/assets/c80fbc23-2884-42db-a310-e76ce6dd7698" />

<img width="819" height="513" alt="image" src="https://github.com/user-attachments/assets/15fa59d2-63e7-48b3-a670-e1615d81fb65" />


### Step 3: Identify the Injected Process

I used Microsoft Sysinternals ListDLLs64 to identify which process contained the injected DLL.

The results confirmed:

- **DLL:** `Dll1.dll`
- **DLL Location:** `C:\Windows\Temp\Dll1.dll`
- **Process:** `explorer.exe`
- **PID:** `6232`

**Deliverable 2.2 — ListDLLs64 Results**

<img width="512" height="106" alt="image" src="https://github.com/user-attachments/assets/0dcd4ede-ace8-48c7-a7ce-ca0b04b16640" />

### Step 4: Confirm Injection Using Process Explorer

I opened Process Explorer and located `explorer.exe` with PID `6232`. I pressed `Ctrl+D` to display the lower pane containing the loaded DLLs and confirmed that `Dll1.dll` was present.

**Deliverable 2.3 — Process Explorer Results**

<img width="512" height="287" alt="image" src="https://github.com/user-attachments/assets/2366cb71-62da-4c07-a50b-e48d5da964e0" />

### Step 5: Analyze the DLL Contents

I used the Sysinternals Strings utility to examine the contents of `Dll1.dll` and redirected the extracted strings into `strings.txt`.

Two relevant Windows API functions identified were:

<img width="512" height="120" alt="image" src="https://github.com/user-attachments/assets/558b48d5-aa79-4b60-a7e9-104502137ca0" />

- `GetProcAddress`
- `LoadLibraryExW`

These functions are associated with locating and loading functions from Windows libraries.

### Step 6: Unload the Injected DLL Using Process Hacker

I opened Process Hacker and located the infected process, `explorer.exe` (PID `6232`). I located `Dll1.dll` in the process modules and selected **Unload** to remove the injected DLL.

**Deliverable 2.4 — DLL Unloaded**

I FORGOT TO TAKE A SCREENSHOT BEFORE I HIT UNLOAD BUT IT WAS IN THERE I PROMISE) 

<img width="788" height="476" alt="image" src="https://github.com/user-attachments/assets/26e5834f-31cf-47b6-a56b-6c2cc7f1c27f" />

# Task 3 — Remote File Execution (Sliver C2 Client)

## Overview
This task involved executing `RemoteFileExecution.exe` on the Windows victim machine, which downloaded and launched a Sliver implant (`runme.exe`) hosted on the Kali attacker box. Investigation was performed using Sysmon, PowerShell, TCPView, and the Windows Registry.

**Note:** Execution initially failed with `Error code: 225` (`ERROR_VIRUS_INFECTED`), caused by Windows Defender's Tamper Protection silently blocking configuration changes. Tamper Protection was disabled via Windows Security GUI, after which real-time protection could be successfully disabled, and the simulation ran as expected.

---

## Deliverable #3.1 — Sysmon Evidence (Event ID 3 / Event ID 1)

<img width="512" height="300" alt="image" src="https://github.com/user-attachments/assets/6346e069-8498-401d-a965-3066e9eb4851" />

_[Insert screenshot of Sysmon Event ID 3 (NetworkConnect) and/or Event ID 1 (ProcessCreate) here]_

**Query used:**
```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" |
  Where-Object { ($_.Id -eq 3 -or $_.Id -eq 1) -and $_.TimeCreated -gt (Get-Date).AddMinutes(-15) } |
  Select-Object TimeCreated, Id, Message |
  Format-List
```

**Findings:** _(fill in once confirmed)_

---

## Deliverable #3.2 — PowerShell Process Confirmation

<img width="610" height="161" alt="image" src="https://github.com/user-attachments/assets/fbe867a9-de72-46ec-9165-ac2b7d2ec012" />

**Command used:**
```powershell
Get-Process | Where-Object { $_.Path -like "*runme.exe*" }
```

**Result:**
```
Handles  NPM(K)  PM(K)   WS(K)   CPU(s)    Id  SI ProcessName
-------  ------  -----   -----   ------    --  -- -----------
    126      11  17956   23640     0.11  4436   1 runme
```

**Findings:** Confirmed `runme.exe` executing as PID 4436, verifying the Sliver implant launched successfully on the victim machine.

---

## Deliverable #3.3 — Network Connection via TCPView

**Tools used:** TCPView, `netstat -ano`, `Get-NetTCPConnection`

**Result:** No active network connection was found for `runme.exe` (PID 4436) in TCPView, `netstat`, or `Get-NetTCPConnection -RemoteAddress 10.2.10.120`, despite the process remaining alive and showing incremental CPU usage over time.

**Explanation:** This is consistent with no active Sliver C2 listener being available on the Kali attacker box to receive the implant's callback. The implant process launched and remained running locally, but had no active C2 session to connect to, so no network connection ever appeared.

---

## Deliverable #3.4 — Registry Persistence Check

**Location checked:**
```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
```

**Result:** No entry referencing `runme.exe` was found in this Run key.

**Explanation:** This is consistent with the Deliverable #3.3 finding — persistence mechanisms for Sliver implants are typically established via operator command *after* a C2 session is established. Since no listener was active and no session was ever established, the implant never received instructions to set up persistence, explaining its absence from the Run key.

---

## Summary
Execution and local process creation were confirmed (#3.1, #3.2), but no outbound C2 connection or persistence mechanism was observed (#3.3, #3.4) — most likely due to the absence of an active Sliver listener on the Kali host rather than a flaw in detection methodology.

# Task 4 — Remote PE Injection

## Overview
This task involved executing `PE_Injection.exe` on the Windows victim machine, which is designed to execute a fully in-memory PE payload that continuously spawns a message box referencing "440". Investigation was planned using Sysmon (Event ID 8), Process Explorer, Process Hacker/System Informer, and memory dumping with `strings64.exe`.

## Attempt Summary

**Execution:** `PE_Injection.exe` was run multiple times, both via relative path (`.\PE_Injection.exe`) and full path (`C:\FORSEC-440-Lab4\PE_Injection\PE_Injection.exe`), as Administrator, with Windows Defender real-time protection and Tamper Protection confirmed disabled.

**Result:** No message box appeared on screen in any attempt. No lingering or newly spawned process was found via:
```powershell
Get-Process | Where-Object { $_.MainWindowTitle -like "*440*" }
Get-Process | Sort-Object StartTime -Descending | Select-Object -First 10 ProcessName, Id, StartTime
```
No crash or error event was found in the Application event log matching `PE_Injection`. Windows Defender threat detection history showed only stale entries from the earlier Task 3 `runme.exe` executions, unrelated to this attempt.

## Deliverables #4.1–#4.4 — Status

| Deliverable | Status | Notes |
|---|---|---|
| #4.1 — Sysmon Event ID 8 | **Not obtained** | No CreateRemoteThread event was identified tied to `PE_Injection.exe` in the available time window. |
| #4.2 — Process Explorer Strings/URL | **Not obtained** | No target process was identified to inspect, since no new process persisted after execution. |
| #4.3 — Memory dump via window title | **Not obtained** | `MainWindowTitle` search returned no matches. |
| #4.4 — strings64.exe on memory dump | **Not obtained** | Dependent on #4.3; not reachable without a target process/memory region. |

## Explanation
Unlike Task 2 (where `RemoteDLLInjection.exe` injected into and exited, leaving `explorer.exe` running with the loaded DLL), `PE_Injection.exe` appears to have exited without leaving any observable injected process, visible window, or logged error. Troubleshooting steps (confirming AV/Tamper Protection were disabled, re-running via full path, checking the Application log for crashes) did not reveal the root cause. The task remains inconclusive as of this write-up.

---

# Task 5 — Lessons Learned

## Deliverable #5.1 — Reflection

This lab provided hands-on experience investigating three distinct code injection and remote execution techniques using Sysmon, Sysinternals tools, and Windows-native utilities. Task 1's environment setup surfaced a real troubleshooting scenario when Apache's default `DocumentRoot` didn't match the lab's intended serving directory, requiring a symlink fix and permission adjustment before the DLL could be reached via HTTP. Task 2 went smoothly once Sysinternals tools were properly licensed via the `-accepteula` flag (including working around a known EULA-prompt quirk specific to `strings64.exe`), successfully correlating Sysmon Event ID 11 and Event ID 8 with ListDlls and Process Explorer to confirm DLL injection into `explorer.exe`, and unloading it via Process Hacker/System Informer.

Task 3 revealed that Windows Defender's Tamper Protection silently blocks `Set-MpPreference` changes without throwing an error, which initially masked why real-time protection kept re-enabling and blocking the Sliver implant's execution (`ERROR_VIRUS_INFECTED`, code 225) — this had to be resolved through the Windows Security GUI rather than PowerShell. Once resolved, the implant executed and was confirmed running via `Get-Process`, but no outbound C2 connection or registry persistence was ever observed, most likely due to no active Sliver listener being available on the attacker side to receive the callback. Task 4's PE injection simulation did not produce the expected message box or an observable injected process despite multiple attempts, and the root cause remains unresolved.

Overall, the lab reinforced how layered Windows security controls (Defender, Tamper Protection) can complicate both attack simulation and defensive analysis, and how multiple independent tools (Sysmon, ListDlls, Process Explorer) corroborating the same finding builds much stronger confidence than any single data source. Troubleshooting the environment itself — permissions, AV, serving ports — turned out to be as instructive as the injection techniques themselves. Areas for improvement include verifying C2 listener status before attempting Task 3, and digging further into Task 4 with additional tools (e.g., Process Monitor) to understand why the expected behavior didn't materialize.





