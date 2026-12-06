# FORSEC-440 Lab 6: Dracarys (YARA and Velociraptor)

**Author:** Joseph Mayfield

## Environment

| System | Role | Address |
| --- | --- | --- |
| Kali | yarGen, file share | 10.2.10.120 |
| Ubuntu | Velociraptor server | 10.2.10.180 |
| DC03 `meereen.essos.local` (Windows Server 2016) | Target endpoint | 10.2.10.12 |

DC02 (`winterfell`) booted into Windows Recovery, so DC03 was used for all Windows steps.

---

## Task 1: Generating YARA rules with yarGen (Kali)

### Setup

```bash
sudo apt update
sudo apt install -y python3.14-venv    # venv was missing at first
mkdir -p ~/lab6 && cd ~/lab6
python3 -m venv yargen_env
source yargen_env/bin/activate
git clone https://github.com/Neo23x0/yarGen.git
cd yarGen
pip3 install -r requirements.txt
python3 yarGen.py --update
```

### Samples

Copied into `~/lab6/yarGen/threats/`: `beacon.exe`, `implant.exe`, `runme.exe`, `NamedPipes.exe`, `NamedPipeClient.exe`, `PE_Injection.exe`, `RemoteDLLInjection.exe`, `RemoteFileExecution.exe`.

### Generate the rules

```bash
python3 yarGen.py -m threats/ -o yargen_rules.yar -fs 200
ls -l yargen_rules.yar
```

### Deliverable 1.1: rule file generated

<img width="584" height="64" alt="Del1Lab6" src="https://github.com/user-attachments/assets/31a01873-a399-40b6-9f02-0ebee7d902a7" />

### Deliverable 1.2: rules for two programs

```bash
grep -n "^rule" yargen_rules.yar
awk '/^rule NamedPipes /,/^}/' yargen_rules.yar
awk '/^rule PE_Injection /,/^}/' yargen_rules.yar
```

<img width="1282" height="693" alt="Del1 1 2Pt1" src="https://github.com/user-attachments/assets/45ac0ed4-fd8f-4c20-9eff-fa296447ec0f" />

<img width="1275" height="686" alt="Del1 2Pt2" src="https://github.com/user-attachments/assets/ad914b54-534e-4efe-8d08-358ae3ef45ef" />

<img width="1169" height="407" alt="Del1 2Pt3" src="https://github.com/user-attachments/assets/fbb3baf0-8ce1-4204-a116-4efcea6d01d2" />

<img width="1281" height="631" alt="Del1 2Pt4" src="https://github.com/user-attachments/assets/28854084-6a2a-40bb-844c-c35be50b3c8b" />

**Note:** there was no rule named `implant`. `sha256sum` showed `implant.exe` and `runme.exe` are identical (`c489129a...5345c7ea`), so it is covered by the `runme` rules.

---

## Task 2: Threat hunting with YARA (DC03)

### Share files from Kali

The share folder held YARA (win64), `yargen_rules.yar`, `NamedPipes.exe`, `PE_Injection.exe` and the Visual C++ Redistributable. Port 80 was already in use, so port 8000 was used.

```bash
cd ~/lab6/share
python3 -m http.server 8000
```

### Download and install on DC03

```powershell
mkdir C:\Tools, C:\Results\Quarantine, C:\Users\Public\Downloads -Force
cd C:\Tools
$kali = "http://10.2.10.120:8000"
Invoke-WebRequest "$kali/yara64.exe" -OutFile yara64.exe -UseBasicParsing
Invoke-WebRequest "$kali/yargen_rules.yar" -OutFile yargen_rules.yar -UseBasicParsing
Invoke-WebRequest "$kali/NamedPipes.exe" -OutFile C:\Users\Public\Downloads\NamedPipes.exe -UseBasicParsing
Invoke-WebRequest "$kali/PE_Injection.exe" -OutFile C:\Users\Public\Downloads\PE_Injection.exe -UseBasicParsing
Invoke-WebRequest "$kali/vc_redist.x64.exe" -OutFile vc_redist.x64.exe -UseBasicParsing
Start-Process .\vc_redist.x64.exe -ArgumentList "/install /quiet /norestart" -Wait -Verb RunAs
.\yara64.exe --version    # 4.6.0
```

`yara64.exe` printed nothing until the Visual C++ Redistributable was installed.

### Scan

