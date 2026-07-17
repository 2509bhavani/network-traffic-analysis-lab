# Findings

## Overview

Throughout this project, I explored different networking concepts and security tools to understand how network communication works. Instead of only learning the theory, I performed practical exercises and analyzed the results.

This section summarizes the important observations I made during the project.

---

## Linux

While learning Linux, I became comfortable using the terminal to navigate directories, create files, manage folders, and check system information. This helped me perform all the practical tasks in the later stages of the project.

---

## Networking

I learned that every device connected to a network communicates using an IP address. I also understood the importance of ports and protocols in network communication.

Some of the protocols I explored were:

- HTTP
- HTTPS
- DNS
- ARP
- ICMP
- SSH

Understanding these protocols made packet analysis much easier.

---

## Nmap

Using Nmap helped me understand how network scanning works.

Some important observations were:

- Open ports reveal which services are running on a system.
- Service detection provides information about software running on each port.
- OS detection estimates the operating system using fingerprinting techniques.
- NSE scripts provide additional information about a target.

I also understood why Nmap is commonly used for reconnaissance during security assessments.

---

## Wireshark

Wireshark gave me a better understanding of network communication by allowing me to inspect live packets.

Some observations include:

- HTTP traffic can be read because it is not encrypted.
- HTTPS traffic is encrypted using TLS.
- DNS resolves domain names into IP addresses.
- ICMP packets are generated during ping requests.
- ARP helps devices find MAC addresses on the local network.
- SSH traffic is encrypted and cannot be read like HTTP traffic.

---

## Comparing Normal Traffic and Nmap Traffic

One of the most interesting observations during this project was comparing normal browsing traffic with Nmap scan traffic.

Normal browsing generated only the packets required to communicate with a website.

Nmap scanning generated packets across multiple ports within a short period of time, making the traffic pattern noticeably different.

This helped me understand how security analysts can identify reconnaissance activity.

---

## Overall Findings

By completing this project, I developed a better understanding of:

- Linux fundamentals
- Network communication
- Common network protocols
- Network scanning
- Packet analysis
- Security monitoring concepts

This project gave me practical experience with tools that are commonly used in cybersecurity.
