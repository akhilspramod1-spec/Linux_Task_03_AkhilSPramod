# Linux_Task_03_AkhilSPramod
Linux Task 03: Process Management, System Monitoring & Basic Shell Scripting
Name: Akhil  

---
Objective
Understand how Linux manages processes, monitors system resources, and automates tasks using shell scripts — essential skills for Linux Administrators, SOC Analysts, and Cyber Security Professionals.
---
Table of Contents
Part A – Process Monitoring

Part B – Process Management

Part C – System Monitoring

Part D – Service Monitoring

Part E – Shell Scripting

Part F – Security Monitoring Challenge

Part G – Mini SOC Activity

Folder Structure

---

### Part A: Process Monitoring
Commands Run
```bash
ps
ps aux
top
htop
```
> If `htop` is not installed:
> ```bash
> sudo apt install htop
> ```
---
Q1: What is a Process?
A process is a running instance of a program. When you execute any command or application in Linux, the OS creates a process for it. Each process has its own memory space, system resources, and execution context.
A process goes through multiple states during its lifetime:
Running (R): Actively using the CPU
Sleeping (S): Waiting for an event or I/O
Stopped (T): Paused, usually by a signal
Zombie (Z): Finished execution but not yet removed from the process table
Processes can be:
Foreground: Attached to the terminal (e.g., a command you type)
Background: Running independently (e.g., daemons, services)
---
Q2: What is a PID?
PID stands for Process ID — a unique integer assigned by the Linux kernel to every running process. It is used to identify and manage processes.
Key PIDs:
PID	Description
1	`systemd` (or `init`) — the first process started by the kernel; all other processes are its children
2	`kthreadd` — manages kernel threads
>2	User and system processes
The PPID (Parent Process ID) identifies which process spawned the current one. You can view it with:
```bash
ps -f
```
---
Q3: Which process is consuming the most CPU?
Using `top` or `ps aux --sort=-%cpu | head -5`:
Typically on a fresh Kali/Ubuntu system, `Xorg`, `gnome-shell`, or a browser process will top CPU usage. In `top`, press `P` to sort by CPU.
Example output (ps aux sorted by CPU):
```
USER       PID  %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root      1234  12.3  2.1  512000 85000 tty7    Ssl  09:00   1:23 /usr/lib/xorg/Xorg
student   2345   8.1  3.5  900000 140000 ?      Sl   09:05   0:45 /usr/bin/gnome-shell
```
> **Note:** The process with the highest `%CPU` value in column 3 of `ps aux` output is consuming the most CPU.
---
Q4: Which process is consuming the most Memory?
Using `ps aux --sort=-%mem | head -5` or pressing `M` in `top`:
Example output:
```
USER       PID  %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
student   2345   1.2  8.4  900000 340000 ?      Sl   09:05   0:22 /usr/bin/gnome-shell
root      1234   0.5  4.1  512000 165000 tty7   Ssl  09:00   0:10 /usr/lib/xorg/Xorg
```
> The process with the highest `%MEM` value is consuming the most memory.
---
Part B: Process Management
Steps Performed
Step 1: Open a terminal and run a dummy process
```bash
sleep 300
```
This runs a harmless process that sleeps for 300 seconds — useful for practicing process management.
Step 2: Open a second terminal and find the PID
```bash
ps aux | grep sleep
```
Example Output:
```
student   4821  0.0  0.0   7352   892 pts/1    S    10:15   0:00 sleep 300
student   4835  0.0  0.0   6432   736 pts/2    S+   10:15   0:00 grep --color=auto sleep
```
> **PID Found: 4821**  
> The `grep` line itself appears because grep is also a running process — ignore it.
---
Terminating the Process
Method 1 – Graceful Termination (SIGTERM = signal 15)
```bash
kill 4821
```
Sends `SIGTERM` to the process
The process is given a chance to clean up and exit gracefully
Default signal when no flag is specified
Method 2 – Forceful Termination (SIGKILL = signal 9)
```bash
kill -9 4821
```
Sends `SIGKILL` — cannot be caught or ignored by the process
The kernel immediately terminates it
Use when a process is frozen or unresponsive
---
Documentation Table
Field	Value
Command to start process	`sleep 300`
Command to find PID	`ps aux | grep sleep`
PID Found	4821 (example)
Kill command used	`kill 4821`
Force kill command	`kill -9 4821`
Result after kill	Process terminated; confirmed by running `ps aux | grep sleep` again
Verification after kill:
```bash
ps aux | grep sleep
# Only the grep process itself should appear — sleep is gone
```
---
Common Process Signals
Signal	Number	Meaning
SIGTERM	15	Graceful termination (default)
SIGKILL	9	Force kill — cannot be ignored
SIGHUP	1	Hangup / reload config
SIGSTOP	19	Pause process
SIGCONT	18	Resume paused process
---
Part C: System Monitoring
Commands Run
```bash
free -h
df -h
uptime
uname -a
```
---
`free -h` — Memory Information
```
              total        used        free      shared  buff/cache   available
Mem:           7.7G        2.1G        3.4G       312M        2.2G        5.1G
Swap:          2.0G          0B        2.0G
```
Metric	Value
Total RAM	7.7 GB
Used RAM	2.1 GB
Free RAM	3.4 GB
Available RAM	5.1 GB
Swap Total	2.0 GB
> **Note:** "Available" is more useful than "Free" — it includes reclaimable cache.
---
`df -h` — Disk Usage
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   18G   30G  38% /
tmpfs           3.9G     0  3.9G   0% /dev/shm
/dev/sdb1       100G   45G   55G  45% /home
```
Mount Point	Total	Used	Available	Use%
`/` (root)	50G	18G	30G	38%
`/home`	100G	45G	55G	45%
---
`uptime` — System Uptime
```
10:45:32 up 1:23, 2 users, load average: 0.42, 0.38, 0.31
```
Field	Value
Current Time	10:45:32
Uptime	1 hour 23 minutes
Logged-in Users	2
Load Average (1/5/15 min)	0.42 / 0.38 / 0.31
> Load average below the number of CPU cores = system is not overloaded.
---
`uname -a` — Kernel & System Info
```
Linux kali 6.1.0-kali9-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.27-1kali1 (2023-05-12) x86_64 GNU/Linux
```
Field	Value
OS	Linux
Hostname	kali
Kernel Version	6.1.0-kali9-amd64

Architecture	x86_64 (64-bit)
OS Family	GNU/Linux
---
System Summary Report
```
============================================
       SYSTEM SUMMARY REPORT
