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















