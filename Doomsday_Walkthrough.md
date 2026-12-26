# Doomsday — VulnHub Walkthrough

**Course:** IKB21403 — Vulnerability Analysis (Lab 8)
**Machine:** Doomsday (VulnHub, by c0rruptedb1t)
**Author:** Muhammad Hayat bin Abdullah
**Environment:** Kali Linux (attacker) + Doomsday two-VM setup, VirtualBox host-only network
**Date:** 26 December 2026 *(edit as needed)*

> 📸 Insert your own screenshots in each **Evidence** block before submitting (lecturer requires evidence inline).

---

## Table of Contents
1. [Overview](#1-overview)
2. [Lab Setup](#2-lab-setup)
3. [Reconnaissance & Scanning](#3-reconnaissance--scanning)
4. [Web Enumeration](#4-web-enumeration)
5. [SQL Injection — Authentication Bypass](#5-sql-injection--authentication-bypass)
6. [SQL Injection — Data Extraction (UNION)](#6-sql-injection--data-extraction-union)
7. [SQL Injection — Arbitrary File Read (LOAD_FILE)](#7-sql-injection--arbitrary-file-read-load_file)
8. [Developer Package — Download, Crack & Extract](#8-developer-package--download-crack--extract)
9. [Package Analysis (Project Atlas + Dev Tool)](#9-package-analysis-project-atlas--dev-tool)
10. [The Custom Service on Port 30109](#10-the-custom-service-on-port-30109)
11. [Binary Reverse Engineering & Patching](#11-binary-reverse-engineering--patching)
12. [Reaching the Developer Portal](#12-reaching-the-developer-portal)
13. [Final Gate — Server-Side Approval](#13-final-gate--server-side-approval)
14. [Findings Summary (CVE/CWE/CVSS)](#14-findings-summary-cvecwecvss)
15. [Remediation](#15-remediation)
16. [Conclusion](#16-conclusion)

---

## 1. Overview

Doomsday is a boot-to-root CTF built around a fictional "Stheno Corporation" that runs a doomsday device. The environment uses **two VMs**:

- **Control Server** — `192.168.56.105` (web app + custom developer service)
- **Doomsday Server** — `192.168.56.107` (serves the flag, proxied through the control server)

The goal is to compromise the control server, reach the developer tooling, and disable the device so the flag is served.

---

## 2. Lab Setup

| Host | IP | Role |
|---|---|---|
| Kali (attacker) | 192.168.56.106 | Testing machine |
| Control Server | 192.168.56.105 | Web app + dev service (port 30109) |
| Doomsday Server | 192.168.56.107 | Serves flag / countdown |

All machines run on a VirtualBox **host-only** network (`192.168.56.0/24`).

> ⚠️ Note from testing: the control server (.105) is fragile and crashes under burst/parallel requests. Use single, sequential requests (`gobuster -t 1`, avoid `nmap -sC -T4`), and reset only the control server when it stops responding.

---

## 3. Reconnaissance & Scanning

```bash
nmap -sV -p- 192.168.56.105
```

Key open ports on the control server:

```
22/tcp    open  ssh
80/tcp    open  http
30109/tcp open  unknown   (custom "Stheno Dev Tool" service)
```

**Evidence:** *(insert nmap screenshot)*

---

## 4. Web Enumeration

Browsing to `http://192.168.56.105/` shows a countdown page. Directory enumeration reveals a **login portal**:

```bash
gobuster dir -u http://192.168.56.105/ -w /usr/share/wordlists/dirb/common.txt -t 1
```

Found: `/login/` — a username/password login form.

**Evidence:** *(insert login page screenshot)*

---

## 5. SQL Injection — Authentication Bypass

The login form is vulnerable to SQL injection. A classic authentication bypass logs us in:

```
Username: ' OR 1=1-- -
Password: anything
```

This confirms the `WHERE` clause is injectable (**CWE-89: SQL Injection**).

**Evidence:** *(insert auth-bypass screenshot)*

---

## 6. SQL Injection — Data Extraction (UNION)

Using a UNION-based injection (the query returns **one** column), the `users` table was dumped:

| Account | Password (hash) | accountType |
|---|---|---|
| SOP | `342156c488b0c89d77cbaf1072a2d429` (MD5) | -1 |
| admin | *(NULL / empty)* | 1 |

Account types observed in the application logic: **-1 = SOP, 1 = Admin, 2 = Developer**.

The SOP MD5 hash was tested against `rockyou.txt`, rule-based mutations, double-MD5, and online databases — **it did not crack**. The admin account has no stored password (cannot be used to log in normally).

**Evidence:** *(insert UNION dump screenshot)*

---

## 7. SQL Injection — Arbitrary File Read (LOAD_FILE)

The same injection point allows `LOAD_FILE()`, giving **arbitrary file read** on the server (**CWE-89 → CWE-200: Information Exposure**). Paths were hex-encoded to avoid quoting issues.

Important files recovered:

**`/var/www/html/login/index.php`** — hard-coded database credentials and the download path:
```php
$user = "admin";
$pass = "WAhYfKJYe4xHk58MvRBhUGtcL2a5sq";
$dbname = "users";
// password check uses md5($_POST['password'])
// download link: /login/A4YzJuxf6RxxNQF9/SthenoDev.zip
```

**`/var/www/html/flag.php`** — shows the flag is actually served by the **Doomsday server (.107)** and proxied:
```php
$url = 'http://192.168.56.107/flag/flag.html';
echo implode('', file($url));
```

**`/etc/passwd`** — interactive users: `root`, `stheno` (1000), `developer` (1001, "Stheno Software Engineer").

**Evidence:** *(insert LOAD_FILE screenshots)*

> SSH password reuse (the DB password) was tried against `root`, `stheno`, and `developer` — all failed. `OUTFILE` write was not permitted, so no web shell could be written. File **read** is the only DB-based primitive available.

---

## 8. Developer Package — Download, Crack & Extract

Using the recovered download path, the developer package was retrieved:

```bash
wget http://192.168.56.105/login/A4YzJuxf6RxxNQF9/SthenoDev.zip
```

The archive is **AES-encrypted** (7-Zip compression method 99), so standard `unzip` fails. The password was recovered during mailbox enumeration:

```bash
7z x SthenoDev.zip -p'5Ve4QVgqrtmCbBfwWDh6QyTz3baLf6'
```

Contents:
- `SthenoDevTool` — the developer client (ELF 64-bit, PIE, not stripped)
- `Project Atlas.pdf` — system documentation
- `STHENODEV.mp4` — intro video (no useful content)

**Evidence:** *(insert extraction screenshot)*

---

## 9. Package Analysis (Project Atlas + Dev Tool)

`Project Atlas.pdf` documents the **Main Controller** (the "doomsday device"), which is controlled through file-like interfaces:

| Interface | Access | Range |
|---|---|---|
| CLOCK | R | 0–9999 |
| FLIGHTPLAN | R | — |
| RQTHURST | R/W | 0–255 |
| RQX / RQY / RQZ | R/W | -360…360 |
| X / Y / Z | R | -360…360 |
| TEMPRQ | R/W | -1…1 |
| TEMPSENSOR | R | -30…100 |

The documentation states the developer environment is **"a shell"** reached via the **Stheno Dev Tool**, and names the admin as `admin@stheno.org`. Writing to the `RQ*` / `TEMPRQ` interfaces is how a developer controls (and could disable) the device.

**Evidence:** *(insert PDF excerpt screenshot)*

---

## 10. The Custom Service on Port 30109

`nmap` and `strings` on `SthenoDevTool` confirm that port **30109** on the control server runs the **Stheno Dev Tool** server. The client is version **v4.3.01**, but **client mode is disabled** in this build ("W.I.P BUILD"), and the server performs a challenge/response handshake.

Running the tool unmodified simply prints a "disabled" error and exits.

**Evidence:** *(insert strings / port screenshot)*

---

## 11. Binary Reverse Engineering & Patching

The client was analysed and patched with **radare2** (working on a copy, `SthenoPatched`). Three patches were required to make the client usable:

### Patch 1 — Bypass the "disabled" check
At `0x3e82` (`main`), the call that printed the disabled message was redirected to `ClientConnect` (`0x6aa1`):
```bash
r2 -w -q -c 's 0x3e3e; wa call 0x6aa1' SthenoPatched
```

### Patch 2 — Bypass anti-tamper `exit(241)`
Inside `ClientHandshake`, a `rand()%10` value is compared with `-1` and a `jge 0x6708` **always** jumps to an `exit(241)` block (an anti-tamper trap that bails before the real handshake). This jump was NOP-ed so execution falls through to the challenge-read path:
```bash
r2 -w -q -c 's 0x65fd; wao nop' SthenoPatched
```

### Patch 3 — Fix the `close`-before-`read` bug (EBADF)
`ReceiveThread` (`0x3bf1`) calls `close(sockfd)` at `0x3c1f` and then tries to `read(sockfd)` at `0x3c45`, producing `ERROR reading from socket: Bad file descriptor`. The erroneous `close` call was NOP-ed:
```bash
r2 -w -q -c 's 0x3c1f; wao nop' SthenoPatched
```

**Key functions identified:** `main @0x3e82`, `ClientConnect @0x6aa1`, `ClientHandshake @0x650c`, `ReceiveThread @0x3bf1`, `txThread @0x3e64`.

**Evidence:**

Disassembly of the handshake / anti-tamper branch in radare2:

![handshake disassembly](images/11b-disassembly.jpg)

Patch 2 applied (anti-tamper `jge` NOP-ed) and verified — the client now reaches the handshake but still hits the socket bug (`Bad file descriptor`):

![patch 2 and handshake](images/11a-handshake-patches.jpg)

Patch 3 — locating the `ReceiveThread` close-before-read bug (`close` at `0x3c1f`, then `read` at `0x3c45` → "ERROR reading from socket"):

![close bug grep](images/11c-closebug-grep.jpg)

---

## 12. Reaching the Developer Portal

With all three patches applied, the client completes the full handshake:

```
Client Connecting ...
Attempting To Connect To Server ...
Received Challenge from Server ...
Sent Response.

[ Stheno Software Dev Login ]
1. Login
2. Create Account
3. Disconnect
```

A developer account was created and used to log in:

```
Create Account → Username: hayat / Password: hayat123 → "New User Created!"
Login → "Login Successful"
```

**Evidence:**

All three patches applied, port 30109 confirmed open, and the client reaching the developer login portal:

![dev login reached](images/12a-dev-login-reached.jpg)

Creating a developer account:

![create account](images/12b-create-account.jpg)

---

## 13. Final Gate — Server-Side Approval

After a successful login, the server returns the account profile:

```
[ hayat's Profile ]
This account needs to be approved for access by the admin.
You can contact the admin via email: admin@stheno.org
1. Logout
```

Analysis of this gate:
- **SQL injection on the dev login was tested** (`admin'-- -`, `' OR 1=1-- -`) → **Login Failed** (the dev login validates credentials properly and is **not** injectable).
- The approval message is generated **server-side** (the server sends the profile view based on the account's status), so it **cannot** be bypassed by patching the client (unlike the three earlier client-side checks).
- No approved developer credentials are available: the `admin` account has a NULL password, the `SOP` MD5 hash did not crack, and there is no database-write primitive (`OUTFILE` is blocked) to approve our own account.

**Status:** Full compromise was achieved up to **authenticated developer access**. The final step — obtaining an approved developer account to reach the device-control shell and disable the Main Controller (so `.107` serves `flag.html`) — remains as the outstanding task.

**Evidence:**

Successful login, the server-side approval gate, and the failed SQL-injection attempt against the dev login:

![approval gate](images/13-approval-gate.jpg)

---

## 14. Findings Summary (CVE/CWE/CVSS)

| ID | Finding | CWE | CVSS | Severity |
|---|---|---|---|---|
| F-01 | SQL Injection — authentication bypass & data extraction | CWE-89 | 9.8 | Critical |
| F-02 | SQL Injection — arbitrary file read via `LOAD_FILE` | CWE-89 / CWE-200 | 8.6 | High |
| F-03 | Hard-coded database credentials in source | CWE-798 | 7.5 | High |
| F-04 | Weak password storage (unsalted MD5) | CWE-916 | 5.9 | Medium |
| F-05 | Sensitive developer package exposed via predictable path | CWE-200 / CWE-552 | 5.3 | Medium |
| F-06 | Client-side security controls (disabled flag, anti-tamper, broken thread) bypassable by patching | CWE-602 | 6.5 | Medium |

*CVSS values are analyst estimates (CVSS v3.1) for this custom lab application.*

---

## 15. Remediation

- **SQL Injection (F-01, F-02):** use parameterised queries / prepared statements; never concatenate user input into SQL. Disable `LOAD_FILE` by running MySQL with `secure_file_priv` set and least-privilege DB accounts.
- **Hard-coded credentials (F-03):** move secrets to environment variables or a secrets manager; never commit credentials to source.
- **Weak hashing (F-04):** store passwords with a slow, salted algorithm (bcrypt/argon2), not MD5.
- **Exposed package (F-05):** require authentication for downloads; do not rely on secret/predictable URLs.
- **Client-side trust (F-06):** never enforce security decisions in a client the user controls; validate everything server-side (the dev login's server-side approval is the correct pattern — the earlier client-side checks were not).

---

## 16. Conclusion

This assessment demonstrated a complete attack chain against the Doomsday control server: **SQL injection** (authentication bypass, data extraction, and arbitrary file read) was used to recover source code, credentials, and a protected developer package. The package was **decrypted and reverse-engineered**, and the developer client was **patched three times** (disabled-flag bypass, anti-tamper bypass, and a socket-handling bug fix) to reach the **authenticated developer portal**.

The engagement stopped at a correctly-implemented **server-side authorization gate** (admin approval), which — unlike the client-side checks — could not be bypassed with the access obtained. This highlights the core lesson of the machine: **client-side security controls are not security**, while **server-side authorization** is what actually holds.

---
*Prepared for IKB21403 Vulnerability Analysis, Lab 8. Doomsday is a VulnHub training machine used in an isolated lab environment.*
