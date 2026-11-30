## Scenario

> Practice the skills you have learned in the Network Security module.

Access via: `10.113.176.167`
## Full Port Scan

I ran a full TCP port scan against the target to find every open port rather than relying on the default top-1000.

```shell
┌──(—REDACTED—㉿kali)-[~]
└─$ sudo nmap -p- 10.113.176.167                        

[sudo] password for —REDACTED—: 
Sorry, try again.
[sudo] password for —REDACTED—: 
Starting Nmap 7.991 ( https://nmap.org ) at 2026-11-03 16:56 +0200
Nmap scan report for 10.113.176.167
Host is up (0.035s latency).
Not shown: 65528 closed tcp ports (reset)
PORT      STATE SERVICE
22/tcp    open  ssh
80/tcp    open  http
139/tcp   open  netbios-ssn
445/tcp   open  microsoft-ds
8081/tcp  open  blackice-icecap
10001/tcp open  scp-config
10121/tcp open  unknown

Nmap done: 1 IP address (1 host up) scanned in 22.36 seconds
```

Of the —REDACTED— open ports, the highest one below 10,000 was `—REDACTED—`.

### Question — What is the highest port number that is open and less than 10,000?

**Answer:** `—REDACTED—`

### Question — There is an open port outside the common 1000 ports; it is above 10,100. What is it?

The same scan also listed two ports above 10,000: `10001` and `10121`. Only `—REDACTED—` was above `10,100`.

**Answer:** `—REDACTED—`

### Question — How many TCP ports are open?

That scan showed —REDACTED— open ports in total: 22, 80, 139, 445, 8081, 10001 and 10121.

**Answer:** `—REDACTED—`

## Port 80 Service Version Scan

I tried a version-detection scan against port 80 to identify the web service running there.

```shell
┌──(—REDACTED—㉿kali)-[~]
└─$ sudo nmap -p80 10.113.176.167 -sV -T4 -v

Starting Nmap 7.991 ( https://nmap.org ) at 2026-11-03 16:59 +0200
NSE: Loaded 48 scripts for scanning.
Initiating Ping Scan at 16:59
Scanning 10.113.176.167 [4 ports]
Completed Ping Scan at 16:59, 0.05s elapsed (1 total hosts)
Initiating Parallel DNS resolution of 1 host. at 16:59
Completed Parallel DNS resolution of 1 host. at 16:59, 0.50s elapsed
Initiating SYN Stealth Scan at 16:59
Scanning 10.113.176.167 [1 port]
Discovered open port 80/tcp on 10.113.176.167
Completed SYN Stealth Scan at 16:59, 0.04s elapsed (1 total ports)
Initiating Service scan at 16:59
Scanning 1 service on 10.113.176.167
```

This scan took an unusually long time to finish, stalling at the service-scan stage. I didn't wait it out; I guessed, at the time, that this could be because the target was still initialising from a fresh deploy, so instead I checked the service directly in the browser.

> Looking back, this was most likely an issue with the VPN; I have encountered this problem since on multiple instances, and downloading a fresh VPN file and running it after killing all stale instances usually fixed it. 

```text
http://10.113.176.167/
```

The page returned `—REDACTED—` directly, which matched what the slower nmap scan would eventually have reported as the service version/banner string.

![Browser developer tools showing the HTTP response headers returned by the web server on port 80.](./img/netsec-port80-server-header.png)

### Question — On port 80, what is the service version value?

**Answer:** `—REDACTED—`

## SSH Banner Enumeration

I ran a targeted service-and-script scan against port 22.