```powershell
.\yara64.exe -r C:\Tools\yargen_rules.yar C:\Users\Public\Downloads
.\yara64.exe -r C:\Tools\yargen_rules.yar C:\Users > C:\Results\yara_results.txt
Get-Content C:\Results\yara_results.txt
```

### Deliverable 2.1: detections

<img width="706" height="194" alt="Del2 1" src="https://github.com/user-attachments/assets/84da2bf5-7851-45af-87c5-e76dc6a2ee8d" />

| Match | Assessment |
| --- | --- |
| `NamedPipes.exe`, `PE_Injection.exe` | True positives (samples placed for the lab) |
| `VC_redist.x64.exe` | Likely false positive (Microsoft installer) |
| Defender `mpengine.dll` | Likely false positive |
| Chrome cache file `f_00000d` (`runme` and `beacon` rules) | Undetermined, not investigated further |

"Could not open file" errors came from locked or protected files.

---

## Task 3: Threat hunting with Velociraptor

### Getting ready

The server was not running. Started it on Ubuntu:

```bash
cd /opt/velociraptor
sudo ./velociraptor --config server.config.yaml frontend -v
```

The agent on DC03 was also stopped:

```powershell
Start-Service Velociraptor
Set-Service Velociraptor -StartupType Automatic
```

Web interface: `https://10.2.10.180:8889/`. DC03 was labeled `dc03`, and each hunt used **Match by label**.