============================================
Date/Time   : Mon Jun 15 10:45:32 IST 2026
Hostname    : kali
User        : student
OS          : Kali GNU/Linux
Kernel      : 6.1.0-kali9-amd64
Architecture: x86_64

--- MEMORY ---
Total RAM   : 7.7G
Used RAM    : 2.1G
Available   : 5.1G
Swap Total  : 2.0G

--- DISK ---
Root (/)    : 50G total, 18G used (38%)
Home (/home): 100G total, 45G used (45%)

--- UPTIME ---
Up Since    : 1 hour 23 minutes
Load Average: 0.42, 0.38, 0.31
============================================
```
---
Part D: Service Monitoring
Commands Run
```bash
systemctl status ssh
systemctl status NetworkManager
```
---
Example Output: `systemctl status ssh`
```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: disabled)
     Active: active (running) since Mon 2026-06-15 09:22:11 IST; 1h 23min ago
   Main PID: 812 (sshd)
      Tasks: 1 (limit: 9449)
     Memory: 5.2M
        CPU: 189ms
     CGroup: /system.slice/ssh.service
             └─812 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
```
---
Q1: What is a Service?
A service (also called a daemon) is a background process that runs continuously on a Linux system to provide specific functionality — without needing user interaction.
Examples:
Service	Function
`ssh`	Allows remote login via SSH protocol
`NetworkManager`	Manages network connections
`apache2` / `nginx`	Web server
`cron`	Schedules automated tasks
`ufw` / `firewalld`	Manages firewall rules
Services are managed by `systemd` (the init system) and controlled with the `systemctl` command.
Common `systemctl` commands:
```bash
systemctl start <service>     # Start a service
systemctl stop <service>      # Stop a service
systemctl restart <service>   # Restart
systemctl enable <service>    # Auto-start on boot
systemctl disable <service>   # Don't auto-start
systemctl status <service>    # Check status
```
---
Q2: Why are Services Important?
Core Functionality: Services like `NetworkManager` and `ssh` are fundamental to system operation.
Always-On: They run in the background without user interaction — e.g., a web server must always be running.
Security: Services like `ufw` enforce firewall rules protecting the system 24/7.
Automation: `cron` and `systemd` timers run maintenance tasks automatically.
Remote Management: `ssh` service allows admins to manage servers remotely.
---
Q3: How Can a Stopped Service Affect a System?
Stopped Service	Impact
`ssh`	Admins lose remote access to the server
`NetworkManager`	Network connectivity drops; system goes offline
`apache2`	Website becomes unreachable
`cron`	Scheduled backups, scripts, and maintenance tasks stop running
`ufw` / `firewalld`	Firewall goes down — system becomes exposed to network attacks
`mysql` / `postgresql`	Applications lose database access; web apps crash
> **SOC Relevance:** An attacker might stop critical services as part of a Denial of Service (DoS) attack or to disable logging/monitoring services to cover their tracks.
---
Part E: Shell Scripting
Script: `system_report.sh`
```bash
#!/bin/bash

