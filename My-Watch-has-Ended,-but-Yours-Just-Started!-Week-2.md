**Objectives**
In today’s hands-on labs, you will perform the following:
1. Part #1 – Installing Zeek
2. Part #2 – Capturing and Analyzing Network Traffic
3. Part #3 – Configuring Zeek using ZeekControl
4. Part #4 – Using Zeek Scripts
5. Part #5 – Traffic Analysis using Zeek +Friends!
6. Part #6 – Traffic Analysis using Zui (Optional)
7. Part #7 – Reflection
***
**Outcomes**
This lab will give you the opportunity to understand working with Zeek, and also to detect and analyze suspicious network traffic, by doing the following:
* Analyzing PCAP files using Zeek
* Running Zeek Scripts to provide extra analysis details and results
* Configuring Zeek
* Performing different network reconnaissance using different tools
* Performing network investigations using Zeek logs
***
# Part #1 - Installing Zeek
In this part of the lab we will be installing Zeek on our ubuntu Linux systems. The easiest to copy and paste instructions would be to use your Kali system and SSH into your Linux system. This can be done as:

* SSH into Kali on your Ubuntu VM
<img width="958" height="603" alt="image" src="https://github.com/user-attachments/assets/0a681e0d-bed7-4bb3-8f1f-34034fb95635" />

* Now, on your Linux system, run the commands below

<img width="610" height="126" alt="image" src="https://github.com/user-attachments/assets/b731d7c5-cd7f-4ffd-819c-a3c7f26e10f8" />

Don’t bother configuring web courier settings. We don’t need email alerts. 

Now, on your Linux system, create a traffic directory and then copy the given Zeek script file to it from your Kali system. The steps to do that can be seen below:

**Using your Linux system:** Create a directory for our testing

`mkdir ~/traffic`

**Using your Kali system:** Copying the file from kali to Linux (spaces added to make cmd clear):

`scp /home/kali/Downloads/Lab2-NetworkTraffic.7z   username@yourip:~/traffic`

<img width="604" height="277" alt="image" src="https://github.com/user-attachments/assets/0dfc875b-9a6d-4f50-97eb-3b2274b75e3f" />

Extract files on the Ubuntu system. **Password = infected**

`p7zip -d Lab2-NetworkTraffic.7z`

<img width="523" height="485" alt="image" src="https://github.com/user-attachments/assets/c0102683-f5b2-44a7-9ed7-32b85442cc8b" />

**One final thing before you start working with Zeek! On your Linux system, edit your .bashrc file:**

Ignore the whole bashrc thing it will not work. 

## Deliverable #1.1 – Show the version number of Zeek after installing it on your Linux system

<img width="675" height="307" alt="image" src="https://github.com/user-attachments/assets/46e4acad-8c88-4933-8e73-94d3f078885e" />

# Part #2 – Capturing and Analyzing Network Traffic

`sudo /opt/zeek/bin/zeek -i <interface> –C -w goad.pcap`

<img width="453" height="95" alt="image" src="https://github.com/user-attachments/assets/690a26c6-4f31-47dd-90c8-182fd146c7fa" />

After completing the steps above, make sure to stop your Zeek traffic capture by pressing “Ctrl+c” on your keyboard.

## Deliverable #2.1 – Run the Linux ‘file’ command against the goad.pcap file and provide a screenshot of the result.

<img width="671" height="98" alt="image" src="https://github.com/user-attachments/assets/c7765732-ca00-4cdc-a51c-4a27945084b9" />


Now let's move on to analyzing the traffic within the Pcap file that we captured using Zeek and then checking what results we get.

Use the command below to analyze the Pcap file using Zeek, and then answer the questions below:

`/opt/zeek/bin/zeek –Cr goad.pcap`

## Deliverable #2.2 – How many files were created, and what do they represent?

<img width="505" height="511" alt="image" src="https://github.com/user-attachments/assets/78f67f7c-ceba-442c-a540-3f1fde8e5476" />

Running Zeek against `goad.pcap` created **8 log files**:

| File | Description |
|---|---|
| `conn.log` | Summary of every network connection — source/destination IPs and ports, protocol, duration, bytes transferred, and connection state |
| `dns.log` | Records of DNS queries and their responses |
| `packet_filter.log` | Records the BPF (Berkeley Packet Filter) applied during the capture |
| `quic.log` | QUIC protocol traffic (a transport protocol used by Google/Chrome, often for HTTPS instead of classic TCP+TLS) |
| `reporter.log` | Zeek's internal warnings, errors, or notices generated during the run |
| `ssh.log` | Details of SSH connections observed |
| `ssl.log` | TLS/SSL handshake details for encrypted connections (SNI hostname, cipher suite, etc.) |
| `x509.log` | Certificate details extracted from the TLS handshakes (issuer, subject, validity dates) |

---


## Deliverable #2.3 – Check the contents of the “conn.log” file. What does the headers in the file mean, and what do values such as (ts, uid, id.orig_h, id.orig_p, etc) represent?

<img width="613" height="433" alt="image" src="https://github.com/user-attachments/assets/ab48f274-e45f-4427-a44d-1386834ff84c" />

| Field | Meaning |
|---|---|
| `ts` | Timestamp (Unix epoch) when the connection started |
| `uid` | A unique ID Zeek assigns to that specific connection, used to cross-reference the same connection in other logs (e.g., linking a `conn.log` entry to its matching `ssl.log` or `dns.log` entry) |
| `id.orig_h` | IP address of the originating host (who started the connection) |
| `id.orig_p` | Port number used by the originating host |
| `id.resp_h` | IP address of the responding host (the destination) |
| `id.resp_p` | Port number on the responding host (e.g., 53 for DNS, 443 for HTTPS) |
| `proto` | Transport-layer protocol — `tcp`, `udp`, or `icmp` |
| `service` | Application-layer protocol Zeek identified (e.g., `dns`, `ssl`, `ssh`); a dash (`-`) means none was identified |
| `duration` | Length of the connection in seconds |
| `orig_bytes` / `resp_bytes` | Number of bytes sent by the originator / by the responder |
| `conn_state` | A code summarizing how the connection ended (e.g., `SF` = normal successful completion, `S0` = connection attempt with no reply, `REJ` = connection rejected) |