Process auditing:

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
```

Times below are UTC (Dec 6 UTC is the evening of Dec 5 Eastern).

### 3.1 Evidence of downloads

Artifact: `Windows.Analysis.EvidenceOfDownload` (13 rows)

<img width="1128" height="357" alt="Del3Pt1" src="https://github.com/user-attachments/assets/d3dbd387-85b0-4566-a0d7-dd846a9e862f" />

<img width="1114" height="346" alt="Del3Pt2" src="https://github.com/user-attachments/assets/25f727e4-1d4f-4d92-9107-6b7937bc1a4d" />

<img width="1118" height="350" alt="Del3Pt3" src="https://github.com/user-attachments/assets/9faf0790-5873-4e07-a4e8-9de52ac44720" />




Files seen in `C:\Users\localuser\Downloads` included:

- Velociraptor agent MSI (Sep 16)
- `ProcessExplorer.zip` and `Sysmon.zip`, with extracted files (Oct 20)
- System Informer setup (Oct 20)
- `drive-download-20261020T223213Z-1-001.zip` (Oct 20, contents not examined)

`ZoneId 3` marks files from the Internet zone. `HostUrl` and `ReferrerUrl` were empty. The lab samples fetched with `Invoke-WebRequest` did not appear in the rows reviewed.

### 3.2 Sysinternals usage

Artifact: `Windows.Registry.Sysinternals.Eulacheck` (9 rows)

<img width="1180" height="584" alt="Del3Pt6" src="https://github.com/user-attachments/assets/7b207873-1a61-473d-b0eb-b2c49e6ea6d9" />

<img width="1126" height="358" alt="Del3Pt5" src="https://github.com/user-attachments/assets/dce6db1d-6b89-4ab0-8d4d-77046c650b53" />

<img width="1088" height="469" alt="Del3Pt7" src="https://github.com/user-attachments/assets/094abd66-de6f-4159-a7f2-79c19cee3381" />

| Tool | EULA accepted (user `localuser`) |
| --- | --- |
| BGInfo | 2026-08-27 03:45:07 |
| Process Explorer | 2026-10-20 22:29:03 |
| Sysmon | 2026-10-20 21:15:39 |

No PsExec entry appeared in the rows reviewed.

### 3.3 Event logs

Artifact: `Windows.EventLogs.Evtx` (46,720 rows)

- `ChannelRegex`: `Security|Sysmon`
- `IDRegex`: `^(1|17|4688)$`

Notebook filter:

```sql
SELECT System.TimeCreated.SystemTime AS EventTime, System.EventID.Value AS EventID, System.Computer AS Computer, EventData
FROM source(artifact="Windows.EventLogs.Evtx")
WHERE serialize(item=EventData) =~ "NamedPipe|MyCrossMachinePipe|MessageBox"
```

<img width="1212" height="718" alt="Del3Pt8" src="https://github.com/user-attachments/assets/7f50fea5-330d-4ee3-89c7-c66cc422089c" />

<img width="1148" height="363" alt="Del3 3Pt1" src="https://github.com/user-attachments/assets/482789af-835b-4e07-b73f-819bbfd41df8" />

<img width="1135" height="326" alt="Del3 3Pt2" src="https://github.com/user-attachments/assets/ada9d48a-b8a6-4113-ac16-28d7fa089c02" />

<img width="1140" height="228" alt="Del3 3Pt3" src="https://github.com/user-attachments/assets/9fa35bf6-fb88-4e22-8a30-004f5d3f1ac4" />

<img width="1140" height="228" alt="1796516497027_image" src="https://github.com/user-attachments/assets/6d6aebf4-244a-4055-9021-16b8d7ba4ba4" />


| Time | Event | Detail |
| --- | --- | --- |
| 00:06:21 | Sysmon 1 | `NamedPipes.exe` started, PID 7532 |
| 00:08:17 | Sysmon 1 | `NamedPipes.exe` started, PID 5732 |
| 00:08:17 | Security 4688 | Same launch, PID 5732, empty `CommandLine` |

Run by `ESSOS\localuser` from `C:\Users\Public\Downloads`, parent PowerShell (PID 68). The empty 4688 command line is likely because command line auditing was not in effect.

### 3.4 Prefetch

Prefetch was not enabled (`C:\Windows\Prefetch` did not exist). Enabled it without a reboot, then ran `NamedPipes.exe` again:

```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters" /v EnablePrefetcher /t REG_DWORD /d 3 /f
Set-Service SysMain -StartupType Automatic
Start-Service SysMain
Enable-MMAgent -ApplicationLaunchPrefetching
```

Artifact: `Windows.Forensics.Prefetch`

```sql
SELECT * FROM source(artifact="Windows.Forensics.Prefetch")
WHERE Executable =~ "NAMEDPIPE|MESSAGE"
```

<img width="1188" height="650" alt="Del3 4Pt1" src="https://github.com/user-attachments/assets/055cec65-ae9f-4b73-b1be-f62a5ef63501" />

<img width="1209" height="587" alt="3 4Pt2" src="https://github.com/user-attachments/assets/67bbbe3f-0fe9-459c-b68d-f5348fc93d9a" />


Result: `NAMEDPIPES.EXE-A3CC2788.pf`, run count 1, last run 00:34:45. Earlier runs are missing because Prefetch was off.

### 3.5 Running processes

Artifact: `Windows.System.Pslist`

```sql
SELECT * FROM source(artifact="Windows.System.Pslist")
WHERE Name =~ "NamedPipe|MessageBox"
```

<img width="1216" height="683" alt="Del3 5Pt1" src="https://github.com/user-attachments/assets/b42e379c-28ab-4836-9827-f6d2e639b636" />

<img width="1214" height="704" alt="Del3 5Pt2" src="https://github.com/user-attachments/assets/12665076-7c73-498e-bfe6-ab5b532d4599" />


Result: PID 7220, parent PID 68, user `ESSOS\localuser`, elevated, untrusted signature status, created 00:34:45, MD5 `1d64c77bfaca55156a792cb910cb4f40`. The creation time matches Prefetch, and the MD5 matches the Sysmon events.

### Limitation: MessageBox

The MessageBox program was not available, so deliverables 3.3 to 3.5 cover NamedPipes only.

### Cleanup

```powershell
mkdir C:\Results\Quarantine -Force
Move-Item C:\Users\Public\Downloads\NamedPipes.exe, C:\Users\Public\Downloads\PE_Injection.exe C:\Results\Quarantine -Force
```

---

## Task 4: Lessons learned (deliverable 4.1)

This lab showed me how file-based detection and endpoint hunting support each other. I generated YARA rules from samples used in earlier labs, and they detected both `NamedPipes.exe` and `PE_Injection.exe` on DC03. Velociraptor then showed the execution of NamedPipes from several angles. The Sysmon events, Prefetch entry and process list agreed on details such as the file hash, parent process and start time. The rules also matched files that were probably harmless, including a Microsoft installer and a Defender component, so automatically generated rules need review before anyone relies on them.

Much of the work was getting the environment ready. DC02 would not boot, so I switched to DC03. Kali was missing the Python venv package, YARA needed the Visual C++ Redistributable, the Velociraptor server and agent were stopped, and Prefetch was disabled. I also did not have the MessageBox program. Next time I would check services, logging and Prefetch before running any samples, because evidence is not recorded retroactively. I would also test the rules against known clean files and tighten them to reduce false positives, and enable command line auditing so that event 4688 is more useful.