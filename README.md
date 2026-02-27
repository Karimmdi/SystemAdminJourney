# My First Two Days Exploring Linux (Command History Summary)

Over the past two days, I explored the Linux filesystem, system utilities, logging, package management, and command‑line tools. My goal was to build foundational sysadmin habits through hands‑on practice.

---

## 1. Basic Shell Navigation & System Awareness
I practiced the essential navigation and introspection commands:

- `ls`, `ls -la` — listing files and permissions  
- `pwd` — seeing my current directory  
- `cd` — moving around directories  
- `whoami` — checking my active user  
- `hostname` — checking the system hostname  
- `date`, `uptime` — checking system time and uptime  

I also explored important system directories:

- `/etc`, `/opt`, `/var`, `/bin`, `/sbin`, `/tmp`, `/proc`, `/home`

This helped me understand the Linux filesystem hierarchy and what each directory is used for.

---

## 2. Package Management with APT
I used APT to update, upgrade, search for, and install packages:

- `sudo apt update`  
- `sudo apt upgrade -y`  
- `apt search <package>`  
- `sudo apt install tree curl vim htop neofetch`  
- `sudo apt purge htop`  

These commands helped me understand how software installation and updates work on Debian/Ubuntu systems.

---

## 3. Viewing & Editing Files
I used multiple tools to read and modify files:

- `cat`, `head`, `tail`, `less`  
- Opened `/etc/os-release`, `/etc/hostname`, log files, and text files  
- Edited files with `nano` and `vim`  
- Explored `~/.ssh/authorized_keys`

This helped me get comfortable with Linux text editors and file inspection.

---

## 4. Viewing Logs & System Diagnostics
I read and inspected logs using several methods:

- `cat /var/log/syslog`  
- `head /var/log/syslog`  
- `tail /var/log/syslog`  
- `tail -f /var/log/syslog`  
- `less /var/log/syslog`

I also checked running SSH processes:

- `ps aux | grep ssh`

This was my first exposure to system debugging and log monitoring.

---

## 5. Command Discovery & Manual Pages
I explored how Linux tells me what commands do:

- `man <command>`  
- `man -k <keyword>` — search manual index  
- `which`, `type`, `command -v` — find command locations  
- `help <command>` — built‑in shell help  

This taught me how to self‑learn commands using system documentation.

---

## 6. System Monitoring Tools
I installed and tested:

- `htop` — process viewer  
- `neofetch` — system info  
- `uptime` — basic load monitoring  

These gave me insight into system resources and processes.

---

## 7. SSH & `~/.ssh` Directory
I navigated to my SSH configuration and keys:

- `cd ~/.ssh`  
- `nano authorized_keys`  
- Listed files in `.ssh`  

This is part of learning SSH key‑based authentication — critical for sysadmin work.

---

## Overall Learning Outcome
In these two days, I built strong foundational habits in:

- Navigating Linux systems  
- Reading logs and monitoring processes  
- Using man pages and discovering commands  
- Managing packages with APT  
- Editing files with vim/nano  
- Exploring core system directories  
- Understanding SSH setup and keys  
- Practicing safely and learning from mistakes  

This command history reflects real curiosity and hands‑on exploration — exactly how a beginner grows into a sysadmin.

---

## Next Steps
- Learn `journalctl` for systemd logs: `journalctl -xe`, `journalctl -u ssh`  
- Practice permissions & ownership (`chmod`, `chown`, `umask`)  
- Strengthen `grep`, pipes, and filtering  
- Try a small bash script to automate a routine task  
- Continue SSH hardening (key‑only auth, disable password login)  

---

Some command to find your system specs
# This command will show you the information about your CPU
´Note that lscpu alone shows broad info for your cpu, but command below shows cpu model
, cores etc..
- lscpu | grep -E "^(CPU\(s\)|Model name)"

CPU(s):                                  2
Model name:                              AMD Ryzen 9 7950X3D 16-Core Processor

# This command shows the amount of RAM and usage
-  free -h
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       501Mi       3.2Gi       1.5Mi       306Mi       3.3Gi
Swap:          3.8Gi

# This command shows your disk space
- lsblk
NAME                      MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0                       7:0    0  63.8M  1 loop /snap/core20/2717
loop1                       7:1    0  48.1M  1 loop /snap/snapd/25935
loop2                       7:2    0 336.1M  1 loop /snap/code/226
sda                         8:0    0   200G  0 disk
├─sda1                      8:1    0     1M  0 part
├─sda2                      8:2    0     2G  0 part /boot
└─sda3                      8:3    0   198G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0    99G  0 lvm  /
sr0                        11:0    1   3.2G  0 rom



*Generated from my shell history as part of Week 2 in my Network/System Administrator learning plan.*
