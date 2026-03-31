# 🔍 The Open-Source Audit — Git (GPL v2)

> **Capstone Project** for CSE0002 - Open-Source Software (Linux Administration)  
> **VIT Bhopal University** | Slot: A13 | Submitted: 31/03/2026

---

## 👤 Author

| Field | Details |
|-------|---------|
| **Name** | Hazijul Haque |
| **Register No.** | 24BAC10026 |
| **Course** | CSE0002 — Open-Source Software (Linux Administration) |
| **Institution** | VIT Bhopal University |

---

## 📖 About This Project

This repository contains a structured audit of **Git**, the world's most widely used distributed version control system, licensed under **GPL v2**.

The audit covers:
- The origin story and philosophy behind Git's creation
- What the GPL v2 license means for users and companies
- Ethical questions raised by open-source software
- Git's Linux footprint — installation, user management, and service handling
- The FOSS ecosystem Git has enabled
- A comparison against Perforce Helix Core (closest proprietary alternative)
- **5 practical shell scripts** demonstrating real Linux administration skills

---

## 📁 Repository Structure

```
📦 open-source-audit-git
 ┣ 📜 README.md
 ┣ 📄 OSS_PROJECT.pdf          # Full project report
 ┣ 📂 scripts/
 ┃ ┣ 📝 script1.sh             # System Identity Report
 ┃ ┣ 📝 script2.sh             # FOSS Package Inspector
 ┃ ┣ 📝 script3.sh             # Disk and Permission Auditor
 ┃ ┣ 📝 script4.sh             # Log File Analyzer
 ┃ ┗ 📝 script5.sh             # Open-Source Manifesto Generator
```

---

## 🐚 Shell Scripts Overview

### Script 1 — System Identity Report
Displays a formatted system information report including kernel version, architecture, hostname, uptime, and OS license details.

**Key concepts:** Variables, command substitution `$(...)`, conditional file check (`if [ -f ]`), formatted output with `echo`.

```bash
bash script1.sh
```

---

### Script 2 — FOSS Package Inspector
Checks if a FOSS package (default: `git`) is installed, displays its version and metadata, and prints a philosophical note about its license.

**Key concepts:** `if-then-else`, `case` statement, `command -v`, `dpkg`/`rpm` detection, `grep -E` with extended regex.

```bash
bash script2.sh
```

---

### Script 3 — Disk and Permission Auditor
Loops through key Linux system directories and reports disk usage, permissions, owner, and group. Also checks Git-specific install paths.

**Key concepts:** Bash arrays, `for` loop, `du -sh`, `ls -ld`, `awk` field extraction, `printf` for aligned columns.

```bash
bash script3.sh
```

---

### Script 4 — Log File Analyzer
Reads a log file line by line, counts keyword occurrences, calculates match percentage, and prints the last 5 matching lines.

**Key concepts:** Command-line arguments (`$1`, `$2`), parameter expansion defaults (`${2:-"error"}`), `while read` loop, arithmetic expansion `$(( ))`, retry logic.

```bash
bash script4.sh /var/log/syslog error
# or create a test file:
echo 'test error line' > /tmp/test.log
bash script4.sh /tmp/test.log error
```

---

### Script 5 — Open-Source Manifesto Generator
Interactively asks the user three questions, then composes a personalised open-source philosophy statement and saves it to a `.txt` file.

**Key concepts:** `read -r -p` for interactive input, input validation with `while [ -z ]`, file redirection (`>` and `>>`), string interpolation, `cat` for display.

```bash
bash script5.sh
```

---

## 🚀 Getting Started

### Prerequisites
- A Linux system (Ubuntu/Debian or Fedora/RHEL)
- Bash shell (`bash --version`)
- Git installed (`sudo apt install git` or `sudo dnf install git`)

### Clone This Repository
```bash
git clone https://github.com/<your-username>/open-source-audit-git.git
cd open-source-audit-git
```

### Make Scripts Executable
```bash
chmod +x scripts/*.sh
```

### Run Any Script
```bash
bash scripts/script1.sh
bash scripts/script2.sh
bash scripts/script3.sh
bash scripts/script4.sh /var/log/syslog error
bash scripts/script5.sh
```

---

## 📚 Key Topics Covered in the Report

### 🏛️ Origin & Philosophy
Git was created by **Linus Torvalds in 2005** after BitKeeper — the version control tool used by the Linux kernel team — revoked free access. In roughly 10 days, Torvalds built a working distributed VCS designed to be fast, fully distributed, and cryptographically secure.

### ⚖️ GPL v2 License
Git is licensed under the **GNU General Public License v2**, which guarantees four essential freedoms:
- **Freedom 0** — Run for any purpose
- **Freedom 1** — Study and modify the source
- **Freedom 2** — Redistribute copies freely
- **Freedom 3** — Distribute modified versions (under GPL v2)

The key copyleft clause ensures Git can never be taken proprietary — the lesson learned from BitKeeper.

### 🐧 Linux Footprint
- **Install:** `sudo apt install git` (Debian/Ubuntu) or `sudo dnf install git` (Fedora/RHEL)
- Runs as the invoking user; dedicated `git` user for shared servers (principle of least privilege)
- Not a persistent daemon — integrates with existing OpenSSH infrastructure
- Security patches coordinated publicly via CVE identifiers

### 🌐 FOSS Ecosystem
Git has enabled: **GitHub**, **GitLab**, **Gitea**, **Forgejo**, **libgit2**, **GitHub Actions**, **GitLab CI**, and the entire modern CI/CD paradigm. None of this required anyone to ask permission.

---

## 🔗 References

| # | Resource |
|---|----------|
| 1 | [GNU Free Software Definition](https://www.gnu.org/philosophy/free-sw.html) |
| 2 | [Open Source Initiative — OSD](https://opensource.org/osd) |
| 3 | [The Cathedral and the Bazaar — E.S. Raymond](http://catb.org/~esr/writings/cathedral-bazaar/) |
| 4 | [Git Source Repository](https://github.com/git/git) |
| 5 | [Software Freedom Conservancy](https://sfconservancy.org/) |
| 6 | [Git Reference Manual](https://git-scm.com/docs) |
| 7 | [SPDX Licence List](https://spdx.org/licenses/) |
| 8 | [The Linux Command Line — W. Shotts](https://linuxcommand.org) |
| 9 | [GNU Bash Manual](https://www.gnu.org/software/bash/manual/) |
| 10 | [Stack Overflow Developer Survey 2023](https://survey.stackoverflow.co/2023) |

---

## 📝 License

This project report and scripts are submitted as academic coursework for VIT Bhopal University.  
The audited software — **Git** — is licensed under [GPL v2](https://github.com/git/git/blob/master/COPYING).

---

<p align="center">Made with 🐧 on Linux | VIT Bhopal — 2026</p>
