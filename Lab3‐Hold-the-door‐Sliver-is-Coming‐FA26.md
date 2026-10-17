## Framework. 

The lab contains several tasks that will help you to understand C2 frameworks and how we can take advantage of their capabilities when conducting a red team or breach and attack simulation. The goal is to understand the different Tactics, Techniques, and Procedures (TTPs) used by threat actors so we can build better detection capabilities.


## Objectives

**In today’s hands-on labs, you will perform the following:**

* Task #1 — Working with Sliver
* Task #2 — Creating and Using Implants
* Task #3 — Interacting with Our Sessions
* Task #4 — PPID Spoofing
* Task #6 — Process Injection
* Task #7 — Reflection


## Outcomes

**At the end of these tasks, you should be able to:**

* Deploy a Sliver C2 framework
* Perform different Process Injection, PPID Spoofing, Migration, etc
* Understand and update the Sysmon configuration to whitelist and monitor events
* Perform network investigations using Zeek logs


## Requirements

For this lab, I assume you have an up-and-running Ubuntu Linux and a Kali Linux system.

### Virtual Machines:
 
* GOAD Windows VMs
* Kali Linux = 10.2.10.181 (Double check, your machines may have different IPs)
* Ubuntu Server = 10.2.10.207

## Task #1  — Working with Sliver

Let’s first start by installing Sliver C2 on our Kali Linux system. This can be done using the apt package manager to install Sliver.

`sudo apt install sliver`

Note: May need to run sudo apt update --fix-missing first if the install fails.

On your Kali system, open a terminal and prepare at least two tabs. We will be using one tab to access the Sliver server and another for the Sliver client.

**1.1. Starting Sliver**

One of your open tabs, run the command below.

`sliver-server`

This should run the Sliver C2 server and welcome you with a message similar to the message seen in figure 1.1 below.

<img width="484" height="271" alt="image" src="https://github.com/user-attachments/assets/0b9d82ba-b0b6-46a2-a0ca-26015562c305" />

Now before we have our first operator connect to the server, we need to enable the multi-player mode on the Sliver server. This can be done using the “multiplayer” command as seen below.

`[server] multiplayer`

Now if we run the jobs command we should be able to see that our server is ready and operators can start connecting to the server. Similar to your results could be seen in figure 1.2 below.


# Deliverable #1.1 - What is the protocol and port number that the server is running on?

<img width="312" height="136" alt="image" src="https://github.com/user-attachments/assets/a7474ce5-e67d-4601-8a86-35511d7a353c" />

**1.2. New Client**

Now if you go to another tab and run the Sliver client, it should not be able to connect to the server yet. We need to define a new operator as seen below and figure 1.3.

`[server] sliver > new-operator -n forsec --permissions all -l 10.2.10.XXX`

Note: Make sure to change the IP address to your kali machine IP address. 













