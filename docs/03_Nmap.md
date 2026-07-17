# Nmap

## Overview

After learning the basics of networking, I started using Nmap to understand how network scanning works. Nmap is one of the most commonly used tools in cybersecurity for discovering hosts, identifying open ports, detecting running services, and gathering information about a target system.

During this project, I practiced different Nmap scans on my own Kali Linux machine and understood what information each scan provides.

---

## What I Practiced

In this section, I learned how to:

- Scan a target system
- Identify open ports
- Detect running services
- Perform operating system detection
- Use Nmap Scripting Engine (NSE)
- Understand the scan results

---

## Basic Scan

I started with a basic scan on my local machine.

Command Used

```
nmap 127.0.0.1
```

This command scans the target and displays the open ports.

### What I Observed

- Open ports
- Port numbers
- Service names
- Scan completion time

---

## Service Detection

Next, I learned how to detect the service running on an open port.

Command Used

```
sudo nmap -sV 127.0.0.1
```

This scan provides information about the software running behind each open port.

### What I Observed

- Service names
- Service versions
- Additional service information

This type of scan helps security professionals identify outdated or vulnerable services.

---

## Operating System Detection

I then learned how Nmap can identify the operating system of a target.

Command Used

```
sudo nmap -O 127.0.0.1
```

### What I Observed

The output displayed:

- Device Type
- Running Operating System
- OS Details
- OS CPE

This gave me an idea of how operating system fingerprinting works.

---

## Nmap Scripting Engine (NSE)

NSE allows Nmap to run scripts for gathering additional information about a target.

Command Used

```
sudo nmap --script default 127.0.0.1
```

### What I Observed

The scripts collected extra information about the target services.

I understood that NSE can be used for:

- Information gathering
- Security checks
- Service enumeration
- Vulnerability detection

---

## Difference Between Normal Traffic and Nmap Scan

I captured both normal browsing traffic and Nmap scan traffic using Wireshark.

I observed that:

- Normal browsing generates regular HTTP and HTTPS packets.
- Nmap sends packets in a specific pattern while scanning ports.
- Nmap traffic is easier to identify because multiple ports are contacted within a short period.

Understanding this difference helped me see how security monitoring tools can detect reconnaissance activity.

---

## Commands Practiced

```
nmap 127.0.0.1

sudo nmap -sV 127.0.0.1

sudo nmap -O 127.0.0.1

sudo nmap --script default 127.0.0.1
```

---

## What I Learned

This section helped me understand how attackers and security professionals use Nmap to collect information about systems.

I learned how to identify open ports, detect running services, identify operating systems, and use NSE scripts for additional information gathering.

These concepts are useful for both penetration testing and security monitoring.

---

## Key Takeaways

- Learned the basics of network scanning.
- Understood the purpose of different Nmap scans.
- Practiced service detection and OS detection.
- Learned how NSE extends the capabilities of Nmap.
- Compared normal traffic with scanning traffic using Wireshark.

---

## Screenshots

The screenshots related to Nmap are available in:

```
screenshots/nmap/
```
