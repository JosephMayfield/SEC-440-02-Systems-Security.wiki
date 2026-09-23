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












