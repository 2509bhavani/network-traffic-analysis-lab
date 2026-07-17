# Wireshark

## Overview

After learning how network communication works, I started using Wireshark to capture and analyze network traffic. Wireshark helped me understand how different protocols work and how data travels between devices.

Instead of only reading about networking concepts, I was able to see real packets and understand what happens behind the scenes when we browse websites or communicate over a network.

---

## What I Practiced

During this section, I learned how to:

- Capture live network traffic
- Select the correct network interface
- Apply display filters
- Analyze different network protocols
- Compare normal browsing traffic with Nmap scanning traffic

---

## Starting Wireshark

I opened Wireshark in Kali Linux and selected the active network interface to start capturing packets.

After starting the capture, I generated different types of network traffic and analyzed them one by one.

---

## HTTP Analysis

To generate HTTP traffic, I started a local Python web server.

Command Used

```
python3 -m http.server 8000
```

Then I opened:

```
http://127.0.0.1:8000
```

in Firefox.

### What I Observed

- HTTP GET Request
- HTTP Response
- Source IP Address
- Destination IP Address
- Source Port
- Destination Port

Since HTTP is not encrypted, I was able to read the request information directly in Wireshark.

---

## HTTPS / TLS Analysis

Next, I visited websites that use HTTPS.

### What I Observed

Unlike HTTP, HTTPS traffic was encrypted.

I observed:

- TLS Handshake
- Client Hello
- Server Hello
- Certificate Exchange

This helped me understand how HTTPS protects communication.

---

## DNS Analysis

Every time I visited a website, I observed DNS queries and responses.

### What I Learned

DNS converts a domain name into an IP address before communication begins.

I learned how to identify DNS packets and understand their purpose.

---

## ICMP Analysis

I generated ICMP packets using the ping command.

Command Used

```
ping google.com
```

### What I Observed

- Echo Request
- Echo Reply

This helped me understand how devices check network connectivity.

---

## ARP Analysis

I captured ARP packets and observed how devices discover the MAC address of another device on the same network.

I learned the difference between:

- ARP Request
- ARP Reply

---

## SSH Analysis

I also explored SSH traffic.

Although SSH traffic is encrypted, I was able to observe the initial connection and handshake process.

I learned that SSH normally uses port 22.

---

## Comparing Normal Traffic and Nmap Traffic

One of the most interesting parts of this project was comparing normal browsing traffic with Nmap scanning traffic.

### Normal Traffic

- Requests are generated only when needed.
- Communication follows a normal client-server pattern.

### Nmap Scan

- Multiple ports are scanned quickly.
- Large number of packets are generated.
- Easy to identify unusual scanning behaviour.

This comparison helped me understand how security analysts identify reconnaissance activity.

---

## Filters Used

During packet analysis, I used the following Wireshark filters:

```
http

dns

icmp

arp

tls

ssh
```

These filters made it easier to analyze specific protocols.

---

## What I Learned

This section gave me practical experience in analyzing network traffic.

I learned how different protocols work, how encrypted and unencrypted traffic differ, and how packet analysis helps security analysts investigate network activity.

---

## Key Takeaways

- Learned to capture live network traffic.
- Analyzed HTTP and HTTPS communication.
- Understood DNS queries and responses.
- Observed ICMP and ARP packets.
- Compared normal traffic with Nmap scanning traffic.
- Became comfortable using Wireshark filters.

---

## Screenshots

The screenshots related to Wireshark are available in:

```
screenshots/wireshark/
```
