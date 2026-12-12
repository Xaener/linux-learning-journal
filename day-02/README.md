# Day 02 – Root, Passwords and the Linux File System

📅 **Date:** 2026-12-12
📚 **Course section:** Module 3 – System access and file system

## 🧠 What I learned

### 👑 Root
- `root` is the superuser (administrator) account in Linux, with full control of the system
- Root always has user ID **0** (checked with `id`)
- The prompt shows `$` for a normal user and `#` for root
- Best practice is to work as a normal user and use `sudo` only when admin rights are needed

### 🔑 Changing passwords
- `passwd` changes my own password
- `sudo passwd username` lets an admin change another user's password
- Linux shows nothing on screen while typing a password, which is normal

### 📁 The Linux file system
- Everything starts from the root directory `/`, with no C: or D: drives like Windows
- Everything in Linux is treated as a file, including devices and processes

| Directory | What it holds |
|-----------|---------------|
| `/` | The top of the whole file system |
| `/boot` | Files needed to start the system (kernel, bootloader) |
| `/root` | Home directory of the root user |
| `/home` | Home directories of normal users (e.g. `/home/zain`) |
| `/etc` | System configuration files |
| `/bin` and `/sbin` | Essential commands; `/sbin` is for admin commands |
| `/usr` | Installed programs, libraries and documentation |
| `/var` | Data that changes often, like logs (`/var/log`) |
| `/tmp` | Temporary files, cleared regularly |
| `/dev` | Device files (disks, terminals) |
| `/proc` | Live information about running processes and the kernel |
| `/lib` | Shared libraries used by programs |
| `/opt` | Optional third-party software |
| `/mnt` and `/media` | Mount points for extra disks, USBs and CDs |
| `/run` | Runtime data since the last boot |

### 🧭 Absolute vs relative paths
- **Absolute path:** starts from `/` and works from anywhere, e.g. `cd /etc/sysconfig`
- **Relative path:** starts from where I am now, e.g. `cd ../..` or `cd home`
- `.` means the current directory, `..` means one level up, `~` means my home directory

## 💻 Commands I practised

| Command | What it does |
|---------|--------------|
| `whoami` | Shows the current user |
| `id` | Shows user ID, group ID and groups |
| `sudo -i` | Switches to a root shell |
| `exit` | Leaves the root shell |
| `passwd` | Changes my password |
| `pwd` | Shows the directory I'm in |
| `cd /etc` | Moves to a directory using an absolute path |
| `cd ..` | Moves up one level |
| `cd ~` | Goes to my home directory |
| `cd -` | Goes back to the previous directory |
| `ls` | Lists files |
| `ls -l` | Lists files with details (long format) |
| `ls -la` | Same, including hidden files (names starting with `.`) |

## 🔍 Reading file properties with `ls -l`

```
drwxr-xr-x. 2 zain zain 4096 Dec 12 18:30 Documents
```

| Part | Meaning |
|------|---------|
| `d` | File type: `d` = directory, `-` = file, `l` = link |
| `rwxr-xr-x` | Permissions for owner, group and others |
| `.` | SELinux security context is set (common on RHEL systems) |
| `2` | Number of links |
| `zain zain` | Owner and group |
| `4096` | Size in bytes |
| `Dec 12 18:30` | Last modified date and time |
| `Documents` | Name |

## 📸 Proof

<details>
<summary>👑 Root user – whoami, id, sudo -i</summary>

![Root user](root-user.png)
</details>

<details>
<summary>🔑 Changing my password – passwd</summary>

![Change password](change-password.png)
</details>

<details>
<summary>📁 File system structure – ls /</summary>

![File system](filesystem.png)
</details>

<details>
<summary>🧭 Navigation – pwd, cd, ls</summary>

![Navigation](navigation.png)
</details>

<details>
<summary>🔍 File properties – ls -l, ls -la</summary>

![File properties](file-properties.png)
</details>

<details>
<summary>🛣️ Absolute and relative paths</summary>

![Paths](paths.png)
</details>

## ⚠️ Problems I hit and how I fixed them
- None today

## ✅ Key takeaway
In Linux everything starts from `/`. Knowing where things live (config in
`/etc`, logs in `/var/log`, users in `/home`) and moving around with
absolute and relative paths is the base for everything else.