**Example from the capture:**

\`\`\`
10.2.10.120   10.2.10.254   53   udp   dns
\`\`\`

This shows the Kali machine (`10.2.10.120`) sending a UDP request to `10.2.10.254` on port 53 (the standard DNS port), with Zeek identifying the traffic as DNS — the machine resolving a hostname before making a connection (e.g., before a `ping` or `curl` request reached its destination)

## Deliverable #2.4 – What are the results displayed, and how could we add duration and a unique identifier for each entry?

The command:

\`\`\`bash
cat conn.log | zeek-cut id.orig_h id.resp_h id.resp_p proto service
\`\`\`

displays a filtered view of `conn.log`, showing five fields per connection:

| Field | Meaning |
|---|---|
| `id.orig_h` | Source IP (the Kali box, `10.2.10.120` / `10.2.10.180`) |
| `id.resp_h` | Destination IP |
| `id.resp_p` | Destination port (53 = DNS, 443 = HTTPS, 22 = SSH) |
| `proto` | Transport protocol (`tcp`, `udp`, `icmp`) |
| `service` | Application protocol Zeek identified (`dns`, `ssl`, `ssh`, or `-` if none detected) |

In short, it's a stripped-down summary of "who talked to whom, on what port/protocol, and what kind of traffic it was" — but it doesn't show timing or a way to trace a connection back to Zeek's other logs.

To add the connection's **duration** and its **unique identifier (`uid`)**, extend the `zeek-cut` command with those two field names:

\`\`\`bash
cat conn.log | zeek-cut uid id.orig_h id.resp_h id.resp_p proto service duration
\`\`\`

- `uid` — a unique ID assigned to each connection, used to cross-reference the same connection in other logs (`dns.log`, `ssl.log`, etc.)
- `duration` — how long the connection lasted, in seconds

---

## Deliverable #2.5 – Where did you find the details for the domains accessed in testing?

**Test 1 — `ping google.com`**
Found in **`dns.log`**. Since `ping` must resolve the hostname to an IP before sending ICMP packets, Zeek captured the DNS query/answer:

\`\`\`bash
cat dns.log | zeek-cut query answers
\`\`\`

This shows `google.com` as the query and its resolved IP address(es) as the answer.

**Test 2 — `ping champlain.edu`**
Same source, **`dns.log`**, same command as above — the query for `champlain.edu` and its resolved IP appear there.

**Test 3 — `curl -o wikipedia.html https://wikipedia.org`**
Details found in **two places**:

- **`dns.log`** — the initial hostname resolution for `wikipedia.org`
- **`ssl.log`** — since the connection was HTTPS (TLS), the domain also appears in the TLS handshake's SNI (Server Name Indication) field:

