# ENUMERATION
# Enumeration Lab Report

## Table of Contents

- [1. Lab Environment](#1-lab-environment)
- [2. Challenge 1: NetBIOS Enumeration](#2-challenge-1-netbios-enumeration)
- [3. Challenge 2: Fast Nmap Scan](#3-challenge-2-fast-nmap-scan)
- [4. Challenge 3: DNS Records (backup)](#4-challenge-3-dns-records-backup)
- [5. Challenge 4: SNMPwalk](#5-challenge-4-snmpwalk)
- [6. Challenge 5: TTL OS Fingerprinting](#6-challenge-5-ttl-os-fingerprinting)
- [7. Challenge 6: Anonymous LDAP Query](#7-challenge-6-anonymous-ldap-query)
- [8. Challenge 7: SMTP VRFY / EXPN (backup)](#8-challenge-7-smtp-vrfy--expn-backup)
- [9. Challenge 8: NTP Enumeration](#9-challenge-8-ntp-enumeration)
- [10. Challenge 9: FTP Banner](#10-challenge-9-ftp-banner)
- [11. Challenge 10: Anonymous FTP Login](#11-challenge-10-anonymous-ftp-login)
- [12. Challenge 11: SMB NSE Enumeration](#12-challenge-11-smb-nse-enumeration)
- [13. Challenge 12: Enum4linux (backup)](#13-challenge-12-enum4linux-backup)
- [14. Challenge 13: NFS Exports](#14-challenge-13-nfs-exports)
- [15. Challenge 14: SNMP NSE](#15-challenge-14-snmp-nse)
- [16. Challenge 15: DNS Zone Transfer](#16-challenge-15-dns-zone-transfer)
- [17. Challenge 16: Version Detection](#17-challenge-16-version-detection)
- [18. Challenge 17: OS Detection](#18-challenge-17-os-detection)
- [19. Challenge 18: Finger Enumeration](#19-challenge-18-finger-enumeration)
- [20. Challenge 19: RPC Info](#20-challenge-19-rpc-info)
- [21. Challenge 20: DNSSEC Enumeration](#21-challenge-20-dnssec-enumeration)
- [22. Challenge 21: Windapsearch LDAP](#22-challenge-21-windapsearch-ldap)
- [23. Challenge 22: Correlation Table](#23-challenge-22-correlation-table)
- [24. Challenge 23: DNS Cache Snooping](#24-challenge-23-dns-cache-snooping)
- [25. Challenge 24: Wireshark OS Detection (backup)](#25-challenge-24-wireshark-os-detection-backup)
- [26. Challenge 25: IKE Scan VPN Fingerprinting](#26-challenge-25-ike-scan-vpn-fingerprinting)
- [27. Challenge 26: Full Enumeration Profile](#27-challenge-26-full-enumeration-profile)
- [28. Challenge 27: IPv6 Discovery](#28-challenge-27-ipv6-discovery)
- [29. Challenge 28: NTP Trace](#29-challenge-28-ntp-trace)
- [30. Challenge 29: SMTP Enumeration via Nmap (backup)](#30-challenge-29-smtp-enumeration-via-nmap-backup)
- [31. Challenge 30: Final CTF Enumeration](#31-challenge-30-final-ctf-enumeration)
- [32. Summary of Findings](#32-summary-of-findings)
- [33. Conclusion and Recommendations](#33-conclusion-and-recommendations)
- [34. References](#34-references)

---

## 1. Lab Environment

| Item | Details |
| --- | --- |
| Attacker machines | Windows host (CMD / PowerShell, Nmap 7.99x) and Kali Linux VM (Nmap 7.99x, ncat, enum4linux, rpcinfo, finger, ike-scan, Wireshark) |
| Target machine | Metasploitable 2 (VirtualBox VM) |
| Attacker IPs | Not fixed, they changed between sessions. Seen in the outputs: Windows 192.168.56.10 / 192.168.56.105, Kali 192.168.56.102 |
| Target IP | 192.168.56.104 in the captured outputs. It can change after a reboot or DHCP renewal, so it is re-checked with ifconfig before each session and substituted for <MS2_IP> in the commands below |
| Network mode | Host-only (VirtualBox, 192.168.56.0/24). Challenges that query public DNS or NTP servers (3, 15, 20, 23, 28) ran with an adapter that had internet access (for example the 192.168.0.1 resolver seen in Challenges 15, 20 and 23) |

Step 1. On Metasploitable 2, log in as msfadmin / msfadmin and run ifconfig to get the current target IP (an ifconfig capture is shown under Challenge 27).

Step 2. On Windows run ipconfig, and on Kali run ip a, to get the current attacker IPs. Because the IPs keep changing, repeat this at the start of every session.

Step 3. Confirm connectivity with ping <MS2_IP> from the machine you are scanning from (a successful ping is shown under Challenge 5).

## 2. Challenge 1: NetBIOS Enumeration

**Objective:** Retrieve the NetBIOS name table of the target.

**Run from:** Windows PowerShell

**Command:**

```bash
nbtstat -A <MS2_IP> (use a capital -A when giving an IP address)
```

**Steps:**

- Open CMD or PowerShell on Windows.
- Run the command above with the target IP.
- Read the Name, Type and Status columns.
**Expected output:** METASPLOITABLE with types <00>, <03>, <20> (UNIQUE) and WORKGROUP with types <00>, <1E> (GROUP), all Registered.

**Output example:**

![Evidence screenshot 1](images/evidence-01.png)

**Interpretation:** The name table matches the expected result. <00> UNIQUE is the hostname, <00> GROUP is the workgroup, <03> is the messenger service and <20> is the file server service, which confirms Samba/SMB is enabled. The first adapter (192.168.56.10) returned "Host not found" because the query only works through the adapter that is on the target's network (192.168.56.105). The MAC address shows all zeros, which is normal for a Samba host answering NetBIOS queries.

## 3. Challenge 2: Fast Nmap Scan

**Objective:** Quickly list the most common open ports.

**Run from:** Windows PowerShell

**Command:**

```bash
nmap -F <MS2_IP>
```

**Steps:**

- Run the command from CMD or PowerShell.
- Wait for the scan to finish (under a minute).
- Note every port shown as open.
**Expected output:** About 17-18 open ports, including 21 (ftp), 22 (ssh), 23 (telnet), 25 (smtp), 53 (domain), 80 (http), 111 (rpcbind), 139 and 445 (SMB), 512-514, 2049 (nfs), 2121, 3306 (mysql), 5432 (postgresql), 5900 (vnc) and 6000 (X11).

**Output example:**

![Evidence screenshot 2](images/evidence-02.png)

**Interpretation:** The scan finished in 1.41 seconds and found 18 open TCP ports (82 closed ports not shown, so 100 ports scanned). The list covers remote login (ftp, ssh, telnet, rlogin/rsh on 513-514), mail, DNS, web, file sharing (SMB, NFS), databases (MySQL, PostgreSQL) and remote desktop (VNC, X11). This is a very large attack surface for one host. Note that -F only checks the top 100 ports, so services such as 1099, 1524, 6667 and 8180 are only found by the full scan in Challenge 26.

## 4. Challenge 3: DNS Records (backup)

**Objective:** Collect DNS records of any public domain.

**Domain chosen:** google.com

**Run from:** Windows CMD

**Commands:**

- nslookup -type=A <domain>
- nslookup -type=AAAA <domain>
- nslookup -type=MX <domain>
- nslookup -type=NS <domain>
- nslookup -type=ANY <domain> (some servers refuse ANY; this query was not captured)
**Expected output:** A record (IPv4), AAAA record (IPv6), MX (mail server), NS (primary and secondary name servers).

**Output example:**

![Evidence screenshot 3](images/evidence-03.png)

**Output example:**

![Evidence screenshot 4](images/evidence-04.png)

**Interpretation:** All answers are "Non-authoritative", meaning they came from the local resolver's cache and not from Google's own name servers. google.com resolves to six IPv4 addresses (173.194.41.x) and four IPv6 addresses (2404:6800:4001:c01::x), has one mail exchanger (smtp.google.com, preference 10) and four name servers (ns1 to ns4.google.com) with their own A and AAAA records. Everything here is public information, so DNS records give an attacker a map of mail and name-server infrastructure at no risk of detection.

## 5. Challenge 4: SNMPwalk

**Objective:** Read system information through SNMP (UDP 161) using the default community string.

**Feasibility:** Metasploitable 2 does not run SNMP, so no response is expected. This is reported as a negative finding.

**Commands:**

- nmap -sU -p161 <MS2_IP> (CMD as Administrator)
- snmpwalk -v1 -c public <MS2_IP> (Kali)
**Expected output on MS2:** Port 161/udp closed or open|filtered, and Timeout: No Response from <MS2_IP>.

**Output example:**

![Evidence screenshot 5](images/evidence-05.png)

**Interpretation:** The same host was scanned on UDP 161 in Challenge 14 and the port was reported closed, which is the expected negative result. With no SNMP agent there is no community string to guess and nothing for snmpwalk to read.

## 6. Challenge 5: TTL OS Fingerprinting

**Objective:** Guess the target operating system from the TTL value.

**Run from:** Windows PowerShell

**Command:**

```bash
ping <MS2_IP>
```

**Steps:**

- Run the ping and read the TTL value in the reply.
- Compare it with the table: 64 = Linux/Unix, 128 = Windows, 255 = Cisco/BSD.
**Expected output:** Reply from <MS2_IP>: bytes=32 time<1ms TTL=64, which indicates Linux/Unix.

**Output example:**

![Evidence screenshot 6](images/evidence-06.png)

**Interpretation:** All four replies show TTL=64 with 0% loss (9-22 ms, average 14 ms), so the target is a Linux/Unix system one hop away. This also doubles as the connectivity check for the lab. A second ping to 197.0.0.1 failed with "General failure", showing what an unreachable address looks like and that no TTL can be read from it.

## 7. Challenge 6: Anonymous LDAP Query

**Objective:** Test whether an LDAP server (port 389) allows anonymous bind.

**Feasibility:** Metasploitable 2 has no LDAP service, so a connection failure is expected.

**Commands:**

- nmap -p389 --script ldap-rootdse <MS2_IP>
- ldapsearch -x -H ldap://<MS2_IP> -b "dc=example,dc=com" (Kali)
**Expected output on MS2:** 389/tcp closed, and Can't contact LDAP server (-1).

Output example: no screenshot was captured for this challenge.

**Interpretation:** Port 389 does not appear among the 30 open ports found by the full scan in Challenge 26, so there is no LDAP service to bind to anonymously. Challenge 21 (windapsearch) also could not run for the same reason.

## 8. Challenge 7: SMTP VRFY / EXPN (backup)

**Objective:** Check whether the mail server reveals valid usernames.

**Run from:** Kali

**Commands:**

- ncat <MS2_IP> 25
- VRFY root
- VRFY fakeuser
- EXPN admin
**Expected output:** Banner 220 metasploitable.localdomain ESMTP Postfix (Ubuntu); a real user returns 252 2.0.0 root; a fake user returns 550 5.1.1 ... User unknown; EXPN returns 502 ... command not recognized.

**Output example:**

![Evidence screenshot 7](images/evidence-07.png)

**Interpretation:** The banner was returned and identifies the host (metasploitable.localdomain) and the software (Postfix on Ubuntu). The VRFY and EXPN lines were typed after the server had already closed the idle connection (421 4.4.2 ... timeout exceeded), so the command not found messages come from the local Kali shell and not from the mail server. The test therefore needs to be repeated with the commands typed straight after the banner. The nmap scan in Challenge 26 does list VRFY among the commands the server supports, so the technique should work. A real user returning 252 while a fake one returns 550 would let an attacker build a valid username list.

## 9. Challenge 8: NTP Enumeration

**Objective:** List the time peers and stratum levels of an NTP server.

**Feasibility:** Metasploitable 2 does not run NTP. MS2 is tested to show it is absent, then a public NTP server is enumerated for the peer table.

**Commands:**

- nmap -sU -p123 <MS2_IP> (CMD as Administrator)
- w32tm /stripchart /computer:<NTP_SERVER> /samples:3 /dataonly (CMD)
- ntpq -p <NTP_SERVER> (Kali)
**Expected output:** For MS2, no NTP response. For a public server, a peer list with remote, refid, st (stratum), when, poll and reach columns, and a * marking the selected peer.

Output example: no screenshot was captured for this challenge.

**Interpretation:** In a peer table, * marks the currently selected peer and st is the stratum level (1 is closest to the time source). The only NTP evidence captured in this lab is the public-server query in Challenge 28, which reports time.windows.com at stratum 4.

## 10. Challenge 9: FTP Banner

**Objective:** Identify the FTP service and its version.

**Run from:** Windows PowerShell

**Command:**

```bash
ncat <MS2_IP> 21
```

**Steps:**

- Run the command and read the first line returned.
- Press Ctrl+C to exit.
**Expected output:** 220 (vsFTPd 2.3.4)

**Output example:**

![Evidence screenshot 8](images/evidence-08.png)

**Version noted:** vsFTPd 2.3.4

**Interpretation:** The server announces its exact software and version without any login. vsFTPd 2.3.4 is a version known to contain a backdoor (CVE-2011-2523), so the banner alone is enough to flag this service as high risk.

## 11. Challenge 10: Anonymous FTP Login

**Objective:** Test whether the FTP server allows anonymous access.

**Run from:** Windows PowerShell

**Command:**

```bash
ftp <MS2_IP>
```

**Steps:**

- At User, type anonymous.
- At Password, type any value (for example a@a.com).
- Type dir to list the directory.
- Type bye to exit.
**Expected output:** 331 Please specify the password. then 230 Login successful. The directory is probably empty.

**Output example:**

![Evidence screenshot 9](images/evidence-09.png)

**Interpretation:** The server accepted the anonymous login (230 Login successful) and the directory listing completed (226 Directory send OK) with no files shown, so the directory is empty. The result matches the expected output. Anonymous access is a misconfiguration even with an empty directory, because it gives an unauthenticated foothold on the host. The full scan in Challenge 26 confirms it with the ftp-anon script.

## 12. Challenge 11: SMB NSE Enumeration

**Objective:** Discover the SMB operating system, workgroup and users.

**Run from:** Windows PowerShell

**Commands:**

- nmap --script smb-os-discovery,smb-enum-users -p445 <MS2_IP> (both scripts in one run)
**Expected output (first script):** OS: Unix (Samba 3.0.20-Debian), computer name metasploitable, domain name localdomain.

**Expected output (second script):** A list of Linux accounts such as root, daemon, bin, sys, msfadmin, user, service and postgres, each with a RID.

**Output example:**

![Evidence screenshot 10](images/evidence-10.png)

**Interpretation:** smb-os-discovery returned the expected values: OS Unix (Samba 3.0.20-Debian), computer name metasploitable, domain localdomain and FQDN metasploitable.localdomain. Samba 3.0.20 is an old release with known remote-code-execution flaws (for example CVE-2007-2447). smb-enum-users printed no user list in this run, so the accounts were collected with enum4linux in Challenge 12. Those accounts are Linux accounts (root, msfadmin, daemon and so on) and not Windows accounts such as Administrator or Guest, because Samba on Linux exposes the Unix account database.

## 13. Challenge 12: Enum4linux (backup)

**Objective:** Enumerate users, groups, NetBIOS info and SMB shares.

**Run from:** Kali (enum4linux does not run natively on Windows)

**Command:**

```bash
enum4linux -a <MS2_IP>
```

**Expected output:** Workgroup name, user list, group list, and shares such as print$, tmp, opt and IPC$.

**Output example:**

![Evidence screenshot 11](images/evidence-11.png)

**Output example:**

![Evidence screenshot 12](images/evidence-12.png)

**Interpretation:** The null session returned 35 accounts with their RIDs, including root (0x3e8), msfadmin (0xbb8), user (0xbba), service (0xbbc), postgres, mysql, ftp and many system accounts. The accounts user, msfadmin and service carry the flag 0x10 (normal, enabled), whereas the system accounts carry 0x11 (disabled), which points to the three accounts most likely to be used for login attacks. The shares are print$, tmp, opt, IPC$ and ADMIN$. The mapping test shows that only tmp can be accessed without credentials (Mapping: OK, Listing: OK), while the others are denied. The workgroup is WORKGROUP with METASPLOITABLE as master, and enum4linux had to fall back to SMB1 to list it, a sign of an outdated Samba version.

## 14. Challenge 13: NFS Exports

**Objective:** List the directories shared over NFS.

**Run from:** Kali

**Command:**

```bash
nmap -p111 --script nfs-showmount <MS2_IP>
```

**Expected output:** nfs-showmount: / *, meaning the whole filesystem is exported to every host.

**Output example:**

![Evidence screenshot 13](images/evidence-13.png)

**Interpretation:** The output shows / *, so the root of the filesystem is exported to every host. That is far more severe than the /home example in the lab brief, because anyone on the network could mount the entire filesystem and read (or, depending on the export options, change) any file, including /etc/shadow and SSH keys.

## 15. Challenge 14: SNMP NSE

**Objective:** Use Nmap scripts to pull the OS description and running processes over SNMP.

**Feasibility:** Same limitation as Challenge 4: MS2 has no SNMP service.

**Run from:** Windows (CMD as Administrator)

**Commands:**

- nmap -sU -p161 --script=snmp-sysdescr <MS2_IP>
- nmap -sU -p161 --script=snmp-processes <MS2_IP>
**Expected output on MS2:** 161/udp closed or open|filtered with no script output.

**Expected output on an SNMP-enabled host:** OS description and a list of running processes.

**Output example:**

![Evidence screenshot 14](images/evidence-14.png)

**Interpretation:** Both scans report 161/udp closed snmp and neither script printed anything, which is the expected negative result. A closed UDP port means the host replied with an ICMP port-unreachable, so SNMP is clearly not running. This also confirms the result expected in Challenge 4.

## 16. Challenge 15: DNS Zone Transfer

**Objective:** Check whether a DNS server allows a full zone transfer (AXFR).

**Target:** zonetransfer.me is a public domain that is intentionally configured to allow zone transfers for training, with name server nsztm1.digi.ninja.

**Run from:** Windows CMD

**Commands:**

- nslookup
- server nsztm1.digi.ninja
- ls -d zonetransfer.me
- exit
Optional (Kali): dig axfr zonetransfer.me @nsztm1.digi.ninja and dnsrecon -d zonetransfer.me -t axfr

**Expected output:** If misconfigured, a full list of DNS records (A, MX, NS, TXT and more). If secure, Transfer failed or Query refused.

**Output example:**

![Evidence screenshot 15](images/evidence-15.png)

**Interpretation:** The transfer succeeded and returned the entire zone: the SOA record, MX records pointing to Google mail servers, A, AAAA and NS records, SRV and PTR records, and TXT records. Some of these are far more revealing than normal DNS answers, such as the internal-looking hosts (dc-office, canberra-office, asfdbbox), the HINFO record that gives a machine type and OS, a TXT record with a person's name, phone number and email, and a TXT record named cmdexec. On a real target a transfer like this hands an attacker a complete inventory of hosts and contacts. The fix is to restrict AXFR to the secondary name servers only. A refused transfer against a second server was not captured.

## 17. Challenge 16: Version Detection

**Objective:** Identify service names and versions on all open ports.

**Run from:** Windows PowerShell

**Command:**

```bash
nmap -sV <MS2_IP> (this can take 1-2 minutes)
```

**Expected output (key lines):** vsftpd 2.3.4, OpenSSH 4.7p1, Postfix smtpd, ISC BIND 9.4.2, Apache httpd 2.2.8, Samba smbd 3.X - 4.X, ProFTPD 1.3.1, MySQL 5.0.51a, PostgreSQL 8.3.x, VNC (protocol 3.3).

**Output example:**

![Evidence screenshot 16](images/evidence-16.png)

**Output example:**

![Evidence screenshot 17](images/evidence-17.png)

**Versions noted for SSH / HTTP / FTP / SQL:** OpenSSH 4.7p1 (Debian 8ubuntu1); Apache httpd 2.2.8 and Apache Tomcat/Coyote JSP engine 1.1; vsftpd 2.3.4; MySQL 5.0.51a-3ubuntu5 and PostgreSQL 8.3.0 - 8.3.7.

**Interpretation:** The scan took 161 seconds and identified 23 open services (977 closed ports not shown). Almost every version is a 2007-2008 release, which is far past end of life. Several findings stand out: vsftpd 2.3.4 (backdoor), a service on port 1524 labelled "Metasploitable root shell" (a bind shell that hands out root access), UnrealIRCd on 6667, and Java RMI on 1099, which are all well-known weak points. Port 2121 could not be identified (ccproxy-ftp?). The Service Info line gives hostnames metasploitable.localdomain and irc.Metasploitable.LAN, with OS Unix/Linux and the CPE linux_kernel.

## 18. Challenge 17: OS Detection

**Objective:** Fingerprint the target operating system.

**Run from:** Windows PowerShell (as Administrator)

**Command:**

```bash
nmap -O <MS2_IP>
```

**Expected output:** Running: Linux 2.6.X; OS details: Linux 2.6.9 - 2.6.33; Network Distance: 1 hop. If there is no exact match, Nmap shows "Aggressive OS guesses" with percentages.

**Output example:**

![Evidence screenshot 18](images/evidence-18.png)

**Interpretation:** The first attempt used -0 (zero) by mistake and Nmap rejected it as an illegal option. The corrected -O run listed the open ports but then reported "No exact OS matches for host" and printed the raw TCP/IP fingerprint, with no aggressive guesses and so no accuracy percentage. The OS is still clearly Linux/Unix from the other evidence: TTL 64 (Challenge 5), Samba on Unix (Challenge 11) and the linux_kernel CPE in the version scan (Challenge 16). The full scan in Challenge 26 gave the same no-match result. Combining several techniques is more reliable than trusting one.

## 19. Challenge 18: Finger Enumeration

**Objective:** Check whether the finger service reveals logged-in users.

**Feasibility:** MS2 does not run the finger service, so a refusal is the expected (service-disabled) result.

**Run from:** Kali

**Commands:**

- finger @<MS2_IP>
- nmap -p 79 -sV <MS2_IP>
**Expected output:** Connection refused from finger, and port 79/tcp closed.

**Output example:**

![Evidence screenshot 19](images/evidence-19.png)

**Interpretation:** finger @<MS2_IP> and finger root@<MS2_IP> both returned Connection refused, and Nmap reports 79/tcp closed finger. This is the expected negative result: the finger daemon is not running, so no user information leaks this way. (The mass_dns warning is only about reverse DNS and does not affect the scan.)

## 20. Challenge 19: RPC Info

**Objective:** List the RPC services registered on the target.

**Run from:** Kali

**Command:**

```bash
rpcinfo -p <MS2_IP> (the Nmap alternative is nmap -sV -p111 --script=rpcinfo <MS2_IP>)
```

**Expected output:** A table listing rpcbind (100000), nfs (100003) on 2049, mountd (100005), nlockmgr (100021) and status (100024).

**Output example:**

![Evidence screenshot 20](images/evidence-20.png)

**Interpretation:** The portmapper on port 111 lists five services: portmapper (100000), status (100024), nfs (100003, versions 2-4 on 2049), nlockmgr (100021) and mountd (100005). The NFS and mountd entries explain why the filesystem export in Challenge 13 is reachable. The status, nlockmgr and mountd ports are dynamic and differ between runs (the full scan in Challenge 26 shows other port numbers), so they should be re-read each time instead of reused.

## 21. Challenge 20: DNSSEC Enumeration

**Objective:** Look for an NSEC chain that exposes extra DNS names.

**Feasibility:** The BIND server on MS2 is not DNSSEC-signed, so no NSEC data is expected. A DNSSEC-signed public zone (cloudflare.com) was used for the lookup instead.

**Run from:** Windows CMD

**Commands:**

- nslookup -type=DNSKEY <domain>
- nmap -p53 --script dns-nsec-enum --script-args dns-nsec-enum.domains=<domain> <DNS_SERVER_IP>
**Expected output:** On a zone using NSEC, a list of names that are not normally visible. On MS2 or an unsigned zone, no NSEC records are returned.

**Output example:**

![Evidence screenshot 21](images/evidence-21.png)

**Interpretation:** The Windows nslookup does not support the DNSKEY query type (unknown query type: DNSKEY) and fell back to returning cloudflare.com's A and AAAA addresses, so the DNSSEC keys could not be listed this way (a Linux dig DNSKEY would be needed). The dns-nsec-enum scan against the lab resolver (192.168.0.1) shows 53/tcp filtered, so the script could not run and returned no NSEC names. The result is negative, but because the resolver blocks TCP 53 it does not prove that cloudflare.com's zone cannot be walked.

## 22. Challenge 21: Windapsearch LDAP

**Objective:** List privileged Active Directory groups over LDAP.

**Feasibility:** This needs an Active Directory domain controller and valid domain credentials, so it cannot be done against Metasploitable 2. The challenge is documented as not applicable.

**Run from:** Kali

**Command:**

```bash
python3 windapsearch.py -d domain.local -u user -p pass --groups
```

Alternative on a domain-joined Windows machine (CMD): net group /domain

**Expected output:** Domain Admins, Enterprise Admins, Schema Admins and Domain Users, which identifies the privileged groups.

**Output example:**

![Evidence screenshot 22](images/evidence-22.png)

**Interpretation:** The command failed with No such file or directory because windapsearch is not installed on this Kali VM, and in any case the lab has no domain controller or domain credentials. The challenge is therefore not applicable here. On a real Active Directory network the same query would list privileged groups, which tells an attacker which accounts to target.

## 23. Challenge 22: Correlation Table

**Objective:** Merge usernames found through at least 3 different sources into one table.

**Steps:**

- Reuse the results from the earlier challenges (SMB users from Challenge 11 or 12, SMTP VRFY from Challenge 7, FTP from Challenge 10).
- Add one row per username per source.
- Fill the Group column where a source shows it, otherwise put a dash.
| Source | Username | Group | Notes |
| --- | --- | --- | --- |
| SMB (smb-enum-users, Challenge 11) | - | - | No user list returned in this run, users were taken from enum4linux instead |
| SMTP (VRFY, Challenge 7 / 26) | root | - | VRFY listed as supported (Challenge 26); the manual reply was not captured because the session timed out |
| FTP (Challenge 10) | anonymous | - | 230 Login successful |
| Enum4linux (Challenge 12) | msfadmin | - | RID 0xbb8 via null session |
| Enum4linux (Challenge 12) | root | - | RID 0x3e8; SID RID cycling also lists METASPLOITABLE\root |
| Enum4linux (Challenge 12) | user | - | RID 0xbba (just a user,111,,) |
| Enum4linux (Challenge 12) | postgres | - | RID 0x4c0 (PostgreSQL administrator,,,) |
| Enum4linux (Challenge 12) | mysql | - | RID 0x4c2 (MySQL Server,,,) |
| Enum4linux (Challenge 12) | ftp | - | RID 0x4be |
| Enum4linux (Challenge 12) | service | - | RID 0xbbc |

**Interpretation:** Three different sources (SMB/enum4linux, SMTP and FTP) contribute usernames. Collecting them in one table shows which names recur: root and ftp appear in several places, and service accounts such as postgres, mysql and ftp reveal which services are installed. The login accounts msfadmin, user and service are the best candidates for password guessing against SSH, Telnet or FTP.

## 24. Challenge 23: DNS Cache Snooping

**Objective:** Find out whether a DNS server has a given name in its cache.

**Feasibility:** Some servers answer REFUSED or SERVFAIL to non-recursive queries, which is recorded as the result.

**Run from:** Windows CMD

**Commands:**

- nslookup
- server <DNS_IP>
- set norecurse
- <popular domain> (google.com)
- <a rarely used or random domain> (totallyrandom.com)
**Expected output:** An IP address returned means the name is cached. No answer or a non-existent domain result means it is not cached.

**Output example:**

![Evidence screenshot 23](images/evidence-23.png)

**Explain the snooping logic:** A non-recursive query tells the server to answer only from its own cache. If it answers, someone using that server recently looked the name up.

**Interpretation:** The lab resolver (192.168.0.1) answered the non-recursive query for google.com with Server failed, and no answer was shown for totallyrandom.com. Neither name could be confirmed as cached, so snooping did not work on this resolver. This is the safer behaviour: a resolver that answers non-recursive queries leaks which sites its users have visited.

## 25. Challenge 24: Wireshark OS Detection (backup)

**Objective:** Fingerprint the OS from the TCP SYN/ACK packet.

**Run from:** Kali (Wireshark on eth0)

**Steps:**

- Open Wireshark and start capturing on the network adapter connected to the lab network.
- Run nmap -p22 <MS2_IP>.
- Stop the capture.
- Apply the filter tcp.flags.syn==1 && tcp.flags.ack==1 && ip.src==<MS2_IP>.
- Click a packet and expand the IP header (TTL) and TCP header (Window size).
**Expected output:** TTL = 64 (Linux) and a window size of about 5792 (Linux 2.6 kernel). The value may differ slightly.

**Output example:**

![Evidence screenshot 24](images/evidence-24.png)

**Interpretation:** The SYN/ACK reply from 192.168.56.104 port 22 to the Kali host (192.168.56.102) shows Time to Live = 64 and a TCP window size of 5840 with MSS 1460. The TTL matches the Linux value from Challenge 5 and the window is close to the expected 5792, both typical of a Linux 2.6 kernel. The Nmap scan then closed the connection with a RST, which is the half-open (SYN) scan behaviour. The capture also shows the ARP exchange that revealed the target's MAC address (08:00:27:4c:dc:d7).

## 26. Challenge 25: IKE Scan VPN Fingerprinting

**Objective:** Identify the authentication type, hash and encryption of an IPsec VPN gateway.

**Feasibility:** Metasploitable 2 has no IPsec VPN service, so the scan is run to show the negative result.

**Run from:** Kali

**Commands:**

- nmap -sU -p500 <IP>
- ike-scan <IP>
**Expected output on MS2:** 500/udp closed and 0 returned handshake; 0 returned notify.

**Expected output on a VPN gateway:** Authentication type (PSK or RSA), hash algorithm (SHA1 or SHA256) and encryption algorithm (AES128 or AES256).

**Output example:**

![Evidence screenshot 25](images/evidence-25.png)

**Interpretation:** Nmap reports 500/udp open|filtered isakmp instead of the expected closed. For UDP this only means that no reply was received, so it is inconclusive. ike-scan settles the question: 0 returned handshake; 0 returned notify, meaning nothing on the target speaks IKE, so there is no VPN to fingerprint.

## 27. Challenge 26: Full Enumeration Profile

**Objective:** Build one complete enumeration profile of Metasploitable 2 from the earlier results.

**Run from:** Windows PowerShell (as Administrator)

**Command:**

```bash
nmap -A -p- <MS2_IP> -oN full_profile.txt (this can take several minutes)
```

**Output example:**

![Evidence screenshot 26](images/evidence-26.png)

**Output example:**

![Evidence screenshot 27](images/evidence-27.png)

**Output example:**

![Evidence screenshot 28](images/evidence-28.png)

| # | Section | Source (challenge) | Expected on MS2 | Observed result |
| --- | --- | --- | --- | --- |
| 1 | Open ports | nmap -p- (Challenge 2) | About 30 open TCP ports, including 1099, 1524, 6667, 8180 | 30 open TCP ports (65505 closed), including 1099, 1524, 3632, 6667, 6697, 8180 and 8787 |
| 2 | OS fingerprint | nmap -O (Challenge 17) | Linux 2.6.x | No exact match; Unix/Linux (CPE linux_kernel); 1 hop |
| 3 | Service versions | nmap -sV (Challenge 16) | vsftpd 2.3.4, OpenSSH 4.7p1, Apache 2.2.8, Samba, MySQL, and others | vsftpd 2.3.4, OpenSSH 4.7p1, Apache 2.2.8, Samba 3.0.20, MySQL 5.0.51a, PostgreSQL 8.3.x, distccd, UnrealIRCd, Tomcat 5.5 |
| 4 | SMB users/shares | Challenges 11, 12 | Linux accounts, shares such as tmp and opt | 35 Linux accounts; shares print$, tmp, opt, IPC$, ADMIN$ (only tmp open) |
| 5 | DNS architecture | Port 53 | ISC BIND 9.4.2, host metasploitable.localdomain | ISC BIND 9.4.2 (bind.version 9.4.2); host metasploitable.localdomain |
| 6 | LDAP users/groups | Challenge 6 | Not present (389 closed) | Not present (389 is not among the open ports) |
| 7 | NFS exports | Challenge 13 | / * | / * (rpcbind 111, nfs 2049, mountd, nlockmgr, status) |
| 8 | SNMP info | Challenges 4, 14 | Not present (161/udp closed) | 161/udp closed (Challenge 14) |
| 9 | NTP topology | Challenges 8, 28 | Not present (123/udp closed) | Not confirmed on MS2 (UDP scan not captured); public server time.windows.com at stratum 4 (Challenge 28) |
| 10 | RPC services | Challenge 19 | rpcbind, nfs, mountd, nlockmgr, status | portmapper, status, nfs, nlockmgr, mountd |

**Interpretation:** The full scan took about 254 seconds and found 30 open TCP ports, 12 more than the fast scan in Challenge 2. The extra ports expose high-impact services: the root bind shell on 1524, distccd on 3632, UnrealIRCd on 6667/6697, Ruby DRb on 8787 and Tomcat on 8180. Other notable details: FTP allows anonymous login (ftp-anon), SMTP offers VRFY and supports SSLv2 with weak MD5 and export ciphers, the SSL certificate expired in 2010, MySQL leaks its version and salt, and VNC uses only password authentication. SMB message signing is disabled ("dangerous, but default"), which allows relay attacks. The OS fingerprint again returned no exact match, but the Service Info still identifies Unix/Linux at one network hop (10.84 ms).

## 28. Challenge 27: IPv6 Discovery

**Objective:** Find the IPv6 address of the target and scan it.

**Steps:**

- On Metasploitable 2, run ifconfig and note the inet6 addr that starts with fe80 (link-local).
- On Windows, run netsh interface ipv6 show interfaces and note the interface index (Idx) of the lab adapter.
- Test reachability with ping -6 <fe80_address>%<Idx>.
- Scan with nmap -6 -sT -Pn <fe80_address>%<Idx>.
- Try nmap -6 -O <fe80_address>%<Idx>; OS detection over link-local IPv6 may fail, so record whatever result is returned.
**Expected output:** The IPv6 address, and fewer open services than over IPv4, since many MS2 services listen only on IPv4.

**Output example:**

![Evidence screenshot 29](images/evidence-29.png)

**Output example:**

![Evidence screenshot 30](images/evidence-30.png)

**Output example:**

![Evidence screenshot 31](images/evidence-31.png)

**Interpretation:** ifconfig on MS2 shows the IPv4 address 192.168.56.104 and the link-local IPv6 address fe80::a00:27ff:fe4c:dcd7/64. This address is derived from the MAC address (08:00:27:4c:dc:d7), so anyone who sees the MAC can work out the IPv6 address. On Windows, netsh lists the interfaces and the lab adapter is Idx 10 (Ethernet 2, the host-only adapter seen in Challenge 1). ping -6 fe80::a00:27ff:fe4c:dcd7%10 got 4 of 4 replies (0% loss, average 8 ms), so the target answers on IPv6 even though IPv6 is rarely monitored. The nmap -6 scan output was not captured.

## 29. Challenge 28: NTP Trace

**Objective:** Trace an NTP server back to its upstream time source.

**Feasibility:** MS2 has no NTP service, so a public NTP server (time.windows.com) was used. ntptrace is deprecated, so the Windows command below gives the same idea.

**Run from:** Windows CMD

**Commands:**

- w32tm /monitor /computers:<NTP_SERVER> (CMD)
- ntptrace <NTP_SERVER> (Kali, if available)
**Expected output:** A chain such as server1 (stratum 3), then server2 (stratum 2), then a GPS or atomic source (stratum 1), or on Windows the stratum, offset and reference ID of the server.

**Output example:**

![Evidence screenshot 32](images/evidence-32.png)

**Interpretation:** time.windows.com (52.148.114.188, port 123) answered with a 16 ms delay, a clock offset of about -0.67 seconds from the local machine, and stratum 4. A stratum of 4 means the server syncs from a stratum 3 source, and the RefID shows which upstream host that is. The warning notes that the reverse-name lookup of the RefID is best effort and may not be accurate. This is the kind of topology information NTP enumeration reveals about how time is distributed.

## 30. Challenge 29: SMTP Enumeration via Nmap (backup)

**Objective:** Enumerate SMTP users and test for an open relay.

**Run from:** Windows PowerShell

**Commands:**

- nmap -p25 --script=smtp-enum-users <MS2_IP>
- nmap -p25 --script=smtp-open-relay <MS2_IP>
**Expected output:** A list of discovered usernames if the server allows it (results can vary), and an open-relay test result, most likely stating that the server does not appear to be an open relay.

**Output example:**

![Evidence screenshot 33](images/evidence-33.png)

**Output example:**

> No screenshot was included for this output.

**Interpretation:** smtp-enum-users found no usernames: the RCPT method returned "an unhandled status code", so the server did not answer the way the script expects. smtp-open-relay reports that the server does not seem to be an open relay (all tests failed, which took 57 seconds), so it cannot be used to send spam. The mail server is therefore reasonably configured against these two checks, although VRFY is still advertised (Challenge 26) and can be tried manually as in Challenge 7.

## 31. Challenge 30: Final CTF Enumeration

**Objective:** Identify as many of the listed enumeration findings as possible. The lab brief awards full marks for at least 10 of 13 categories, and lists 11 findings.

**Method:** The evidence from Challenges 1-29 is checked against each category. Metasploitable 2 covers most of them; categories it cannot show were tested on public or extra targets (a public zone for the DNS transfer, a public NTP server).

| # | Category | Challenge | Observed on MS2 | Found (Yes / No) |
| --- | --- | --- | --- | --- |
| 1 | OS: Linux (Ubuntu/Debian) | 17 | TTL 64, Unix/Linux in Service Info, Samba on Unix | Yes |
| 2 | Dozens of open ports | 2, 26 | 18 ports in the fast scan, 30 in the full scan | Yes |
| 3 | SMB guest/null login allowed | 11, 12 | Null session listed 35 users and 5 shares; tmp accessible | Yes |
| 4 | SNMP public string works | 4, 14 | 161/udp closed | No (not running) |
| 5 | DNS zone transfer enabled | 15 | Full AXFR on zonetransfer.me (public training zone) | Yes (public zone, not MS2) |
| 6 | LDAP anonymous bind allowed | 6 | 389 not open; windapsearch not applicable | No (not running) |
| 7 | NFS export | 13 | / exported to everyone | Yes |
| 8 | SMTP VRFY shows valid users | 7 | VRFY supported (Challenge 26); manual replies not captured | Partly |
| 9 | IKE scan shows PSK support | 25 | 0 returned handshake | No (not running) |
| 10 | IPv6 address responding | 27 | fe80::a00:27ff:fe4c:dcd7 answered ping -6 | Yes (link-local) |
| 11 | NTP pointing to upstream servers | 8, 28 | time.windows.com, stratum 4 (public server) | Yes (public server, not MS2) |

**Interpretation:** Seven of the 11 categories were found outright (OS, open ports, SMB null session, zone transfer, NFS export, IPv6 and NTP), and one more (SMTP VRFY) is supported by the scan but needs a clean manual test to be counted fully. The three categories that came back negative (SNMP, LDAP and IKE) are services that Metasploitable 2 does not run, which is itself a valid finding. Of the positive results, the zone transfer and NTP evidence came from public servers and not from MS2. Overall the target is highly exposed: legacy services, null-session SMB, an NFS export of / and several known backdoors can all be discovered without credentials.

## 32. Summary of Findings

| Challenge | Service / Port | Key finding | Risk (Low / Medium / High) |
| --- | --- | --- | --- |
| 1 NetBIOS | NetBIOS / 137 | Hostname, workgroup and file-server service exposed | Low |
| 2 Fast scan | Multiple | 18 open ports in the top 100 | Medium |
| 3 DNS records | DNS / 53 | Public A, AAAA, MX and NS records of google.com | Low |
| 4 SNMPwalk | SNMP / 161 | No SNMP service (161/udp closed) | Low |
| 5 TTL fingerprint | ICMP | TTL 64 indicates Linux/Unix | Low |
| 6 LDAP | LDAP / 389 | No LDAP service; port 389 not open | Low |
| 7 SMTP VRFY | SMTP / 25 | Postfix banner exposed; VRFY supported, manual test timed out | Medium |
| 8 NTP | NTP / 123 | No NTP evidence on MS2; public server checked in Challenge 28 | Low |
| 9 FTP banner | FTP / 21 | vsFTPd 2.3.4 banner (backdoor CVE-2011-2523) | High |
| 10 Anonymous FTP | FTP / 21 | Anonymous login allowed, directory empty | Medium |
| 11 SMB NSE | SMB / 445 | Samba 3.0.20-Debian, host metasploitable.localdomain | High |
| 12 Enum4linux | SMB / 139, 445 | 35 accounts via null session; tmp share accessible | High |
| 13 NFS exports | NFS / 2049 | Whole filesystem (/) exported to everyone | High |
| 14 SNMP NSE | SNMP / 161 | 161/udp closed, no script output | Low |
| 15 Zone transfer | DNS / 53 | Full AXFR succeeded on zonetransfer.me | High |
| 16 Version detection | Multiple | 23 services, mostly outdated versions plus a root bind shell on 1524 | High |
| 17 OS detection | OS | No exact match; Linux indicators from other tests | Low |
| 18 Finger | Finger / 79 | Connection refused, port closed | Low |
| 19 RPC info | RPC / 111 | portmapper, nfs, mountd, nlockmgr and status registered | Medium |
| 20 DNSSEC | DNS / 53 | No NSEC data; resolver filters TCP 53; Windows nslookup lacks DNSKEY | Low |
| 21 Windapsearch | LDAP / 389 | Not applicable (no AD, tool not installed) | Low |
| 22 Correlation table | Multiple | Usernames merged from FTP, SMTP and SMB/enum4linux | Medium |
| 23 DNS cache snooping | DNS / 53 | Non-recursive query refused (Server failed) | Low |
| 24 Wireshark OS detection | TCP | TTL 64 and window 5840 match Linux 2.6 | Low |
| 25 IKE scan | IKE / 500 | 0 handshakes returned; no VPN service | Low |
| 26 Full profile | Multiple | 30 open ports, SMB signing disabled, bind shell, expired certificate | High |
| 27 IPv6 discovery | IPv6 | Link-local address fe80::a00:27ff:fe4c:dcd7 answers ping | Low |
| 28 NTP trace | NTP / 123 | time.windows.com at stratum 4 with upstream RefID | Low |
| 29 SMTP via Nmap | SMTP / 25 | Not an open relay; user enumeration via RCPT failed | Low |
| 30 Final CTF | Multiple | 7 of 11 categories found, 1 partly, 3 not present on MS2 | High |

## 33. Conclusion and Recommendations

**Conclusion:** Enumeration of Metasploitable 2 from Windows and Kali showed that the target exposes far more than it should without any credentials. Quick scans (Challenges 2, 5 and 9) were enough to find 18 open ports, identify Linux from the TTL and read the vsFTPd 2.3.4 banner, and deeper techniques turned that into a full picture: 35 user accounts and an accessible tmp share through SMB null sessions, the entire filesystem exported over NFS, anonymous FTP, a root bind shell on port 1524, and a stack of end-of-life software (Samba 3.0.20, Apache 2.2.8, OpenSSH 4.7p1, MySQL 5.0.51a, UnrealIRCd, distccd). The negative results (SNMP, LDAP, finger, IKE, open SMTP relay) were also useful, since they show which services are absent and so narrow the attack surface. Public targets demonstrated the DNS zone transfer and NTP checks. Limits of this run: the VRFY test (Challenge 7), the nmap -6 scan (Challenge 27) and Challenges 4, 6 and 8 have no screenshot, and the DNSSEC and cache-snooping tests were limited by the lab resolver.

Recommended mitigations:

- Remove or upgrade end-of-life software (vsFTPd 2.3.4, Samba 3.0.20, UnrealIRCd, distccd, Apache 2.2.8, OpenSSH 4.7p1) and disable services that are not needed (telnet, rsh/rlogin/rexec, the bind shell on 1524, Java RMI, DRb, VNC, X11).
- Disable anonymous FTP and restrict who can reach FTP, SSH and database ports with a host firewall.
- Disable SMB null sessions (restrict anonymous), remove the open tmp share, enable SMB signing, and use SMB versions that are still supported.
- Restrict NFS exports to named hosts with root_squash and never export /; also firewall rpcbind (111) and the dynamic RPC ports.
- Limit DNS zone transfers (AXFR) to the secondary name servers only, and keep DNS resolvers from answering non-recursive queries from outside.
- Turn off VRFY and EXPN in Postfix (disable_vrfy_command = yes), and keep the server from acting as an open relay.
- Hide service banners and versions where possible, and monitor for scans (IDS/IPS, log review) since most of this information was collected from a single host in a few minutes.
## 34. References

- Nmap Reference Guide: https://nmap.org/book/man.html
- Metasploitable 2: https://www.vulnhub.com/entry/metasploitable-2,29/
