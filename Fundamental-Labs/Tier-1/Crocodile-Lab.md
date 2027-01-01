# HTB — Crocodile Writeup

![Platform: Hack The Box](https://img.shields.io/badge/Platform-Hack_The_Box-9FEF00?style=flat-square&logo=hackthebox&logoColor=white) ![OS: Linux](https://img.shields.io/badge/OS-Linux-FCC624?style=flat-square&logo=linux&logoColor=white) ![Difficulty: Very Easy](https://img.shields.io/badge/Difficulty-Very_Easy-3FB950?style=flat-square)  ![Status: Rooted](https://img.shields.io/badge/Status-Rooted-238636?style=flat-square)

Crocodile is a very easy Linux machine which showcases the dangers of misconfigured authentication and sensitive data exposure. A vulnerable FTP server instance is misconfigured to allow anonymous authentication and upon enumerating the server, sensitive files can be found containing cleartext credentials. Enumerating and fuzzing the website will reveal a hidden login endpoint where the previously acquired credentials can be used to gain access to the admin panel.

## Target Overview

| Field | Value |
| --- | --- |
| Machine Name | Crocodile |
| IP Address | 10[.]129[.]1[.]15 |
| Operating System | Ubuntu |
| Primary Vectors | Vulnerable FTP |
| Date Completed | 2026-12-31 |

## Methodology Checklist

- [x] TCP port scan and service version fingerprinting
  - [x] Enumerating FTP port and found admin credentials
- [x] Recon on the web page
- [x] Directory and file fuzzing with gobuster
  - [x] Found a dashboard that redirects to login.php
- [x] Got in using found credentials on the ftp server
- [x] Flag found and Screenshots redacted

## Reconnaissance & Enumeration

Start with a port SYN scan to enumerate exposed TCP services and run default NSE scripts against open ports:

```bash
sudo nmap -sV -sC 10.129.1.15 --min-rate=1000
```

<details>
<summary>Nmap TCP Output (2 open ports)</summary>

```bash
	└─$ sudo nmap -sV -sC 10.129.1.15 --min-rate=1000
	[sudo] password for kerokenn: 
	Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-31 15:13 +0800
	Nmap scan report for 10.129.1.15
	Host is up (0.25s latency).
	Not shown: 998 closed tcp ports (reset)
	PORT   STATE SERVICE VERSION
	21/tcp open  ftp     vsftpd 3.0.3
	| ftp-anon: Anonymous FTP login allowed (FTP code 230)
	| -rw-r--r--    1 ftp      ftp            33 Jun 08  2021 allowed.userlist
	|_-rw-r--r--    1 ftp      ftp            62 Apr 20  2021 allowed.userlist.passwd
	| ftp-syst: 
	|   STAT: 
	| FTP server status:
	|      Connected to ::ffff:10.10.14.85
	|      Logged in as ftp
	|      TYPE: ASCII
	|      No session bandwidth limit
	|      Session timeout in seconds is 300
	|      Control connection is plain text
	|      Data connections will be plain text
	|      At session startup, client count was 2
	|      vsFTPd 3.0.3 - secure, fast, stable
	|_End of status
	80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
	|_http-title: Smash - Bootstrap Business Template
	|_http-server-header: Apache/2.4.41 (Ubuntu)
	Service Info: OS: Unix

	Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
```

</details>

### Enumerating the open FTP port:

We can see from the scan that the FTP allows Anonymous logins

```bash
	└─$ ftp 10.129.1.15                              
	Connected to 10.129.1.15.
	220 (vsFTPd 3.0.3)
	Name (10.129.1.15:kerokenn): anonymous
	230 Login successful.
	Remote system type is UNIX.
	Using binary mode to transfer files.
	ftp> ls
	229 Entering Extended Passive Mode (|||44213|)
	150 Here comes the directory listing.
	-rw-r--r--    1 ftp      ftp            33 Jun 08  2021 allowed.userlist
	-rw-r--r--    1 ftp      ftp            62 Apr 20  2021 allowed.userlist.passwd
	226 Directory send OK.
```

### Exfiltrating the files found:

```bash
	ftp> get allowed.userlist
	local: allowed.userlist remote: allowed.userlist
	229 Entering Extended Passive Mode (|||41657|)
	150 Opening BINARY mode data connection for allowed.userlist (33 bytes).
	100% |*******************************************************************************|    33       19.50 KiB/s    00:00 ETA
	226 Transfer complete.
	33 bytes received in 00:00 (0.12 KiB/s)
	ftp> get allowed.userlist.passwd
	local: allowed.userlist.passwd remote: allowed.userlist.passwd
	229 Entering Extended Passive Mode (|||47183|)
	150 Opening BINARY mode data connection for allowed.userlist.passwd (62 bytes).
	100% |*******************************************************************************|    62       65.95 KiB/s    00:00 ETA
	226 Transfer complete.
	62 bytes received in 00:00 (0.24 KiB/s)
```

allowed.userlist contents:

![screenshot eb1feb](./assets/screenshot-eb1feb.png)

allowed.userlist.passwd contents:

![screenshot 556a8f](./assets/screenshot-556a8f.png)

Using gobuster for directory fuzzing:

![screenshot d2f18b](./assets/screenshot-d2f18b.png)

we get an interesting "dashboard" redirect, I looked it up and got this:

![screenshot 1a106f](./assets/screenshot-1a106f.png)

Looking for php files using gobuster:

![screenshot dc575d](./assets/screenshot-dc575d.png)

## Initial Access

Using credentials we found on the FTP server, we tried admin:

![screenshot a4cfe7](./assets/screenshot-a4cfe7.png)

and then boom we got into the dashboard:

![screenshot 5b7858](./assets/screenshot-5b7858.png)

## Flags & Proof

| Flag | Status | Notes |
| --- | --- | --- |
| flag | Captured | HTB{REDACTED} |

![screenshot 55a97d](./assets/screenshot-55a97d.png)

## Recommended Remediation

- [ ] Disable anonymous FTP authentication - Set anonymous_enable=NO in vsftpd.conf and restart the service.
- [ ] Remove credential and user lists from exposed shares - Delete allowed.userlist and allowed.userlist.passwd; store secrets in a vault.
- [ ] Enforce transport encryption (FTPS/SFTP)Replace plain-text FTP transfers with SFTP or TLS-enforced FTPS.
- [ ] Rotate exposed admin credentials - Replace cleartext passwords with strong, unique hashes (argon2id or bcrypt).
- [ ] Protect admin routes and reduce exposure - Verify server-side session auth on dashboard endpoints and restrict admin access by IP/VPN.
