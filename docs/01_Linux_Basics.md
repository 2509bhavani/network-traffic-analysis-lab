# Linux Basics

## Overview

Linux is one of the most important operating systems in cybersecurity because most security tools run on Linux. I used Kali Linux throughout this project to understand basic Linux commands and become comfortable working in the terminal.

Instead of only reading about Linux, I practiced each command and understood how it works. These commands later helped me while using tools like Nmap, Wireshark, and Suricata.

---

## What I Practiced

During this section, I learned how to:

- Navigate between directories
- Create and delete files and folders
- View hidden files
- Check the current directory
- View IP address information
- Check open ports
- Test network connectivity

---

## Commands Used

### Check Current Directory

```
pwd
```

This command shows the current directory.

---

### List Files

```
ls
ls -a
ls -l
```

I used these commands to view files, hidden files, and detailed information about files.

---

### Change Directory

```
cd
cd ..
cd ~
```

These commands helped me move between directories.

---

### Create a Folder

```
mkdir LinuxPractice
```

This command creates a new directory.

---

### Create a File

```
touch sample.txt
```

This command creates an empty file.

---

### View File Content

```
cat sample.txt
```

This command displays the content of a file.

---

### Check IP Address

```
ip addr
```

This command shows the available network interfaces and IP addresses.

---

### Check Listening Ports

```
ss -tuln
```

This command displays the ports that are currently listening on the system.

---

### Test Internet Connectivity

```
ping google.com
```

This command checks whether the system can communicate with another host.

---

## What I Learned

After completing this section, I became comfortable using the Linux terminal. I learned how to move between directories, manage files, check network information, and understand basic Linux commands. These skills helped me perform the networking and packet analysis tasks in the later stages of this project.

---

## Screenshots

The screenshots for this section are available in the `screenshots/linux/` folder.