```shell
┌──(—REDACTED—㉿kali)-[~]
└─$ sudo nmap -p22 10.113.176.167 -sC -sV -T4   

Starting Nmap 7.991 ( https://nmap.org ) at 2026-11-03 17:03 +0200
Nmap scan report for 10.113.176.167
Host is up (0.035s latency).

PORT   STATE SERVICE VERSION
22/tcp open  ssh     (protocol 2.0)
| ssh-hostkey: 
|   3072 5f:e7:f1:2d:be:b1:68:bb:a7:75:04:70:af:0a:8d:2c (RSA)
|   256 53:46:5a:97:5d:ca:47:14:0d:d6:09:0a:f3:c6:48:a1 (ECDSA)
|_  256 20:cf:36:09:de:ac:5d:75:e8:82:07:0c:83:53:8d:09 (ED25519)
| fingerprint-strings: 
|   NULL: 
|_    SSH-2.0-OpenSSH_8.2p1 —REDACTED—
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port22-TCP:V=7.991%I=7%D=11/3%Time=6AE9F7BA%P=x86_64-pc-linux-gnu%r(NUL
SF:L,2A,"SSH-2\.0-OpenSSH_8\.2p1\x20—REDACTED—\x20\r\n");

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 8.09 seconds
```

The `fingerprint-strings` section showed the raw SSH banner returned by the service: `SSH-2.0-OpenSSH_8.2p1 —REDACTED—`. The flag was appended directly to the end of the version string the server advertises on connection.

### Question — What is the flag hidden in the SSH server header?

**Answer:** `—REDACTED—`

## Nonstandard FTP Port Service Scan

I ran a targeted service scan against port 10121, the nonstandard port found during the full port scan.

```shell
┌──(—REDACTED—㉿kali)-[~]
└─$ sudo nmap -p10121  10.113.176.167 -sC -sV -T4 

[sudo] password for —REDACTED—: 
Starting Nmap 7.991 ( https://nmap.org ) at 2026-11-03 17:06 +0200
Stats: 0:00:00 elapsed; 0 hosts completed (0 up), 0 undergoing Script Pre-Scan
NSE Timing: About 0.00% done
Nmap scan report for 10.113.176.167
Host is up (0.035s latency).

PORT      STATE SERVICE VERSION
10121/tcp open  ftp     vsftpd —REDACTED—
Service Info: OS: Unix

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 5.05 seconds
```

### Question — We have an FTP server listening on a nonstandard port. What is the version of the FTP server?

**Answer:** `vsftpd —REDACTED—`

## FTP Credential Brute Force and File Access

I built a username list from the two names given through social engineering and ran a dictionary attack against the FTP service on its nonstandard port with Hydra.

```shell
┌──(—REDACTED—㉿kali)-[~]
└─$ echo -e 'eddie\nquinn' > usernames.txt                                                                                                                               

┌──(—REDACTED—㉿kali)-[~]
└─$ cat usernames.txt            

eddie
quinn
```

```shell
┌──(—REDACTED—㉿kali)-[~]
└─$ hydra -L usernames.txt -P /usr/share/wordlists/rockyou.txt ftp://10.113.176.167 -s 10121   

Hydra v9.7 (c) 2023 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).

Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-11-03 17:10:17
[DATA] max 16 tasks per 1 server, overall 16 tasks, 28688798 login tries (l:2/p:14344399), ~1793050 tries per task
[DATA] attacking ftp://10.113.176.167:10121/
[10121][ftp] host: 10.113.176.167   login: eddie   password: softball
[10121][ftp] host: 10.113.176.167   login: quinn   password: cookie
1 of 1 target successfully completed, 2 valid passwords found
Hydra (https://github.com/vanhauser-thc/thc-hydra) finished at 2026-11-03 17:11:03
```

Hydra found valid credentials for both accounts: `eddie:softball` and `quinn:cookie`. I logged in as each in turn to check their shares.

```shell
┌──(—REDACTED—㉿kali)-[~]
└─$ ftp 10.113.176.167 10121

Connected to 10.113.176.167.
220 (vsFTPd —REDACTED—)
Name (10.113.176.167:—REDACTED—): eddie
331 Please specify the password.
Password: 
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> ls

229 Entering Extended Passive Mode (|||30648|)
150 Here comes the directory listing.
226 Directory send OK.
```

`eddie`'s directory came back empty, so I checked `quinn` instead.

```shell
┌──(—REDACTED—㉿kali)-[~]
└─$ ftp 10.113.176.167 10121

Connected to 10.113.176.167.
220 (vsFTPd —REDACTED—)
Name (10.113.176.167:—REDACTED—): quinn
331 Please specify the password.
Password: 
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> ls

229 Entering Extended Passive Mode (|||30415|)
150 Here comes the directory listing.
-rw-rw-r--    1 1002     1002           22 Feb 24  2026 ftp_flag.txt
226 Directory send OK.
```