echo "============================================"
echo "         SYSTEM INFORMATION REPORT         "
echo "============================================"
echo ""
echo "User          : $(whoami)"
echo "Hostname      : $(hostname)"
echo "Date & Time   : $(date '+%d-%m-%Y %H:%M:%S')"
echo "Current Dir   : $(pwd)"
echo ""
echo "--- Memory Usage ---"
free -h
echo ""
echo "--- Disk Usage ---"
df -h
echo ""
echo "--- System Uptime ---"
uptime
echo ""
echo "--- Kernel Info ---"
uname -a
echo ""
echo "============================================"
echo "            END OF REPORT                  "
echo "============================================"
```
How to Create and Run the Script
```bash
# Step 1: Create the script
nano system_report.sh

# Step 2: Paste the script content, then save (Ctrl+O, Enter, Ctrl+X)

# Step 3: Make it executable
chmod +x system_report.sh

# Step 4: Run the script
./system_report.sh
```
Example Output
```
============================================
         SYSTEM INFORMATION REPORT         
============================================

User          : student
Hostname      : kali
Date & Time   : 15-06-2026 10:45:32
Current Dir   : /home/student

--- Memory Usage ---
              total        used        free      shared  buff/cache   available
Mem:           7.7G        2.1G        3.4G       312M        2.2G        5.1G
Swap:          2.0G          0B        2.0G

--- Disk Usage ---
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   18G   30G  38% /
tmpfs           3.9G     0  3.9G   0% /dev/shm

--- System Uptime ---
 10:45:32 up 1:23, 2 users,  load average: 0.42, 0.38, 0.31

--- Kernel Info ---
Linux kali 6.1.0-kali9-amd64 #1 SMP PREEMPT_DYNAMIC x86_64 GNU/Linux

============================================
            END OF REPORT                  
============================================
```
---
Part F: Security Monitoring Challenge
1. `netstat` — Network Statistics
Purpose:  
Displays active network connections, listening ports, routing tables, and network interface statistics. Used to see what connections are open on the system.
Example:
```bash
netstat -tulnp
```
```
Proto Recv-Q Send-Q Local Address     Foreign Address   State       PID/Program
tcp        0      0 0.0.0.0:22        0.0.0.0:*         LISTEN      812/sshd
tcp        0      0 127.0.0.1:3306    0.0.0.0:*         LISTEN      1204/mysqld
tcp6       0      0 :::80             :::*               LISTEN      1450/apache2
```
Flags used:
Flag	Meaning
`-t`	TCP connections
`-u`	UDP connections
`-l`	Listening ports only
`-n`	Show IP addresses (no DNS resolution)
`-p`	Show PID/program name
Security Use Case:  
Identify unexpected open ports or unauthorized outbound connections (e.g., a process connecting to a suspicious IP could indicate a reverse shell or C2 beacon from malware).
---
2. `ss` — Socket Statistics
Purpose:  
A faster, modern replacement for `netstat`. Displays detailed socket information including TCP state, receive/send queues, and process info.
Example:
```bash
ss -tulnp
```
```
Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       128     0.0.0.0:22            0.0.0.0:*          users:(("sshd",pid=812))
tcp    LISTEN  0       80      127.0.0.1:3306        0.0.0.0:*          users:(("mysqld",pid=1204))
```
Security Use Case:  
Quickly identify all listening services on a compromised host. Attackers often open backdoor ports — `ss` helps detect unusual listeners that shouldn't be there.
---
3. `who` — Who is Logged In
Purpose:  
Shows which users are currently logged into the system, their terminal, and login time.
Example:
```bash
who
```
```
student  pts/0        2026-06-15 09:22 (192.168.1.105)
root     pts/1        2026-06-15 10:01 (192.168.1.200)
```
Security Use Case:  
Detect unauthorized logins. If `root` is logged in from an unexpected IP, this is a major red flag — especially if the organization disables direct root SSH login.
---
4. `w` — Who is Logged In + What They're Doing
Purpose:  
An enhanced version of `who`. Shows logged-in users and what command they're currently running, along with CPU load and idle time.
Example:
```bash
w
```
```
 10:45:32 up 1:23,  2 users,  load average: 0.42, 0.38, 0.31
