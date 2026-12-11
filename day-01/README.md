# Day 01 – Lab Setup: AlmaLinux VM and Networking

📅 **Date:** 2026-12-11
📚 **Course section:** Getting started (lab setup)

## 🧠 What I learned
- AlmaLinux is a free Linux distribution built to match Red Hat Enterprise Linux (RHEL), so skills carry over to RHCSA
- VMware NAT networking gives the VM internet through my PC while keeping it isolated from my real network
- On RHEL-based systems, software is installed and updated with `dnf`

## 💻 Commands I practised

| Command | What it does |
|---------|--------------|
| `date` | Shows the current date and time |
| `whoami` | Shows which user I'm logged in as |
| `cat /etc/os-release` | Shows which Linux distribution and version is installed |
| `hostnamectl` | Shows the hostname and system details |
| `ip a` | Shows network interfaces and their IP addresses |
| `ping -c 4 google.com` | Tests internet access by sending 4 packets |
| `sudo dnf update -y` | Updates all installed packages |

## 🧪 Lab: what I did
1. Created a new VM in VMware Workstation Pro with NAT networking
2. Installed AlmaLinux and turned on the network adapter during install
3. Checked the system details and network connection
4. Updated the system with dnf

## 📸 Proof

<details>
<summary>🖥️ System info – whoami, date, os-release</summary>

![System info](system-info.png)
</details>

<details>
<summary>🏷️ Hostname – set and check with hostnamectl</summary>

![Hostname](hostnamectl.png)
</details>

<details>
<summary>🌐 Network check – ip a and ping</summary>

![Network check](network-check.png)
</details>

<details>
<summary>📦 System update – sudo dnf update</summary>

![System update](dnf-update.png)
</details>

## ⚠️ Problems I hit and how I fixed them
- **Problem:** Running `dnf update -y` gave:
  `Error: This command has to be run with superuser privileges`
- **Why:** Installing or updating software changes the whole system, so Linux
  only allows it for the root (admin) user.
- **Fix:** Ran it with `sudo`, which runs a single command with admin rights:
  `sudo dnf update -y`

## ✅ Key takeaway
Before learning anything else, make sure the lab VM has a working network
connection and is fully updated.