`quinn`'s directory held a file, `ftp_flag.txt`. I downloaded and read it.

```shell
ftp> get ftp_flag.txt

local: ftp_flag.txt remote: ftp_flag.txt
229 Entering Extended Passive Mode (|||30953|)
150 Opening BINARY mode data connection for ftp_flag.txt (22 bytes).
100% |***********************************************************************************************************************************************************************************************|    22       24.72 KiB/s    00:00 ETA
226 Transfer complete.
22 bytes received in 00:00 (0.59 KiB/s)
ftp> !cat ftp_flag.txt

—REDACTED—
```

### Question — We learned two usernames using social engineering: eddie and quinn. What is the flag hidden in one of these two account files and accessible via FTP?

**Answer:** `—REDACTED—`

## IDS Evasion Challenge

I opened the given URL in the browser. The page showed a live percentage labelled "Chance of scan being detected" alongside a mission statement: scan the target as covertly as possible using nmap without being detected by the IDS, with a "Reset Packet Count" button.

![The IDS evasion challenge page showing the detection percentage, the mission statement and the Reset Packet Count button.](./img/netsec-ids-challenge-page.png)

I checked the page's source in the browser's dev tools, under Sources, and found two scripts: the bundled Socket.IO client library itself, and a short page script listening for three server-pushed events—`packet-count` (updates the displayed percentage), `won-exercise` (reveals the flag), and `reset` (confirms a counter reset). The client-side script held no scan-judging logic of its own: the percentage and the flag were both driven entirely by the server, based on whatever it observed arriving at the target.

My first attempts used flag-based scan types, reasoning these would be quieter than a standard SYN scan.

```shell
root@ip-10-113-69-46:~# sudo nmap -p22,80,139,445,8081,10001,10121 10.113.176.167 -T2 -sX 

Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-03 15:38 UTC
Nmap scan report for ip-10-113-176-167.eu-central-1.compute.internal (10.113.176.167)
Host is up (0.00033s latency).

PORT      STATE         SERVICE
22/tcp    open|filtered ssh
80/tcp    open|filtered http
139/tcp   open|filtered netbios-ssn
445/tcp   open|filtered microsoft-ds
8081/tcp  open|filtered blackice-icecap
10001/tcp open|filtered scp-config
10121/tcp open|filtered unknown

Nmap done: 1 IP address (1 host up) scanned in 7.49 seconds
root@ip-10-113-69-46:~# sudo nmap -p22,80,139,445,8081,10001,10121 10.113.176.167 -T2 -sF

Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-03 15:42 UTC
Nmap scan report for ip-10-113-176-167.eu-central-1.compute.internal (10.113.176.167)
Host is up (0.00031s latency).

PORT      STATE         SERVICE
22/tcp    open|filtered ssh
80/tcp    open|filtered http
139/tcp   open|filtered netbios-ssn
445/tcp   open|filtered microsoft-ds
8081/tcp  open|filtered blackice-icecap
10001/tcp open|filtered scp-config
10121/tcp open|filtered unknown

Nmap done: 1 IP address (1 host up) scanned in 7.51 seconds
```

Both scans completed, each showing every port as `open|filtered` (an ambiguous result, since the target never sent a clear RST), but neither triggered the flag.

I tried a FIN scan again, this time across the full port range rather than the known —REDACTED—, which took far longer.

```shell
root@ip-10-113-69-46:~# sudo nmap 10.113.176.167 -T2 -sF

Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-03 15:43 UTC
Stats: 0:01:15 elapsed; 0 hosts completed (1 up), 1 undergoing FIN Scan
FIN Scan Timing: About 17.90% done; ETC: 15:50 (0:05:44 remaining)
```

I let this run, but it still didn't trigger the flag by completion, and a follow-up plain scan with no ports specified returned nothing at all:

```shell
root@ip-10-113-69-46:~# sudo nmap 10.113.176.167 -T2    

Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-03 15:45 UTC
```