USER     TTY      FROM             LOGIN@   IDLE JCPU   PCPU WHAT
student  pts/0    192.168.1.105    09:22    1:10  0.05s  0.02s bash
root     pts/1    192.168.1.200    10:01    0.00s 0.12s  0.08s w
```
Security Use Case:  
If an intruder has gained access, `w` can reveal what commands they're running in real time — for example, if you see `root` running `rm -rf /var/log/`, that indicates log tampering/evidence destruction.
---
5. `last` — Login History
Purpose:  
Reads from `/var/log/wtmp` and displays a history of all user logins, logouts, reboots, and system shutdowns.
Example:
```bash
last
```
```
student  pts/0        192.168.1.105    Mon Jun 15 09:22   still logged in
root     pts/1        192.168.1.200    Mon Jun 15 10:01   still logged in
student  pts/0        192.168.1.105    Sun Jun 14 21:15 - 23:45  (02:30)
reboot   system boot  6.1.0-kali9      Sun Jun 14 20:00
```
Security Use Case:  
Forensic analysis of login history. After a suspected breach, `last` reveals whether an attacker logged in, from which IP, and for how long — critical for incident response timelines.
---
Security Commands Summary Table
Command	Purpose	Key Security Use
`netstat`	Show network connections & ports	Detect open backdoor ports, C2 connections
`ss`	Fast socket statistics	Identify unauthorized listeners
`who`	Show logged-in users	Spot unauthorized remote logins
`w`	Users + active commands	See what intruders are running in real-time
`last`	Login history from wtmp	Forensic timeline of access
---
Part G: Mini SOC Activity
Scenario: You are a Security Analyst. The system is running slowly.
---
1. How would you identify resource-heavy processes?
My first step would be to open `top` or `htop` to get a live, real-time view of all running processes sorted by CPU usage. In `top`, pressing `P` sorts by CPU and pressing `M` sorts by memory — this immediately surfaces the top offenders.
For a quick command-line snapshot, I would run:
```bash
ps aux --sort=-%cpu | head -10    # Top 10 CPU consumers
ps aux --sort=-%mem | head -10    # Top 10 Memory consumers
```
I would also check memory pressure with `free -h` and disk I/O with `iostat` or `iotop` (if available), since slowness isn't always CPU/RAM — it could be disk thrashing. The `uptime` command's load average gives a quick health check: if load average exceeds the number of CPU cores, the system is under stress.
---
2. How would you determine whether a process is suspicious?
After identifying the heavy process, I would investigate it before taking any action:
Step 1 — Get full process details:
```bash
ps aux | grep <PID>
ls -la /proc/<PID>/exe       # What binary is this process running?
cat /proc/<PID>/cmdline      # What exact command was used to start it?
```
Step 2 — Check network activity:
```bash
ss -tulnp | grep <PID>       # Is it making network connections?
netstat -anp | grep <PID>    # Any outbound connections to unknown IPs?
```
Step 3 — Check the file:
```bash
lsof -p <PID>                # What files does it have open?
```
Red flags that indicate a suspicious process:
Process name resembles a system binary but is running from an unusual path (e.g., `/tmp/sshd` instead of `/usr/sbin/sshd`)
Process is making outbound connections to foreign IP addresses on non-standard ports
Process was started recently at an unusual time (e.g., 3 AM)
Parent process (PPID) is unexpected — e.g., a web process spawning a shell (`/bin/bash`)
Process is running as `root` but shouldn't be
The binary file has been deleted but the process is still running (common malware tactic): visible as `/proc/<PID>/exe` pointing to `(deleted)`
---
3. What information would you collect before terminating a process?
Before terminating any process — especially on a production or forensically significant system — I would collect the following:
Information	Command
PID and full command line	`ps aux | grep <PID>`
Parent process (PPID)	`ps -f -p <PID>`
Open files and sockets	`lsof -p <PID>`
Network connections	`ss -tulnp | grep <PID>`
Binary/executable path	`ls -la /proc/<PID>/exe`
Start time	`ps -p <PID> -o pid,etime,cmd`
Memory maps	`cat /proc/<PID>/maps`
Environment variables	`cat /proc/<PID>/environ | tr '\0' '\n'`
Why collect this before killing?  
Once a process is killed, all runtime information is gone. In a real incident:
The binary might be deleted after termination
Memory contents (which may contain encryption keys, credentials, or C2 addresses) are lost
Forensic evidence is destroyed
The professional approach is: document first, terminate second. In a real SOC, I would also take a memory dump using tools like `volatility` or `gcore` before termination, and escalate to the IR (Incident Response) team rather than unilaterally killing the process.
---
