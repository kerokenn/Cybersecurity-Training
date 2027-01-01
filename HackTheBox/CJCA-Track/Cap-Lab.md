# HTB — Cap Writeup

![Platform: Hack The Box](https://img.shields.io/badge/Platform-Hack_The_Box-9FEF00?style=flat-square&logo=hackthebox&logoColor=white) ![OS: Linux](https://img.shields.io/badge/OS-Linux-FCC624?style=flat-square&logo=linux&logoColor=white) ![Difficulty: Easy](https://img.shields.io/badge/Difficulty-Easy-238636?style=flat-square)   ![Status: Rooted](https://img.shields.io/badge/Status-Rooted-238636?style=flat-square)

Cap is an easy difficulty Linux machine running an HTTP server that performs administrative functions including performing network captures. Improper controls result in Insecure Direct Object Reference (IDOR) giving access to another user's capture. The capture contains plaintext credentials and can be used to gain foothold. A Linux capability is then leveraged to escalate to root.

## Target Overview

| Field | Value |
| --- | --- |
| Machine Name | Cap |
| IP Address | 10[.]129[.]216[.]101 |
| Operating System | Ubuntu |
| Primary Vectors | IDOR, Exposed credentials, FTP, Outdated, Linux kernel local privilege-escalation vulnerabilities. |
| Date Completed | 2027-1-1 |

## Methodology Checklist

- [x] FULL TCP port scan and service version fingerprinting

- [x] Recon on the web page
- [x] Directory fuzzing with gobuster
  - [x] Identified IDOR Vulnerability
  - [x] Found Credentials on Wireshark
- [x] Logged in using those credentials on FTP and SSH
  - [x] Enumerated again
  - [x] Found a vulnerability
  - [x] Used Metasploit for session management and local exploitation
- [x] Enumerating again as root
- [x] Flag found and Screenshots redacted

## Reconnaissance & Enumeration

Start with a port SYN scan to enumerate exposed TCP services and run default NSE scripts against open ports:

```bash
sudo nmap -sV -sC 10.129.216.101 -p- --min-rate=1000
```

<details>
<summary>Nmap TCP Output (3 open ports)</summary>

```bash
	└─$ sudo nmap -sV -sC 10.129.216.101 -p- --min-rate=1000
	Starting Nmap 7.991 ( https://nmap.org ) at 2027-01-01 12:45 +0800
	Nmap scan report for 10.129.216.101
	Host is up (0.29s latency).
	Not shown: 65532 closed tcp ports (reset)
	PORT   STATE SERVICE VERSION
	21/tcp open  ftp     vsftpd 3.0.3
	22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.2 (Ubuntu Linux; protocol 2.0)
	| ssh-hostkey: 
	|   3072 fa:80:a9:b2:ca:3b:88:69:a4:28:9e:39:0d:27:d5:75 (RSA)
	|   256 96:d8:f8:e3:e8:f7:71:36:c5:49:d5:9d:b6:a4:c9:0c (ECDSA)
	|_  256 3f:d0:ff:91:eb:3b:f6:e1:9f:2e:8d:de:b3:de:b2:18 (ED25519)
	80/tcp open  http    Gunicorn
	|_http-title: Security Dashboard
	|_http-server-header: gunicorn
	Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

	Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
	Nmap done: 1 IP address (1 host up) scanned in 105.61 seconds
```

</details>

### Enumerating port 80: Using Gobuster dir

Gobuster dir using common.txt:

```bash
	└─$ gobuster dir -u http://10.129.216.101/ -w /usr/share/seclists/Discovery/Web-Content/common.txt
	===============================================================
	Gobuster v3.8.2
	by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
	===============================================================
	[+] Url:                     http://10.129.216.101/
	[+] Method:                  GET
	[+] Threads:                 10
	[+] Wordlist:                /usr/share/seclists/Discovery/Web-Content/common.txt
	[+] Negative Status codes:   404
	[+] User Agent:              gobuster/3.8.2
	[+] Timeout:                 10s
	===============================================================
	Starting gobuster in directory enumeration mode
	===============================================================
	data                 (Status: 302) [Size: 208] [--> http://10.129.216.101/]
	ip                   (Status: 200) [Size: 17450]
	netstat              (Status: 200) [Size: 28660]
	Progress: 4750 / 4750 (100.00%)
	===============================================================
	Finished
	===============================================================
```

Gobuster dir using quickhits.txt:

```bash
	└─$ gobuster dir -u http://10.129.216.101/ -w /usr/share/seclists/Discovery/Web-Content/quickhits.txt -t 100
	===============================================================
	Gobuster v3.8.2
	by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
	===============================================================
	[+] Url:                     http://10.129.216.101/
	[+] Method:                  GET
	[+] Threads:                 100
	[+] Wordlist:                /usr/share/seclists/Discovery/Web-Content/quickhits.txt
	[+] Negative Status codes:   404
	[+] User Agent:              gobuster/3.8.2
	[+] Timeout:                 10s
	===============================================================
	Starting gobuster in directory enumeration mode
	===============================================================
	download/history.csv (Status: 302) [Size: 208] [--> http://10.129.216.101/]
	download/users.csv   (Status: 302) [Size: 208] [--> http://10.129.216.101/]
	Progress: 2565 / 2565 (100.00%)
	===============================================================
	Finished
	===============================================================
```

Based on the results we can see that there is a download/history.csv and download/users.csv, its also worth looking at the data,ip, and netstat. After enumerating, I've identified the IDOR vulnerability through "data".

Checking through what ID's are accessible:

![screenshot a35c06](./assets/screenshot-a35c06.png)

Honestly I got stuck here, I downloaded the pcaps 1,2,3,4 and got nothing no creds. I got caught up on the analyzing I failed to check ID "0" of data. That was my missing detail, I did not know there was an ID "0", this was the most important one but I failed to check it as I didn't know it existed at all. I checked Ippsecs vid and in his intro he mentions ID 0 and is an admin ID usually(I immediately clicked off the vid) so based on that I concluded that my missing detail was figuring out ID "0" existed and that downloading its pcap was the breakthrough I needed.

![screenshot ff46a6](./assets/screenshot-ff46a6.png)

With the info above we can see the user and pass:

USER: nathan

PASS: Buck3tH4TF0RM3!

## Gaining the initial foothold

Using credentials we found on the pcap, trying the creds on the open ports(ftp, ssh):

![screenshot 5d9ce6](./assets/screenshot-5d9ce6.png)

Enumerating FTP, exfiltrating files:

![screenshot 8b9bf7](./assets/screenshot-8b9bf7.png)

![screenshot 8c3376](./assets/screenshot-8c3376.png)

Viewing contents of user.txt:

![screenshot f72564](./assets/screenshot-f72564.png)

Logged in as nathan on SSH, I then transferred linpeas to nathan:  


![screenshot bd44be](./assets/screenshot-bd44be.png)

Running linpeas:

![screenshot 5330b5](./assets/screenshot-5330b5.png)

Going through all the information it got, I found that it is vulnerable to **CVE-2026-43284 Dirty Frag.**

![screenshot 0aa5b9](./assets/screenshot-0aa5b9.png)

## Privilege Escalation

I then used Metasploit to run a ssh session for the session to be used in the Dirty Frag Exploit:

Session setup:

![screenshot 02ff24](./assets/screenshot-02ff24.png)

Dirty Frag setup:

![screenshot 360f07](./assets/screenshot-360f07.png)

After the setup, I ran dirty Frag:

![screenshot bcf306](./assets/screenshot-bcf306.png)

With this I got ROOT:

### Enumerating to get root flag:

![screenshot 5d0b43](./assets/screenshot-5d0b43.png)

## Flags & Proof

| Flag | Status | Notes |
| --- | --- | --- |
| user.txt | Captured | HTB{REDACTED} |
| root.txt | Captured | HTB{REDACTED} |

User flag:  


![screenshot c2cfcf](./assets/screenshot-c2cfcf.png)

Root flag:

![screenshot 40d41e](./assets/screenshot-40d41e.png)

![screenshot 7b380e](./assets/screenshot-7b380e.png)

## Recommended Remediation

- [ ] **Fix the IDOR Vulnerability:** Enforce server-side authorization checks on `/data/{id}` so users can only access their own captures, and replace predictable sequential IDs (`0`, `1`, `2`) with random UUIDs.
- [ ] **Secure Administrative Endpoints:** Require authentication and role-based access control (RBAC) for the Security Dashboard and exposed routes (`/data`, `/ip`, `/netstat`), and avoid retaining sensitive PCAP files on the web server.
- [ ] **Replace Cleartext FTP:** Disable plain FTP (`vsftpd`) and migrate to SFTP or FTPS so credentials are encrypted in transit and cannot be recovered from network captures.
- [ ] **Rotate Passwords & Prevent Reuse:** Immediately reset the compromised `nathan` password and enforce unique credentials across all services.
- [ ] **Harden SSH Access:** Disable password authentication (`PasswordAuthentication no`) in `sshd_config` and require SSH key-based login.
- [ ] **Patch the Linux Kernel:** Apply Ubuntu kernel and system security updates regularly to remediate local privilege escalation vulnerabilities such as CVE-2026-43284 (Dirty Frag).