\`\`\`bash
cat ssl.log | zeek-cut id.resp_h server_name
\`\`\`

This maps the destination IP to the hostname (`wikipedia.org`) requested inside the encrypted handshake.

# Part #3 – Configuring Zeek using ZeekControl

The Zeek could be controlled and configured using the ZeekControl shell. This shell provides the ability to check Zeek and to deploy, start, restart, and stop Zeek, plus other stuff.

Use the command below to start ZeekControl (requires administrative privileges, and that’s the reason of using sudo):

`sudo /opt/zeek/bin/zeekctl`

## Deliverable #3.1 – Status of the current deployment

<img width="512" height="344" alt="image" src="https://github.com/user-attachments/assets/a2959fac-aa18-46f1-a7e5-d703750f2131" />

Running `status` inside the ZeekControl shell returned:

\`\`\`
Name    Type        Host       Status    Pid       Started
zeek    standalone  localhost  running   3302540   30 Sep 13:23:01
\`\`\`

1. **Status of Zeek** → `running`
2. **Type of deployment** → `standalone` (a single-node deployment, as opposed to a distributed cluster with separate manager/worker/proxy nodes)
3. **Where is it running** → `localhost` (the local Kali machine itself)
4. **When did it start** → `30 Sep 13:23:01`

## Deliverable #3.2 – ZeekControl commands

### 1. Print the disk usage stats

Running the `df` command inside ZeekControl:

\`\`\`
[ZeekControl] > df
                              total   avail   capacity
zeek/localhost   /dev/sda1    50G     40G     15.0 %
\`\`\`

![df output]

<img width="527" height="67" alt="image" src="https://github.com/user-attachments/assets/b3f3ad76-066d-406a-89b4-8e452650f64f" />


This shows the disk (`/dev/sda1`) that Zeek's spool/log directories reside on: 50G total capacity, 40G available, with 15.0% currently used.

---

### 2. What scripts are currently loaded

Running `scripts` confirms all scripts pass validation (`zeek scripts are ok.`) and lists every `.zeek` policy file loaded for the deployment:

![scripts output] 

<img width="905" height="511" alt="image" src="https://github.com/user-attachments/assets/51274f0c-c409-48b0-a6a5-e49ee94862a6" />

These are the built-in base scripts (protocol analyzers, frameworks, packet-protocol handlers, etc.) that Zeek loads by default for standard traffic analysis — the same list is also recorded in `loaded_scripts.log`.

---

### 3. What does the deploy command do

From `help deploy` inside ZeekControl:

\`\`\`
deploy – Check, install, and restart
\`\`\`

![help deploy output] 

<img width="651" height="469" alt="image" src="https://github.com/user-attachments/assets/806c874c-8089-42ed-a49f-15aced2d82a3" />

In practice, `deploy` checks the current configuration files for errors, installs the configuration (generating the standalone layout, local-networks file, and zeekctl config scripts), then stops and restarts Zeek so the new configuration takes effect — it's the standard way to apply any config changes (like editing `node.cfg`) safely.

---

### 4. Where is the ZeekBase and ZeekScriptDir for Zeek

From the `config` command output:

\`\`\`
zeekbase      = /opt/zeek
zeekscriptdir = /opt/zeek/share/zeek
\`\`\`

![config output] 

<img width="906" height="514" alt="image" src="https://github.com/user-attachments/assets/e319e474-8354-45ce-b20d-82c739b18f58" />

---

### 5. What is the running version of Zeek

From the `config` command output:

\`\`\`
zeekversion = 8.0.10
\`\`\`

![config version output] 

<img width="245" height="38" alt="image" src="https://github.com/user-attachments/assets/cbee7f0f-5288-4469-a8ab-67ac1d17f0ea" />


(Note: `version = 2.6.0-31` in the same output refers to the ZeekControl tool itself, not Zeek.)

---

### 6. Where are the logs of Zeek stored

From the `config` command output:

\`\`\`
logdir = /opt/zeek/logs
\`\`\`

![config logdir output]

<img width="156" height="31" alt="image" src="https://github.com/user-attachments/assets/530919e0-4d0e-4df2-b64d-3634d5cb344c" />

# Part #4 – Using Zeek Scripts
With the help of written scripts, Zeek could provide more features to help you with your analysis. Let us turn to using a script to extract all files that were seen within the PCAP. Zeek scripts have the “.bro” (previously) or “.zeek” file extension.

Download the PCAP files found [here](https://malware-traffic-analysis.net/2018/05/24/index2.html) or found [here](https://drive.google.com/drive/folders/1xrK8rzY8QY8j6w3hIBPDEAcH0nqSCPmH?usp=sharing) and then use the command below to run Zeek against each PCAP file, but this time applying the script to the work of Zeek, which will extract all the files seen.

Password: [https://malware-traffic-a](https://malware-traffic-analysis.net/about.html)
[nalysis.net/about.html](https://malware-traffic-analysis.net/about.html) 

**Important Note:** It is recommended to create a directory for each pcap file before proceeding; otherwise, Zeek will overwrite the files.

**Within the pcap1 directory, run:**

`sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-in-AD-environment.pcap extract-all-files.zeek`

**Within pcap2 directory run:**

`sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-on-single-host.pcap`

## Deliverable #4.1 – After running the command, what changed in the directory?

**Before** running Zeek, the `pcap1` directory contained only the original capture file, `2018-05-24-Trickbot-infection-in-AD-environment.pcap` (about 20 MB):

<img width="630" height="153" alt="Screenshot 1 4 1 Before" src="https://github.com/user-attachments/assets/4754e5ae-024c-4841-bbc7-5c1eee0742ce" />

**After** running Zeek with the `extract-all-files.zeek` script, the directory changed in two ways:

<img width="751" height="381" alt="Screenshot 2 4 1 After" src="https://github.com/user-attachments/assets/d36f1c6c-7b6b-49f2-a8da-b3b62e9e4405" />

1. A new **`extract_files/`** directory was created, holding every file Zeek carved out of the network traffic.
2. Zeek generated **16 log files**: `conn.log`, `dce_rpc.log`, `dns.log`, `files.log`, `http.log`, `kerberos.log`, `ldap.log`, `ldap_search.log`, `ntlm.log`, `packet_filter.log`, `pe.log`, `smb_files.log`, `smb_mapping.log`, `ssl.log`, `weird.log`, and `x509.log`.

The extra logs for Kerberos, LDAP, NTLM, SMB, and DCE/RPC reflect the Active Directory traffic in this capture.

Listing the new folder shows the extracted files:

<img width="445" height="226" alt="Screenshot 3 4 1" src="https://github.com/user-attachments/assets/b9108308-bb20-4c50-b0b9-977321f545dc" />

Extracted files are named `extract-<timestamp>-<protocol>-<fuid>`, for example `extract-1527211358.985027-HTTP-FLJThI1Z4e87TuaiN4`. The protocol (`HTTP`, `SSL`, or `SMB`) shows how the file was transferred, and the last part is the file's unique ID (`fuid`).

---

## Deliverable #4.2 – How can we check what file types are extracted?

Run the Linux `file` command against the extracted files:

```bash
file extract_files/*
```

<img width="890" height="677" alt="Screenshot 4 4 2" src="https://github.com/user-attachments/assets/94466813-5435-4a76-a2f2-0d361e32622b" />


The output shows three kinds of extracted files:

| File type | What it is |
|---|---|
| `PE32 executable for MS Windows` | Windows executables. These include HTTP downloads (for example `FLJThI1Z4e87TuaiN4`) and two SMB transfers (`FioKWd26EHckMsuTrl` and `FRuqTQ3CFgDXjAuVj`) |
| `ASCII text` | Plain-text files, such as the responses from IP lookup sites |
| `Certificate, Version=3` | X.509 certificates pulled from TLS handshakes (the `SSL` files), which make up most of the list |

The `mime_type` column in `files.log` also shows what Zeek detected: `application/x-dosexec` for executables and `text/plain` for text.

---

## Deliverable #4.3 – How can we identify each file and where it was downloaded from?

Every extracted file has a **`fuid`** (file unique ID) in its name. The same ID appears in both `files.log` and `http.log`, which is how the logs are linked.

**Step 1 – `files.log`** lists each file's `fuid`, MIME type, and extracted filename:

```bash
cat files.log | zeek-cut fuid tx_hosts rx_hosts mime_type filename extracted
```

<img width="889" height="352" alt="Screenshot 5 4 3" src="https://github.com/user-attachments/assets/c542aeae-294d-4ece-a7b0-9090eaf3fcd6" />


The `tx_hosts` and `rx_hosts` columns are empty (`-`), so `files.log` doesn't say where each file came from. Two executables (`FioKWd26EHckMsuTrl` and `FRuqTQ3CFgDXjAuVj`) have `\\WINDOWS\\...` filenames, which means they were copied over SMB instead of downloaded over HTTP.

**Step 2 – `http.log`** has a `resp_fuids` column holding the same `fuid`, which ties each file to the server (`host`) and path (`uri`) it came from:

```bash
cat http.log | zeek-cut uid host uri resp_fuids
```

<img width="881" height="226" alt="Screenshot 6 4 3" src="https://github.com/user-attachments/assets/0dfd1a1b-7acd-40ee-a56e-0b667b529217" />

**Matching the two logs:**

| fuid | Type (files.log) | Host | URI |
|---|---|---|---|
| `FLJThI1Z4e87TuaiN4` | Windows executable | `caveaudelteatro.it` | `/traur.bin` |
| `F5YztMkOegOhDesjl` | text | `ip.anysrc.net` | `/plain/clientip` |
| `FHUMKM3s7TGzdoLkLa` | not identified | `185.157.46.136:8082` | `/ser0524/STALLINGS-PC_W617601...` |
| `FcvQNwoYDGS1gtnwf` | Windows executable | `92.53.67.105` | `/table.png` |
| `FIIoFg23FlpcC6ZLQ9` | Windows executable | `92.53.67.105` | `/toler.png` |
| `FYlbRpx48NboNaHD2` | text | `icanhazip.com` | `/` |
| `FpC0EA4hDPzhPWpPjf` | Windows executable | `92.53.67.105` | `/toler.png` |
| `FENT2s11yXznFTlNUc` | not identified | `185.157.46.136:8082` | `/lib231/DYNATUNING-DC_W617600...` |
| `FTSvmMIgdxEFCayx2` | Windows executable | `92.53.67.105` | `/table.png` |
| `FRgust3ZB6PIgfCYka` | Windows executable | `92.53.67.105` | `/toler.png` |
| `FW5dZ518ZZJgFDBxI` | Windows executable | `92.53.67.105` | `/worming.png` |
| `F1aP5f4B1V55jwtzXh` | Windows executable | `92.53.67.105` | `/toler.png` |
| `FkuKDf2u5Spmm6PPrg` | not identified | `185.157.46.136:8082` | `/lib231/DYNATUNING-DC_W617600...` |

**What this shows:**

- Files requested as `.png` (`table.png`, `toler.png`, `worming.png`) are actually Windows executables, so the file extension is disguised.
- `ip.anysrc.net` and `icanhazip.com` are public "what is my IP" services, which malware often queries after infecting a machine.
- The requests to `185.157.46.136:8082` include computer names in the path (`STALLINGS-PC`, `DYNATUNING-DC`), which looks like infected machines reporting in.
- `http.log` identifies where each HTTP download came from, and `files.log` identifies what each file is.

> ⚠️ These extracted files are real malware samples. They were only inspected with `file`, `ls`, and log analysis, and never opened or executed.

# Part #5 – Traffic Analysis using Zeek +Friends!
In this part of the lab, we will start doing some recon against our domain environment and see how we can discover this using Zeek and our other friends we installed in the previous lab. 

Task #1 - Clear Windows Event Logs
Before we start our discovery process, it is always better to clear the logs on the target system so it can help you focus on one threat at a time. In order to clear the Windows Event Logs, use the command below with administrator privileges (use cmd.exe). It is better to do this on all systems, but if you are focusing on one system only, then make sure that you do this step on that system. For example, run the command below on the GOAD-DC01 system.

## Deliverable #5.1 – Which Zeek files will you use to analyze the CrackMapExec traffic, and how?

### The activity generated

Using netexec from Kali (`10.2.10.120`), I ran an SMB sweep of the lab subnet:

```bash
sudo netexec smb 10.2.10.0/24 --generate-hosts-file hosts_file_GOAD
```

<img width="1200" height="155" alt="netexec" src="https://github.com/user-attachments/assets/2eaae8ff-b973-41b6-8ce1-5589bd8bf870" />


netexec found the GOAD domain controllers and servers, including KINGSLANDING (`10.2.10.10`), MEEREEN (`10.2.10.12`), CASTELBLACK (`10.2.10.22`), and BRAAVOS (`10.2.10.23`). Its output also reported SMB signing status and that null authentication was allowed on some hosts.

### Zeek log files generated

<img width="1128" height="101" alt="zeeklogs" src="https://github.com/user-attachments/assets/6242f69f-82e8-4b9e-a595-a197fcdf9eca" />

I analyzed the live logs in `/opt/zeek/logs/current`. These are the files I used and why:

| Log | Why I used it |
|---|---|
| `conn.log` | Shows every connection, so it shows the scan pattern |
| `ntlm.log` | Shows NTLM authentication activity on the SMB connections |
| `known_services.log` | Shows which services Zeek identified on which hosts |
| `weird.log` | Shows protocol anomalies caused by the scan traffic |

### 1. `conn.log` – the SMB sweep

```bash
cat conn.log | zeek-cut -d ts id.orig_h id.resp_h id.resp_p proto service conn_state | awk -F'\t' '$2=="10.2.10.120" && $4==445'
```

<img width="860" height="337" alt="Screenshot 1 Conn Log" src="https://github.com/user-attachments/assets/bbb15163-e6b5-4fa6-afc9-977e6cd84785" />

Every entry has the same source (`10.2.10.120`, the Kali machine), the same destination port (**445**, SMB), and a burst of connections within about two seconds (17:14:39 to 17:14:41). The destinations are different hosts: `10.2.10.10`, `.12`, `.22`, `.23`, `.200`, `.180`, and `.254`. One source hitting port 445 on many hosts in quick succession is the signature of an SMB sweep.

The connection states are `OTH` and `RSTRH`, not normal completed sessions. The tool opens a connection, negotiates just enough to fingerprint the host, and resets it. On the four domain hosts, the `service` column shows `gssapi,ntlm,smb`, which means Zeek saw the SMB negotiation and NTLM authentication handshake.

### 2. Number of hosts probed

```bash
cat conn.log | zeek-cut id.orig_h id.resp_h id.resp_p | awk '$1=="10.2.10.120" && $3==445 {print $2}' | sort -u | wc -l
```

<img width="776" height="85" alt="Screenshot 2 NumHost" src="https://github.com/user-attachments/assets/8a8ff94c-6d87-4be2-bbc4-41d253f0b856" />


Kali connected to **7 unique hosts** on port 445. netexec reported scanning 256 addresses, but Zeek only sees traffic that actually crossed the wire. Addresses with no live host never answer, so no TCP traffic is sent to them. The 7 figure is the live hosts that responded.

### 3. `ntlm.log` – authentication activity

```bash
cat ntlm.log | zeek-cut -d ts id.orig_h id.resp_h username domainname server_nb_computer_name success
```

<img width="733" height="157" alt="Screenshot 3 ntlm" src="https://github.com/user-attachments/assets/5075fae5-dd52-4cb9-9feb-00db192f9f39" />

There are four NTLM entries, all from `10.2.10.120`, one for each domain host: MEEREEN (`10.2.10.12`), KINGSLANDING (`10.2.10.10`), BRAAVOS (`10.2.10.23`), and CASTELBLACK (`10.2.10.22`). The `server_nb_computer_name` column shows the hostname each server revealed during the handshake, which is the same information netexec printed. The `username` and `domainname` fields are empty (`-`), so no credentials were supplied. This was an unauthenticated (null) NTLM negotiation used only to learn the host names. It matches netexec reporting null authentication as allowed on KINGSLANDING and MEEREEN.

### 4. `known_services.log` – services discovered

```bash
cat known_services.log | zeek-cut -d ts host port_num port_proto service
```

<img width="826" height="512" alt="Screenshot 5 Known" src="https://github.com/user-attachments/assets/52d73be7-9af5-4adb-8c9d-b662c84e8f73" />


For each of `10.2.10.10`, `.12`, `.22`, and `.23`, Zeek recorded port **445** with the services `GSSAPI`, `NTLM`, and `SMB`, and port **135** as `DCE_RPC`. A few seconds later there are extra entries for ports 445 and 135 with an empty service, which are follow-up connections where Zeek did not identify a protocol. This shows which services the scan found on each host.

### 5. `weird.log` – anomalies

```bash
cat weird.log | zeek-cut -d ts id.orig_h id.resp_h name
```

<img width="638" height="656" alt="Screenshot 4 wierdlog" src="https://github.com/user-attachments/assets/e0c420f1-8262-4aaa-8189-37c7005bfe14" />


Around 17:14:39 to 17:14:41, `weird.log` has many `active_connection_reuse` entries from `10.2.10.120` to `10.2.10.10`, `.12`, `.22`, `.23`, and `.200`. These line up with the scan timestamps and are consistent with the rapid repeated connections the tool makes. Entries earlier in the log involve internet addresses and are unrelated background traffic.

### Other observations

- `notice.log` contains only two `CaptureLoss::Too_Little_Traffic` notices (at 17:09:05 and 17:24:05). They are not related to the scan and only mean Zeek saw very little traffic at those moments.
- **`smb_mapping.log`, `smb_files.log`, and `dce_rpc.log` were not generated.** Without credentials, the tool only negotiates SMB and never connects to shares or makes RPC calls, so Zeek had nothing to log.

### Summary

`conn.log` proves the sweep (one source, port 445, many hosts, in a few seconds), `ntlm.log` and `known_services.log` show what the scan learned about each host without credentials, and `weird.log` shows the anomalies the repeated connections produced.

## Deliverable #5.2 – Windows Event Logs (GOAD-DC01 / KINGSLANDING)

These events were collected on KINGSLANDING (`10.2.10.10`) after the netexec scan from Kali (`10.2.10.120`). Auditing was enabled and the logs were cleared before the scan.

<img width="251" height="59" alt="image" src="https://github.com/user-attachments/assets/1dc6afdb-25f4-4986-bc92-94fbf7c22521" />

### Overview of events logged

```powershell
Get-WinEvent -LogName Security | Group-Object Id | Sort-Object Count -Descending | Select-Object Count,Name
```

<img width="956" height="204" alt="image" src="https://github.com/user-attachments/assets/ac31acf5-7999-4765-a8ee-c31a6331b73d" />


Since the log was cleared, the Security log contains these events:

| Event ID | Count | Meaning |
|---|---|---|
| 5156 | 1264 | Filtering Platform permitted a connection |
| 5158 | 292 | Filtering Platform permitted a bind to a local port |
| 4624 | 102 | Successful logon |
| 4672 | 100 | Special privileges assigned to a new logon |
| 4634 | 93 | Logoff |
| 4799 | 6 | Security-enabled local group membership enumerated |
| 1102 | 1 | Audit log cleared |
| 4662 | 1 | Operation performed on an object |

Most of these are normal domain controller background activity. Filtering by the Kali IP (`10.2.10.120`) narrows them to **10 Event 5156 and 2 Event 4624**:

<img width="843" height="175" alt="GetWinEvent" src="https://github.com/user-attachments/assets/0edc6ee2-8368-4185-a920-d3564a600453" />

### Network Connections (Event 5156)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=5156} | Where-Object { $_.Message -match '10\.2\.10\.120' } | Select-Object -First 3 | Format-List TimeCreated,Message
```

<img width="1005" height="711" alt="image" src="https://github.com/user-attachments/assets/58d1fb09-4de0-499b-ae8f-7d3322473cb0" />


Event 5156 records a connection permitted by the Windows Filtering Platform. The events show:

- **Direction:** Inbound
- **Source Address:** `10.2.10.120` (Kali)
- **Destination Address:** `10.2.10.10` (KINGSLANDING)
- **Destination Port:** `135` (RPC endpoint mapper), protocol `6` (TCP)
- **Application:** `\device\harddiskvolume1\windows\system32\svchost.exe` (PID 952)
- **Time:** 10/6/2026 5:33:21–5:33:22 PM

Each connection uses a different source port (`49154`, `49168`, and so on), which means separate connection attempts in rapid succession. This matches Zeek: `conn.log` showed the same source hitting many hosts, and `known_services.log` listed `DCE_RPC` on port 135 for these hosts.

### Null Sessions (Event 4624)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4624} | Where-Object { $_.Message -match '10\.2\.10\.120' } | Format-List TimeCreated,Message
```

<img width="1007" height="698" alt="image" src="https://github.com/user-attachments/assets/e613a8e5-c863-4711-8523-5dd2ae88e262" />


This is a null session. Key fields from the event:

- **Logon Type:** `3` (network logon)
- **Account Name / Domain:** `ANONYMOUS LOGON` / `NT AUTHORITY` (SID `S-1-5-7`)
- **Subject:** `S-1-0-0` with no account name, meaning no authenticated user initiated it
- **Source Network Address:** `10.2.10.120`
- **Workstation Name:** blank
- **Logon Process / Authentication Package:** `NtLmSsp` / `NTLM`, package name `NTLM V1`
- **Time:** 10/6/2026 5:33:21 PM

An anonymous network logon over NTLM from the Kali IP is the Windows side of the unauthenticated SMB/NTLM handshake that Zeek's `ntlm.log` showed, where `username` and `domainname` were empty. It also matches netexec reporting `Null Auth:True` for KINGSLANDING. `NTLM V1` is a weak, legacy protocol version, which is a finding in itself.

### User Enumeration

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4798,4799,4661,4662} | Select-Object -First 5 | Format-List TimeCreated,Id,Message
```

<img width="1009" height="672" alt="image" src="https://github.com/user-attachments/assets/aa0132e9-b462-45f8-82ae-aa7094aefea3" />


No user enumeration events (4798, 4776) were generated by this scan. The Security log does contain six Event 4799 entries (local group membership enumerated, for example `Backup Operators` and `Administrators`). They were run by the machine account `KINGSLANDING$` through `svchost.exe` at 5:47 PM, and they contain no source IP. They are routine system activity, not enumeration from Kali.

This fits the scan type: netexec only did an unauthenticated SMB discovery sweep and never queried accounts or groups. Zeek agrees, since `ntlm.log` had no usernames and `smb_mapping.log` and `dce_rpc.log` were never created.

### Weird User Logon/Logoff

The filter on the Kali IP shows only two logon events, and no failed logons (4625) were logged. Searching for 4798, 4799, 4661, 4662, 4776, 4625, 4634, 4647, 4648, and 4672 mentioning `10.2.10.120` returned nothing:

<img width="1004" height="62" alt="image" src="https://github.com/user-attachments/assets/f6aa02ee-53c4-4b29-821f-bb59a1a28a4a" />

(Several of those events don't record a source IP, so that filter can't prove they didn't occur. That's why the overall counts above matter.)

The anonymous logon in the null session section is the only unusual logon tied to Kali: a network logon with no username and no workstation name. The overall counts of 102 logons, 93 logoffs, and 100 special-privilege logons (4672) are normal for a domain controller and can't be tied to the scan.

### Other Findings

- **Event 1102 (audit log cleared):** one entry confirms the log was cleared at the start. It also shows how an attacker clearing logs would be detected.
- **Event 5158 (292):** port binds, routine background activity.
- **NTLM V1 in use** by the anonymous logon, which indicates weak authentication settings.
- **Event 4662 (1):** an operation on a directory object. The details weren't tied to Kali.

### Correlation with Zeek

The same activity shows up in both tools:

| Source | Evidence |
|---|---|
| Zeek `conn.log` | `10.2.10.120` to `10.2.10.10` and other hosts on port 445 |
| Zeek `known_services.log` | `DCE_RPC` on port 135, `SMB`/`NTLM`/`GSSAPI` on port 445 |
| Zeek `ntlm.log` | NTLM exchange with empty username |
| Windows 5156 | Inbound connection from `10.2.10.120` to port 135 |
| Windows 4624 | `ANONYMOUS LOGON` over NTLM from `10.2.10.120` |

### Additional Evidence – Second Sweep (Archived Logs)

I ran the netexec sweep twice, at 17:14 and at 17:33. Zeek rotates its logs every hour, so the finished logs were moved from `current` into the dated archive folder `/opt/zeek/logs/2026-10-06`. I read them from there with `zcat`. The second sweep (17:33) matches the Windows events collected in Deliverable 5.2.

**`conn.log` – both sweeps**

```bash
cd /opt/zeek/logs/2026-10-06
zcat conn.17*.log.gz | zeek-cut -d ts id.orig_h id.resp_h id.resp_p proto service conn_state | awk -F'\t' '$2=="10.2.10.120" && $4==445'
```

<img width="891" height="615" alt="image" src="https://github.com/user-attachments/assets/8d49e75c-7f24-4fb4-80ca-ad94ba87bebe" />

The output shows two bursts of port 445 traffic from `10.2.10.120`: the first at 17:14:39 to 17:14:41 and the second at 17:33:50 to 17:33:52. Both bursts hit the same hosts (`10.2.10.10`, `.12`, `.22`, `.23`, `.200`, `.180`, and `.254`) with the same connection states, so the second run produced the same pattern as the first.

**`conn.log` – second sweep only**

<img width="889" height="353" alt="image" src="https://github.com/user-attachments/assets/d785ad5d-ad1b-4b5f-8d6c-646eab32062b" />


This view is filtered to the 17:33 sweep. The four domain hosts (`10.2.10.10`, `.12`, `.22`, `.23`) show `gssapi,ntlm,smb` in the service column, which means Zeek saw the SMB negotiation and NTLM handshake on each.

**`ntlm.log` – both sweeps**

```bash
zcat ntlm.17*.log.gz | zeek-cut -d ts id.orig_h id.resp_h username domainname server_nb_computer_name success
```

<img width="710" height="185" alt="image" src="https://github.com/user-attachments/assets/46a4ea06-7750-4781-b2f2-d24571514ec9" />


There are eight NTLM entries, four per sweep, all from `10.2.10.120` to MEEREEN, KINGSLANDING, BRAAVOS, and CASTELBLACK. The `username` and `domainname` fields are empty in every entry, so no credentials were sent.

**`known_services.log`**

```bash
zcat known_services.17*.log.gz | zeek-cut -d ts host port_num port_proto service
```

<img width="570" height="392" alt="image" src="https://github.com/user-attachments/assets/57a12308-86fd-46d5-bdc2-d8a93b3329ca" />


Only the first sweep (17:14) appears here. Zeek records a given host, port, and service once rather than on every connection, so the second sweep did not add new entries.

**Correlation with Windows**

Windows logged the connections to KINGSLANDING at 5:33:21 to 5:33:22 PM, and Zeek logged the second sweep at 17:33:50. That is about 28 seconds apart, most likely clock drift between the DC and the Kali machine. The activity lines up in both tools.

## Deliverable #5.3 – Which Zeek files will you use to analyze the nmap traffic, and how?

### The activity generated

From Kali (`10.2.10.120`) I ran a full TCP port scan with service detection and default scripts against the lab hosts and the Windows 11 machine:

```bash
sudo nmap -Pn -p- -sC -sV -oA full_scan_goad 10.2.10.10-12 10.2.10.22-23 10.2.10.200
```

<img width="890" height="225" alt="image" src="https://github.com/user-attachments/assets/34197fc4-6e73-4604-a026-1767bcb6b2a4" />


The scan covered 6 IP addresses, found 5 hosts up, and took 1526.54 seconds (about 25 minutes). `10.2.10.200` (Windows 11) was up, but all 65535 TCP ports were filtered with no response, so its firewall drops everything.

<img width="408" height="45" alt="image" src="https://github.com/user-attachments/assets/a537af4e-64bc-468d-b7f3-d7514a96f90e" />


The scan saved `full_scan_goad.nmap`, `full_scan_goad.gnmap`, and `full_scan_goad.xml`.

### Zeek log files

Zeek rotates logs every hour, and the scan crossed the 19:00 rotation, so the traffic is split between the archive folder `/opt/zeek/logs/2026-10-06` and `/opt/zeek/logs/current`. I combined both so nothing was missed.

<img width="887" height="629" alt="ConnArchive" src="https://github.com/user-attachments/assets/c60cf22f-5f93-4e27-8984-daa67c07cd22" />


| Log | Why I used it |
|---|---|
| `conn.log` | Records every connection, so it shows the scan pattern and its scale |
| `weird.log` | Records protocol anomalies caused by scan traffic |
| `ntlm.log` | Records NTLM authentication attempts triggered by the SMB scripts |
| `notice.log` | Records anything Zeek flagged as notable |
| `ssl.log`, `ssh.log`, `http.log` | Record service-level probing by `-sC -sV` (only if present) |

<img width="884" height="559" alt="image" src="https://github.com/user-attachments/assets/d808f3e5-a042-4b66-8efc-faec3e85476f" />

<img width="796" height="88" alt="image" src="https://github.com/user-attachments/assets/7cd56079-4055-4be6-a858-9b5cc54c876d" />


### 1. `conn.log` – connections per target host

```bash
(zcat conn.18*.log.gz conn.19*.log.gz; cat /opt/zeek/logs/current/conn.log) | zeek-cut id.orig_h id.resp_h | awk '$1=="10.2.10.120"{print $2}' | sort | uniq -c | sort -rn
```

<img width="907" height="363" alt="image" src="https://github.com/user-attachments/assets/c0dfa052-2822-45fe-a4fe-3a8da3568d8e" />

<img width="741" height="353" alt="image" src="https://github.com/user-attachments/assets/365aa269-e570-4506-9c92-5204ee371d49" />


Kali opened roughly ____ connections to `10.2.10.10`, ____ to `10.2.10.12`, ____ to `10.2.10.22`, ____ to `10.2.10.23`, and ____ to `10.2.10.200`. A full `-p-` scan tries all 65,535 ports on each target, so one source producing tens of thousands of connections to each host is the signature of a port scan. The CrackMapExec sweep, by comparison, made a handful of connections to port 445 only.

<img width="866" height="321" alt="image" src="https://github.com/user-attachments/assets/8dd8866f-1776-4078-9ac4-ed20a6ef8d20" />


### 2. `conn.log` – connection state mix

```bash
(zcat conn.18*.log.gz conn.19*.log.gz; cat /opt/zeek/logs/current/conn.log) | zeek-cut conn_state | sort | uniq -c | sort -rn
```

> **PASTE `5.3-conn-state.png` HERE**

The most common states are ____ (____ connections) and ____ (____ connections). `S0` means a SYN was sent and nothing came back, and `REJ` means the connection was rejected. Because most scanned ports are closed or filtered, failed or unanswered states dominate, unlike normal traffic where most connections complete.

### 3. Windows 11 (`10.2.10.200`)

```bash
(zcat conn.18*.log.gz conn.19*.log.gz; cat /opt/zeek/logs/current/conn.log) | zeek-cut id.resp_h conn_state | awk '$1=="10.2.10.200"' | sort | uniq -c
```

Nmap reported every port on this host as filtered. Zeek agrees: the connections to `10.2.10.200` are almost entirely `____`, meaning SYN packets that never received a reply. This is what a host-based firewall silently dropping traffic looks like on the wire.

### 4. Service logs

<img width="707" height="101" alt="image" src="https://github.com/user-attachments/assets/7b144958-a57b-4fc8-a573-47dfaae6c018" />


The NTLM log shows ____. The `-sC` scripts negotiate SMB and NTLM on the domain hosts, so entries from `10.2.10.120` to the domain hosts are expected. Empty `username` fields mean no credentials were supplied.

The most common anomalies are ____, produced by the large volume of half-open and reset connections.

The notice log shows ____.

If a log is not in the folder, that traffic was not seen. For example, `smb_mapping.log` and `dce_rpc.log` were absent during the unauthenticated netexec run.

### Summary

`conn.log` proves the scan through volume (____ connections from one source), breadth (all ports on each host), and state (mostly failed or unanswered connections). `weird.log` and `ntlm.log` show the side effects, and the Windows 11 result shows a fully filtered host. This is very different from the CrackMapExec sweep: a few connections to one port over about two seconds.

---

## Deliverable #5.4 – Windows Event Logs for the nmap scan (KINGSLANDING)

The Security log was cleared at 6:17 PM before the scan, so the events below come from the nmap activity. All commands were run in an admin PowerShell on KINGSLANDING (`10.2.10.10`).

<img width="597" height="610" alt="image" src="https://github.com/user-attachments/assets/3e562818-1255-4611-a635-cb9dfed1ed70" />


### Overview of events logged

```powershell
Get-WinEvent -LogName Security | Group-Object Id | Sort-Object Count -Descending | Select-Object Count,Name
```

<img width="1007" height="221" alt="image" src="https://github.com/user-attachments/assets/d3d07294-c48b-4b24-b568-a202da61495c" />


| Event ID | Count | Meaning |
|---|---|---|
| 5156 | ____ | Filtering Platform permitted a connection |
| 5158 | ____ | Filtering Platform permitted a bind |
| 4624 | ____ | Successful logon |
| ____ | ____ | ____ |

Compared with the netexec run (1,264 Event 5156 across the whole session), the full port scan produced ____ Event 5156 entries.

### Network Connections (Event 5156)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=5156} | Where-Object { $_.Message -match '10\.2\.10\.120' } | Measure-Object
```

<img width="1012" height="623" alt="image" src="https://github.com/user-attachments/assets/c12190c9-ac7c-42f4-afd4-dfffd2807eca" />


```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=5156} | Where-Object { $_.Message -match '10\.2\.10\.120' } | Select-Object -First 3 | Format-List TimeCreated,Message
```

<img width="1006" height="700" alt="image" src="https://github.com/user-attachments/assets/bf3c2319-536b-4646-bae6-cf399c2c4f5f" />


Windows logged ____ permitted connections from `10.2.10.120`. The sample events show an inbound connection from source address `10.2.10.120` to `10.2.10.10` on destination port ____, handled by `____` (the Application Name field), at ____. Each event has a different source port, which is consistent with rapid scanning. Nmap only gets through on ports where a service is listening, and the 5156 events show those.

### Null Sessions (Event 4624)

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4624} | Where-Object { $_.Message -match 'ANONYMOUS LOGON' -and $_.Message -match '10\.2\.10\.120' } | Select-Object -First 3 | Format-List TimeCreated,Message
```

<img width="1011" height="690" alt="image" src="https://github.com/user-attachments/assets/11cc6457-1312-4b70-b636-1e5650063778" />


(If this returned nothing, write: "No anonymous logons from `10.2.10.120` were recorded during the nmap scan," and explain that the `-sC` SMB scripts may not have completed an anonymous logon.)

If events appear, the key fields are Logon Type ____, Account Name `ANONYMOUS LOGON`, Source Network Address `10.2.10.120`, and Authentication Package ____. This is the same null-session pattern seen in 5.2.

### User Enumeration

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4798,4799,4661,4662,4776} -ErrorAction SilentlyContinue | Select-Object -First 5 | Format-List TimeCreated,Id,Message
```

<img width="1006" height="671" alt="image" src="https://github.com/user-attachments/assets/967a272a-36ae-4770-977a-bcd9f46c3fb8" />


(Check the message fields. Only attribute an event to the scan if the source is Kali. Events run by `KINGSLANDING$` through `svchost.exe` with no Kali IP are routine system activity, as in 5.2.)

My finding: ____.

### Comparison with the CrackMapExec run (5.2)

| | CrackMapExec (5.2) | nmap (5.4) |
|---|---|---|
| Event 5156 from Kali | 10 | ____ |
| Anonymous logons (4624) | 2 | ____ |
| User enumeration | none tied to Kali | ____ |

# Part #6 – Reflection

Zeek basics: it converts packets into protocol logs (conn.log, dns.log, files.log, and so on) that link together by IDs. It can analyze a pcap or watch live traffic, and scripts add features like extracting files from traffic.
Malware analysis: the extraction script pulled real files out of the Trickbot capture. Matching files.log to http.log showed which server sent each file, including executables disguised as .png files.
netexec was quiet: a few seconds of SMB traffic to 7 live hosts with no credentials. The Windows side logged it as network connections (Event 5156) and an anonymous logon (Event 4624).
nmap was loud: tens of thousands of connections per host over about 25 minutes, mostly failed or unanswered, which is the classic port scan signature.
Why both views matter: Zeek sees the traffic from the network, and Windows logs show what the host recorded. Together they confirm the same activity.
Practical lessons: logs rotate hourly, clocks drift between machines, and an empty result needs a check that your filter didn't hide the data. Back up evidence before cleanup.











