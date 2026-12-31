# HTB — Appointment Machine Writeup

![Platform: Hack The Box](https://img.shields.io/badge/Platform-Hack_The_Box-9FEF00?style=flat-square&logo=hackthebox&logoColor=white) ![OS: Linux](https://img.shields.io/badge/OS-Linux-FCC624?style=flat-square&logo=linux&logoColor=white) ![Difficulty: Very Easy](https://img.shields.io/badge/Difficulty-Very_Easy-3FB950?style=flat-square)  ![Status: Rooted](https://img.shields.io/badge/Status-Rooted-238636?style=flat-square)

Appointment is a very easy Linux machine which showcases beginner SQL Injection techniques against an SQL database enabled web application.

## Target Overview

| Field | Value |
| --- | --- |
| Machine Name | Appointment |
| IP Address | 10[.]129[.]36[.]96 |
| Operating System | Debian Linux |
| Primary Vectors | SQL Injection |
| Date Completed | 2026-12-31 |

## Methodology Checklist

- [x] Initial complete port enumeration
  - [x] Service port enumeration for port 80
- [x] Directory enumeration
- [x] Checked for SQLi

## Reconnaissance & Enumeration

Start with a full-port SYN scan to enumerate exposed TCP services and run default NSE scripts against open ports:

```bash
sudo nmap -p- -sV -sC 10.129.36.96 --min-rate=1000 -Pn
```

<details>
<summary>Full Nmap</summary>

```bash
	└─$ sudo nmap -p- -sV -sC 10.129.36.96 --min-rate=1000 -Pn
	Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-31 11:37 +0800
	Nmap scan report for 10.129.36.96
	Host is up (0.25s latency).
	Not shown: 65534 closed tcp ports (reset)
	PORT   STATE SERVICE VERSION
	80/tcp open  http    Apache httpd 2.4.38 ((Debian))
	|_http-title: Login
	|_http-server-header: Apache/2.4.38 (Debian)

	Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
	Nmap done: 1 IP address (1 host up) scanned in 81.98 seconds
```

</details>

Service enumeration on port 80:

```bash
    └─$ sudo nmap -p 80 -sV -sC 10.129.36.96                  
	Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-31 11:39 +0800
	Nmap scan report for 10.129.36.96
	Host is up (0.25s latency).

	PORT   STATE SERVICE VERSION
	80/tcp open  http    Apache httpd 2.4.38 ((Debian))
	|_http-title: Login
	|_http-server-header: Apache/2.4.38 (Debian)

	Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
	Nmap done: 1 IP address (1 host up) scanned in 13.64 seconds
```

Directory enumeration with Gobuster:

```bash
	└─$ gobuster dir -w /usr/share/seclists/Discovery/Web-Content/common.txt -u 10.129.36.96 -t 100 
	===============================================================
	Gobuster v3.8.2
	by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
	===============================================================
	[+] Url:                     http://10.129.36.96
	[+] Method:                  GET
	[+] Threads:                 100
	[+] Wordlist:                /usr/share/seclists/Discovery/Web-Content/common.txt
	[+] Negative Status codes:   404
	[+] User Agent:              gobuster/3.8.2
	[+] Timeout:                 10s
	===============================================================
	Starting gobuster in directory enumeration mode
	===============================================================
	.hta                 (Status: 403) [Size: 277]
	.htaccess            (Status: 403) [Size: 277]
	.htpasswd            (Status: 403) [Size: 277]
	css                  (Status: 301) [Size: 310] [--> http://10.129.36.96/css/]
	fonts                (Status: 301) [Size: 312] [--> http://10.129.36.96/fonts/]
	images               (Status: 301) [Size: 313] [--> http://10.129.36.96/images/]
	index.php            (Status: 200) [Size: 4896]
	js                   (Status: 301) [Size: 309] [--> http://10.129.36.96/js/]
	server-status        (Status: 403) [Size: 277]
	vendor               (Status: 301) [Size: 313] [--> http://10.129.36.96/vendor/]
	Progress: 4750 / 4750 (100.00%)
	===============================================================
	Finished
	===============================================================
```

## Using # to login as Admin without a password

Doing this comments out the right side of the SQL command starting from the "#", and this happens because we use the single quote ' at the start to signify we're done inputting the user "admin" and then "#" to comment out the rest of the SQL command.

![screenshot 7e0d26](./assets/screenshot-7e0d26.png)

## Flags & Proof

| Flag | Status | Notes |
| --- | --- | --- |
| flag | Captured | HTB{REDACTED} |

![screenshot 03ae5f](./assets/screenshot-03ae5f.png)

![screenshot 18e886](./assets/screenshot-18e886.png)

## Remediation & Mitigations

- [ ] Replace string-concatenated SQL with parameterized queries / prepared statements - Use PDO or mysqli bound parameters for login lookups
- [ ] Enforce strong password hashing and verification - Use password_hash() and password_verify() (bcrypt/Argon2); never bypass password checks
- [ ] Add account lockouts, rate limiting, and MFA on login endpoints