I then tried the opposite approach, going faster and louder rather than quieter, to rule out the possibility that I simply needed a complete, "normal" scan rather than a stealthy one.

```shell
root@ip-10-113-69-46:~# sudo nmap -p22,80,139,445,8081,10001,10121 10.113.176.167 -T1    

Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-03 15:47 UTC
Nmap scan report for ip-10-113-176-167.eu-central-1.compute.internal (10.113.176.167)
Host is up (0.00036s latency).

PORT      STATE SERVICE
22/tcp    open  ssh
80/tcp    open  http
139/tcp   open  netbios-ssn
445/tcp   open  microsoft-ds
8081/tcp  open  blackice-icecap
10001/tcp open  scp-config
10121/tcp open  unknown

Nmap done: 1 IP address (1 host up) scanned in 120.09 seconds
```

This completed without detection either (clean open states this time, rather than `open|filtered`), but again, no flag.

I then went fully loud in the opposite direction, running a full version/script scan to see whether the task simply wanted a complete connection rather than stealth at all.

```shell
root@ip-10-113-69-46:~# sudo nmap -p22,80,139,445,8081,10001,10121 10.113.129.191 -T2 -Pn -sV

Starting Nmap 7.991 ( https://nmap.org ) at 2026-11-03 18:17 +0200
Stats: 0:00:43 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 14.29% done; ETC: 18:22 (0:04:01 remaining)
Stats: 0:01:59 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 57.14% done; ETC: 18:21 (0:01:45 remaining)
Stats: 0:02:31 elapsed; 0 hosts completed (1 up), 1 undergoing Script Scan
NSE Timing: About 99.07% done; ETC: 18:20 (0:00:00 remaining)
Nmap scan report for 10.113.129.191
Host is up (0.036s latency).

PORT      STATE   SERVICE      VERSION
22/tcp    open    ssh          (protocol 2.0)
24/tcp    open    http         —REDACTED—
80/tcp    open    tcpwrapped
139/tcp   open    tcpwrapped
445/tcp   open    tcpwrapped
8081/tcp  open    tcpwrapped
10001/tcp open    tcpwrapped
10121/tcp open    tcpwrapped
```

This scan took over 2.5 minutes, completed the full TCP handshake on every port and grabbed service banners, landed at 40% on the detection meter, and still produced no flag. At this point, I was completely clueless as to why the flag was not getting triggered, and was feeling a bit tilted, to be frank. 

With both ends of the stealth spectrum exhausted on this target, I restarted the lab machine to get a fresh target on multiple instances (using AttackBox, using my own VM)—hence the different IPs in this section—and clear any possible stuck state, and tried once more with a Null scan across the full port range, rather than the known seven ports.

```shell
root@ip-10-113-96-175:~# sudo nmap -p- 10.113.175.231 -sN    

Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-11-03 16:31 UTC
Nmap scan report for ip-10-113-175-231.eu-central-1.compute.internal (10.113.175.231)
Host is up (0.00015s latency).
Not shown: 65528 closed tcp ports (reset)
PORT      STATE         SERVICE
22/tcp    open|filtered ssh
80/tcp    open|filtered http
139/tcp   open|filtered netbios-ssn
445/tcp   open|filtered microsoft-ds
8081/tcp  open|filtered blackice-icecap
10001/tcp open|filtered scp-config
10121/tcp open|filtered unknown

Nmap done: 1 IP address (1 host up) scanned in 3.42 seconds
```

This scan, run against the full port range rather than a restricted list, was the one that triggered the flag on the page. The distinguishing factor appeared to be scanning the complete port range. 

Really, there should've been a hint that pointed us towards a full-port scan. It took me way too long tinkering about trying to find the trigger condition, when the ostensible one stated on the page—to scan the machine without being detected by the IDS—had on multiple occasions already been achieved. 

![A full-port Null scan in a terminal beside the challenge page reporting that the exercise is complete.](./img/netsec-ids-null-scan-complete.png)

### Question — Browsing to http://10.113.176.167:8081 displays a small challenge that will give you a flag once you solve it. What is the flag?

**Answer:** `—REDACTED—`