# Linux Fundamentals, Architecture and Administration — A Complete Guide for DevOps and SRE

Linux is the foundation of most modern cloud infrastructure, container platforms, web servers, database servers and DevOps automation systems.

Learning Linux for DevOps is not just about memorizing commands. You need to understand how the operating system manages hardware, processes, users, permissions, networking, storage and applications.

We will use **Ubuntu 24.04 LTS running on an AWS EC2 instance** for the practical examples, with particular emphasis on permissions, networking and storage.

---

# Part 1 — Linux Fundamentals and Architecture

## 1. What is Linux?

Linux is technically an operating system kernel. The kernel is responsible for managing hardware resources and providing services to applications.

When we combine the Linux kernel with system utilities, package managers, shells, libraries and other software, we get a **Linux distribution**.

| Distribution | Common use |
|---|---|
| Ubuntu | Cloud computing, development, servers |
| Debian | Stable servers and general-purpose systems |
| Red Hat Enterprise Linux | Enterprise infrastructure |
| Rocky Linux | Enterprise Linux environments |
| AlmaLinux | Enterprise Linux environments |
| Amazon Linux | AWS infrastructure |
| Fedora | Development and newer Linux technologies |
| Alpine Linux | Lightweight container environments |
| Kali Linux | Security testing |

Although these distributions use the Linux kernel, they can have different package managers, configuration files, security mechanisms and software versions.

For example:

```bash
# Ubuntu and Debian
sudo apt install nginx

# RHEL, Rocky Linux and Amazon Linux 2023
sudo dnf install nginx

# Alpine Linux
sudo apk add nginx
```

All three commands install Nginx, but they use different package managers.

---

## 2. Linux architecture

```text
┌─────────────────────────────────────────────┐
│                  USERS                      │
├─────────────────────────────────────────────┤
│               APPLICATIONS                  │
│     Nginx, Oracle, Python, Docker, Java      │
├─────────────────────────────────────────────┤
│           SHELL AND SYSTEM UTILITIES        │
│       Bash, ls, grep, systemctl, apt        │
├─────────────────────────────────────────────┤
│              SYSTEM LIBRARIES               │
│              glibc, OpenSSL                 │
├─────────────────────────────────────────────┤
│                 LINUX KERNEL                │
│                                             │
│   Process Management    Memory Management   │
│   Network Stack         Filesystems         │
│   Device Drivers        Security            │
├─────────────────────────────────────────────┤
│                  HARDWARE                   │
│          CPU, RAM, Disk, Network            │
└─────────────────────────────────────────────┘
```

### Responsibilities of the kernel

| Kernel subsystem | Responsibility |
|---|---|
| Process scheduler | Decides which processes receive CPU time |
| Memory manager | Allocates and manages RAM and virtual memory |
| Filesystem subsystem | Manages files, directories and storage access |
| Network stack | Processes network packets and connections |
| Device drivers | Communicate with hardware devices |
| Security subsystem | Enforces permissions and security policies |
| Namespaces | Isolates system resources |
| Control groups | Controls and accounts for resource usage |

Docker and Kubernetes rely heavily on capabilities provided by the Linux kernel, especially namespaces, cgroups, networking and filesystems.

---

## 3. User space vs kernel space

Linux separates execution into two major areas.

```text
USER SPACE
──────────────────────────────────
Nginx
Python
Oracle Database
Bash
Docker daemon
Linux commands

          System Calls
               │
               ▼

KERNEL SPACE
──────────────────────────────────
CPU Scheduler
Memory Management
Filesystem Management
Network Stack
Device Drivers

               │
               ▼

HARDWARE
```

Applications normally cannot directly access physical memory, network hardware or storage devices. They request services from the kernel using **system calls**.

For example:

```bash
cat application.log
```

Conceptually:

```text
cat command
     │
     ▼
open() system call
     │
     ▼
Kernel checks file permissions
     │
     ▼
read() system call
     │
     ▼
Kernel retrieves file contents
     │
     ▼
write() system call
     │
     ▼
Output displayed in terminal
```

### Observe system calls

Install `strace`:

```bash
sudo apt update
sudo apt install -y strace
```

Execute:

```bash
strace ls
```

Or:

```bash
strace -e trace=openat,read,write cat /etc/hostname
```

| Component | Meaning |
|---|---|
| `strace` | Traces system calls and signals |
| `-e trace=` | Selects specific system calls |
| `openat` | Opens a file relative to a directory or path |
| `read` | Reads data |
| `write` | Writes data |

**Real-world use:** When an application cannot open a configuration file and its logs do not explain why, `strace` can help identify missing files, permission errors and failed system calls.

Tracing production applications requires authorization because the output may expose sensitive information and introduce overhead.

---

## 4. How Linux boots

```text
Power On
    │
    ▼
BIOS / UEFI
    │
    ▼
Bootloader (GRUB)
    │
    ▼
Linux Kernel
    │
    ▼
Initial RAM Filesystem (initramfs)
    │
    ▼
Root Filesystem
    │
    ▼
systemd (PID 1)
    │
    ├── Networking
    ├── SSH
    ├── Logging
    ├── Docker
    ├── containerd
    └── Other Services
    │
    ▼
System Ready
```

On modern Ubuntu servers, `systemd` is normally the first userspace process.

Check:

```bash
ps -p 1 -o pid,comm,args
```

Check boot performance:

```bash
systemd-analyze
```

```bash
systemd-analyze blame
```

Check boot logs:

```bash
sudo journalctl -b
```

| Flag or command | Purpose |
|---|---|
| `ps -p 1` | Selects process ID 1 |
| `-o` | Specifies output columns |
| `systemd-analyze` | Displays boot timing |
| `blame` | Shows service initialization times |
| `journalctl -b` | Displays logs from the current boot |

This is useful when troubleshooting EC2 instances that take unusually long to become available.

---

## 5. Check Linux system information

| Command | Information provided |
|---|---|
| `uname -a` | Kernel and architecture information |
| `uname -r` | Running kernel version |
| `uname -m` | Hardware architecture |
| `cat /etc/os-release` | Linux distribution and version |
| `hostname` | Server hostname |
| `hostnamectl` | Hostname, OS and kernel information |
| `uptime` | System uptime and load averages |
| `lscpu` | CPU architecture and configuration |
| `nproc` | Number of processing units available |
| `free -h` | Memory and swap information |
| `lsblk` | Block storage devices |
| `date` | Current system date and time |
| `timedatectl` | Timezone and synchronization information |

For an EC2 instance:

```bash
hostnamectl
lscpu
free -h
lsblk
```

A t3.medium instance provides 2 vCPUs and 4 GiB of RAM, although the memory available to Linux will be slightly lower.

---

# Part 2 — Linux Filesystem and Basic Commands

## 6. Linux directory structure

Unlike Windows, Linux does not normally organize files around drive letters such as `C:\` and `D:\`.

Everything exists within a single directory hierarchy beginning at `/`, called the root directory.

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
│   └── ubuntu
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

| Directory | Purpose | DevOps example |
|---|---|---|
| `/` | Root of the filesystem hierarchy | Starting point of all paths |
| `/etc` | System configuration | SSH, Docker, Kubernetes configuration |
| `/home` | Regular users' home directories | `/home/ubuntu` |
| `/root` | Root user's home directory | Administrative files |
| `/var` | Variable application and system data | Logs, databases, container data |
| `/var/log` | System and application logs | Nginx and authentication logs |
| `/var/lib` | Persistent application state | Docker, containerd, etcd |
| `/opt` | Optional application software | Third-party enterprise applications |
| `/tmp` | Temporary files | Temporary installation files |
| `/run` | Runtime state, usually temporary | PID files and Unix sockets |
| `/dev` | Device files | Disks, terminals, `/dev/null` |
| `/proc` | Virtual process and kernel information | `/proc/meminfo` |
| `/sys` | Kernel and device information | Hardware and cgroups |
| `/boot` | Kernel and bootloader-related files | Kernel images |
| `/usr` | Programs, libraries and shared resources | Executable commands |
| `/mnt` | Conventional temporary mount location | Additional EBS storage |
| `/srv` | Data served by system services | Web or application content |

On modern Ubuntu installations, directories such as `/bin` and `/sbin` may be symbolic links to directories under `/usr`.

### Important directories for your DevOps training

| Technology | Common location |
|---|---|
| Docker | `/var/lib/docker/` |
| containerd | `/var/lib/containerd/` |
| Kubernetes manifests | `/etc/kubernetes/manifests/` |
| Kubernetes certificates | `/etc/kubernetes/pki/` |
| kubelet | `/var/lib/kubelet/` |
| etcd | `/var/lib/etcd/` |
| Nginx configuration | `/etc/nginx/` |
| Nginx logs | `/var/log/nginx/` |
| SSH configuration | `/etc/ssh/` |
| User SSH keys | `~/.ssh/` |
| Filesystem mounts | `/etc/fstab` |

Actual locations can be changed through application configuration.

---

## 7. Absolute and relative paths

An absolute path begins at `/`.

```bash
cd /var/log
```

A relative path begins from the current working directory.

```bash
cd nginx
```

If you are currently in `/var/log`, this takes you to `/var/log/nginx`.

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |
| `-` with `cd` | Previous working directory |

Examples:

```bash
pwd
cd /etc
cd ..
cd ~
cd -
```

---

## 8. Understanding the `ls` command

```bash
ls -lah
```

Example output:

```text
drwxr-xr-x  3 ubuntu ubuntu 4.0K Dec 15 08:00 scripts
-rw-r--r--  1 ubuntu ubuntu 2.5K Dec 15 08:01 app.log
-rwxr-xr-x  1 ubuntu ubuntu  500 Dec 15 08:02 backup.sh
```

| Flag | Purpose |
|---|---|
| `-l` | Long listing format |
| `-a` | Includes hidden files |
| `-h` | Human-readable sizes |
| `-t` | Sorts by modification time |
| `-r` | Reverses sorting |
| `-S` | Sorts by file size |
| `-R` | Recursively lists directories |
| `-d` | Lists the directory itself |
| `-i` | Displays inode numbers |

### Understanding the output

```text
-rw-r--r-- 1 ubuntu ubuntu 2.5K Dec 15 08:01 app.log
│          │ │      │      │    │           │
│          │ │      │      │    │           └─ Filename
│          │ │      │      │    └─ Modification time
│          │ │      │      └─ Size
│          │ │      └─ Group
│          │ └─ Owner
│          └─ Hard link count
└─ File type and permissions
```

---

## 9. Basic file and directory management

| Command | Purpose |
|---|---|
| `touch app.log` | Creates an empty file if missing or updates timestamps |
| `mkdir application` | Creates a directory |
| `mkdir -p app/logs` | Creates nested directories |
| `cp file1 file2` | Copies a file |
| `cp -r dir1 dir2` | Recursively copies a directory |
| `cp -a dir1 dir2` | Copies while preserving supported attributes |
| `mv old new` | Moves or renames |
| `rm file` | Removes a file |
| `rm -r directory` | Recursively removes a directory |
| `rmdir directory` | Removes an empty directory |
| `stat file` | Displays detailed file metadata |
| `file filename` | Identifies file content type |
| `find` | Searches filesystem objects |

### Practical exercise

```bash
mkdir -p ~/linux-lab/{app,logs,backup}

touch ~/linux-lab/app/config.txt

echo "environment=development" > ~/linux-lab/app/config.txt

cp ~/linux-lab/app/config.txt ~/linux-lab/backup/

ls -l ~/linux-lab/backup/
```

### Be careful with `rm`

```bash
rm -rf directory
```

| Flag | Meaning |
|---|---|
| `-r` | Recursively removes contents |
| `-f` | Suppresses prompts and ignores nonexistent operands |

Linux does not normally move files deleted by `rm` into a recycle bin.

Before recursive deletion, verify the exact path:

```bash
pwd
ls -ld -- "$DIRECTORY"
```

Avoid using recursive deletion with unvalidated variables or broad wildcards.

---

# Part 3 — Linux Users, Groups and Permissions

This is one of the most important sections for system administration, application security and troubleshooting.

---

## 10. How Linux identifies users

Linux internally identifies users using a **UID (User ID)** and groups using a **GID (Group ID)**.

The username is a human-readable representation of the numeric identity.

```text
Username: ubuntu
UID:      1000
GID:      1000
```

Check:

```bash
id
```

Example:

```text
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)
```

| Component | Meaning |
|---|---|
| `uid` | User identity |
| `gid` | Primary group identity |
| `groups` | Primary and supplementary group memberships |

### Types of users

| User type | Typical UID | Purpose |
|---|---:|---|
| Root | 0 | System administration |
| System users | Often below 1000 | Running system services |
| Regular users | Often 1000 and above | Human or application accounts |

UID ranges depend on distribution configuration.

Examples of system users include `www-data`, `daemon` and `nobody`.

---

## 11. Where Linux stores user information

### `/etc/passwd`

```bash
cat /etc/passwd
```

Example entry:

```text
ubuntu:x:1000:1000:Ubuntu:/home/ubuntu:/bin/bash
```

| Field | Value | Meaning |
|---|---|---|
| 1 | ubuntu | Username |
| 2 | x | Password information stored separately |
| 3 | 1000 | UID |
| 4 | 1000 | Primary GID |
| 5 | Ubuntu | User description |
| 6 | /home/ubuntu | Home directory |
| 7 | /bin/bash | Login shell |

### `/etc/shadow`

Contains password hashes and password aging information.

```bash
sudo ls -l /etc/shadow
```

Access is restricted because password hashes are sensitive.

### `/etc/group`

```bash
cat /etc/group
```

Example:

```text
developers:x:2000:alice,bob
```

| Field | Meaning |
|---|---|
| developers | Group name |
| x | Group password placeholder |
| 2000 | GID |
| alice,bob | Listed group members |

### `/etc/gshadow`

Stores protected group-related authentication and administration information.

### Better way to retrieve user information

```bash
getent passwd ubuntu
getent group sudo
```

`getent` can retrieve identity information through configured name-service sources, not just local files. This matters in enterprises using LDAP or Active Directory integration.

---

## 12. Creating and managing Linux users

### Create a user

```bash
sudo useradd -m -s /bin/bash alice
```

| Flag | Purpose |
|---|---|
| `-m` | Creates the user's home directory |
| `-s` | Specifies the login shell |

Set a password:

```bash
sudo passwd alice
```

Verify:

```bash
id alice
getent passwd alice
ls -ld /home/alice
```

### Ubuntu-friendly alternative

```bash
sudo adduser bob
```

`adduser` provides a higher-level interactive user creation process on Ubuntu.

### Other user management commands

| Command | Purpose |
|---|---|
| `sudo usermod -s /bin/bash alice` | Changes login shell |
| `sudo usermod -c "Developer" alice` | Changes user description |
| `sudo passwd -l alice` | Locks password authentication |
| `sudo passwd -u alice` | Unlocks password authentication |
| `sudo chage -l alice` | Displays password aging information |
| `sudo userdel alice` | Removes the user account |
| `sudo userdel -r alice` | Removes account and associated home/mail data |

Locking a password does not necessarily block SSH key authentication or terminate existing sessions.

---

## 13. Creating and managing groups

Create a group:

```bash
sudo groupadd developers
```

Add users:

```bash
sudo usermod -aG developers alice
sudo usermod -aG developers bob
```

### Understanding `-aG`

| Flag | Purpose |
|---|---|
| `-a` | Appends supplementary group membership |
| `-G` | Specifies supplementary groups |

Be careful with:

```bash
sudo usermod -G developers alice
```

Without `-a`, this can replace the user's existing supplementary group memberships.

Verify:

```bash
id alice
groups alice
getent group developers
```

Remove a user from a supplementary group:

```bash
sudo gpasswd -d alice developers
```

Group membership changes normally require a new login session to become effective in existing processes.

### Primary vs supplementary groups

```text
alice
│
├── Primary group: alice
│
└── Supplementary groups
    ├── developers
    ├── monitoring
    └── support
```

The primary group is normally used as the default group for newly created files, unless directory inheritance rules or other settings change that behaviour.

---

## 14. Understanding Linux file permissions

Every ordinary Linux file or directory has an owner, an owning group and permission bits.

```text
-rwxr-xr--
 │││││││││
 └┬┘└┬┘└┬┘
Owner Group Others

r = Read
w = Write
x = Execute
```

A clearer representation:

```text
File type | Owner | Group | Others
    -     |  rwx  |  r-x  |  r--
```

### File types

| Symbol | Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `b` | Block device |
| `c` | Character device |
| `s` | Unix socket |
| `p` | Named pipe |

### File permissions

| Permission | Meaning for a regular file |
|---|---|
| `r` | Read file contents |
| `w` | Modify file contents |
| `x` | Execute the file, subject to other requirements |

### Directory permissions

Directory permissions have different meanings.

| Permission | Meaning for a directory |
|---|---|
| `r` | List directory entry names |
| `w` | Modify directory entries, subject to traversal and other restrictions |
| `x` | Traverse the directory and access known entries |

This distinction is extremely important.

A user may have permission to read a file but still be unable to access it because they lack execute permission on a parent directory.

---

## 15. How Linux decides whether access is allowed

Suppose a file has the following ownership and permissions:

```text
-rw-r----- 1 alice developers application.log
```

```text
Owner:  alice
Group:  developers

Owner permissions: rw-
Group permissions: r--
Others permissions: ---
```

Assume:

| User | Group membership |
|---|---|
| alice | developers |
| bob | developers |
| charlie | support |

The access result is:

| User | Read | Write | Execute |
|---|---|---|---|
| alice | Yes | Yes | No |
| bob | Yes | No | No |
| charlie | No | No | No |

### Permission evaluation order

```text
Does the process UID match the file owner?
       │
       ├── Yes → Evaluate owner permissions
       │
       └── No
            │
            ▼
Does the process belong to the file's group?
       │
       ├── Yes → Evaluate group permissions
       │
       └── No → Evaluate others permissions
```

For traditional permission bits, Linux does not simply combine owner, group and others permissions to provide the maximum possible access.

ACLs, capabilities, privileged processes and mandatory access controls introduce additional rules.

---

## 16. Numeric or octal permissions

Each permission has a numeric value.

| Permission | Value |
|---|---:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |
| No permission | 0 |

Add the values to determine the permission for each category.

| Number | Calculation | Permission |
|---:|---|---|
| 0 | 0 | `---` |
| 1 | 1 | `--x` |
| 2 | 2 | `-w-` |
| 3 | 2+1 | `-wx` |
| 4 | 4 | `r--` |
| 5 | 4+1 | `r-x` |
| 6 | 4+2 | `rw-` |
| 7 | 4+2+1 | `rwx` |

### Example: `chmod 754`

```text
7             5             4
Owner         Group         Others

4+2+1         4+1           4
rwx           r-x           r--
```

```bash
chmod 754 script.sh
```

### Common permission combinations

| Permission | Owner | Group | Others | Typical use |
|---|---|---|---|---|
| `600` | rw- | --- | --- | Private configuration and SSH keys |
| `640` | rw- | r-- | --- | Restricted application logs |
| `644` | rw- | r-- | r-- | Publicly readable configuration |
| `700` | rwx | --- | --- | Private directories and scripts |
| `750` | rwx | r-x | --- | Restricted application directories |
| `755` | rwx | r-x | r-x | Executable programs and public directories |
| `660` | rw- | rw- | --- | Shared group files |
| `770` | rwx | rwx | --- | Shared group directories |
| `777` | rwx | rwx | rwx | Usually inappropriate for sensitive resources |

### Permission calculation exercise

For a file that should allow the owner to read and write, the group to read, and everyone else no access:

```text
Owner  = 4 + 2 = 6
Group  = 4     = 4
Others = 0     = 0

Permission = 640
```

---

## 17. Symbolic permissions using chmod

Instead of numeric permissions, we can modify specific permissions.

| Symbol | Meaning |
|---|---|
| `u` | Owner |
| `g` | Group |
| `o` | Others |
| `a` | All categories |
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permissions |

Examples:

```bash
chmod u+x backup.sh
```

Adds execute permission for the owner.

```bash
chmod g+w application.log
```

Adds write permission for the group.

```bash
chmod o-rwx private.txt
```

Removes all permissions for others.

```bash
chmod u=rw,g=r,o= application.log
```

Sets permissions to `640`.

### Numeric vs symbolic

```bash
chmod 755 script.sh
```

Sets all three permission categories.

```bash
chmod u+x script.sh
```

Changes only the specified permission, preserving the other existing bits.

Symbolic permissions are useful when you want to modify permissions without accidentally replacing unrelated settings.

---

## 18. Understanding chown and chgrp

`chmod` changes permissions, but it does not change ownership.

### Change file owner

```bash
sudo chown alice application.log
```

### Change owner and group

```bash
sudo chown alice:developers application.log
```

### Change only the group

```bash
sudo chgrp developers application.log
```

Or:

```bash
sudo chown :developers application.log
```

### Recursive ownership change

```bash
sudo chown -R alice:developers /opt/demo-app
```

The `-R` flag applies changes recursively.

### Dynamic ownership

```bash
sudo chown "$(id -un):$(id -gn)" application.log
```

| Expression | Meaning |
|---|---|
| `id -un` | Displays current effective username |
| `id -gn` | Displays current effective primary group name |
| `$(...)` | Executes a command and substitutes its output |
| `:` | Separates owner and group |

For an Ubuntu EC2 user, the resulting command might effectively become:

```bash
sudo chown ubuntu:ubuntu application.log
```

Recursive ownership changes should be restricted to the intended application directory. Changing ownership of system directories can break Linux services.

---

## 19. Practical Lab — Understanding permission enforcement

Create a shared directory:

```bash
sudo mkdir -p /opt/permission-lab
```

Set ownership:

```bash
sudo chown alice:developers /opt/permission-lab
```

Set directory permissions:

```bash
sudo chmod 750 /opt/permission-lab
```

Create a file as Alice:

```bash
sudo -u alice bash -c \
'echo "Confidential application log" > /opt/permission-lab/application.log'
```

Configure file permissions:

```bash
sudo chmod 640 /opt/permission-lab/application.log
```

Verify:

```bash
ls -ld /opt/permission-lab
ls -l /opt/permission-lab/application.log
```

Test as Alice:

```bash
sudo -u alice cat /opt/permission-lab/application.log
```

Test as Bob:

```bash
sudo -u bob cat /opt/permission-lab/application.log
```

Both should be able to read the file.

Test writing as Bob:

```bash
sudo -u bob bash -c \
'echo "New entry" >> /opt/permission-lab/application.log'
```

Expected:

```text
Permission denied
```

Bob belongs to the correct group but the group has read-only access to the file.

---

## 20. Directory permissions and file deletion

Consider:

```text
/opt/shared/
└── report.txt
```

Suppose Bob has write and execute permission on `/opt/shared`, but only read permission on `report.txt`.

Bob may still be able to delete `report.txt`.

Why?

Deleting a file modifies the directory entry that references the file. It does not require modifying the file's contents.

| Operation | Important permission |
|---|---|
| Read file contents | File read permission and parent traversal |
| Modify file contents | File write permission and parent traversal |
| List filenames | Directory read permission |
| Access a known filename | Directory execute permission |
| Create a file | Directory write and execute permissions |
| Delete a file | Parent directory write and execute permissions, subject to restrictions |

The sticky bit, ACLs, filesystem attributes and other security controls can further restrict these operations.

---

## 21. Troubleshooting permissions using namei

Suppose an application cannot access:

```text
/opt/banking/config/database.conf
```

Even though the file has permission `644`, a parent directory may be inaccessible.

Execute:

```bash
namei -l /opt/banking/config/database.conf
```

Illustrative output:

```text
drwxr-xr-x root root       /
drwxr-xr-x root root       opt
drwx------ root root       banking
drwxr-xr-x root developers config
-rw-r--r-- root developers database.conf
```

The problem is:

```text
drwx------ root root banking
```

Only root can traverse this directory under the traditional permission rules.

`namei -l` displays permissions and ownership for every component of a path.

**Real-world use:** This is particularly useful when troubleshooting Nginx document roots, SSH keys, mounted volumes, application configuration files and Kubernetes hostPath volumes.

---

## 22. Understanding umask

`umask` controls which permission bits are removed from the permissions requested when a new file or directory is created.

Check:

```bash
umask
```

Example:

```text
0022
```

Applications commonly request these initial permissions:

```text
Regular file: 666
Directory:    777
```

With a umask of `022`:

```text
File:      666 → 644
Directory: 777 → 755
```

Technically, umask masks permission bits; it is not ordinary arithmetic subtraction.

### Common umask values

| Umask | Typical new file | Typical new directory |
|---|---|---|
| `000` | 666 | 777 |
| `002` | 664 | 775 |
| `022` | 644 | 755 |
| `027` | 640 | 750 |
| `077` | 600 | 700 |

### Practical example

Use a subshell so the changed umask does not affect your main terminal:

```bash
(
    umask 077

    touch ~/private-report.txt
    mkdir ~/private-directory

    ls -l ~/private-report.txt
    ls -ld ~/private-directory
)
```

Expected permissions for newly created objects:

```text
-rw------- private-report.txt
drwx------ private-directory
```

For banking applications, restrictive umask values can help prevent newly created log files and configuration files from becoming unnecessarily accessible.

Applications can also explicitly request more restrictive permissions.

---

## 23. Special permissions — SUID, SGID and sticky bit

Linux supports three special permission bits.

| Permission | Numeric value | Purpose |
|---|---:|---|
| SUID | 4000 | Executes eligible programs with the file owner's effective UID |
| SGID | 2000 | Group inheritance on directories or effective group on eligible executables |
| Sticky bit | 1000 | Restricts deletion and renaming in shared directories |

### 23.1 SUID

Check the password management executable:

```bash
ls -l /usr/bin/passwd
```

Typical output:

```text
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```

The `s` in the owner execute position indicates SUID.

A regular user needs to change their password, but password information is protected in `/etc/shadow`.

The `passwd` program can perform its authorized privileged operations because of its security design and elevated execution identity.

Find SUID files on the root filesystem:

```bash
sudo find / -xdev -type f -perm -4000 -print 2>/dev/null
```

| Flag | Purpose |
|---|---|
| `-xdev` | Does not descend into other filesystems |
| `-type f` | Selects regular files |
| `-perm -4000` | Selects files with the SUID bit set |
| `2>/dev/null` | Discards error output |

Unexpected SUID executables can represent a security risk. Do not add SUID permissions to arbitrary applications.

### 23.2 SGID on directories

Create a team directory:

```bash
sudo mkdir -p /opt/team-project
sudo chown root:developers /opt/team-project
sudo chmod 2770 /opt/team-project
```

Verify:

```bash
ls -ld /opt/team-project
```

Expected:

```text
drwxrws--- root developers /opt/team-project
```

Create a file:

```bash
sudo -u alice touch /opt/team-project/alice.txt
```

Verify:

```bash
ls -l /opt/team-project/
```

The new file should inherit the `developers` group.

```text
Without SGID:

alice creates file → group alice
bob creates file   → group bob

With SGID:

alice creates file → group developers
bob creates file   → group developers
```

SGID is useful for shared development and application directories. It controls group inheritance but does not automatically grant group write permission; umask or default ACLs also matter.

### 23.3 Sticky bit

Check:

```bash
ls -ld /tmp
```

Typical output:

```text
drwxrwxrwt root root /tmp
```

The sticky bit allows multiple users to create files in a shared directory while restricting who can delete or rename other users' entries.

The file owner, directory owner and appropriately privileged processes can still perform permitted deletion operations.

Create a demonstration directory:

```bash
sudo mkdir -p /opt/sticky-lab
sudo chmod 1777 /opt/sticky-lab
```

Create files as different users:

```bash
sudo -u alice touch /opt/sticky-lab/alice.txt
sudo -u bob touch /opt/sticky-lab/bob.txt
```

Attempt deletion:

```bash
sudo -u bob rm /opt/sticky-lab/alice.txt
```

Expected:

```text
Operation not permitted
```

---

## 24. Access Control Lists (ACLs)

Traditional Linux permissions provide three categories: owner, group and others.

What if you want:

- Alice to have read and write access.
- Bob to have read access.
- A separate auditor to have read access.
- Everyone else to have no access.

ACLs allow additional named user and group permissions.

Install ACL utilities:

```bash
sudo apt install -y acl
```

Create an auditor:

```bash
sudo useradd -m -s /bin/bash auditor
```

Grant directory traversal and file read access:

```bash
sudo setfacl -m u:auditor:--x /opt/permission-lab
```

```bash
sudo setfacl -m u:auditor:r-- \
/opt/permission-lab/application.log
```

Inspect:

```bash
getfacl /opt/permission-lab/application.log
```

Illustrative output:

```text
# owner: alice
# group: developers

user::rw-
user:auditor:r--
group::r--
mask::r--
other::---
```

Test:

```bash
sudo -u auditor cat /opt/permission-lab/application.log
```

### ACL commands

| Command | Purpose |
|---|---|
| `getfacl file` | Displays ACL entries |
| `setfacl -m u:alice:rw file` | Adds or modifies a named user ACL |
| `setfacl -m g:developers:r file` | Adds a named group ACL |
| `setfacl -x u:alice file` | Removes a named user ACL |
| `setfacl -b file` | Removes extended ACL entries |
| `setfacl -R` | Applies changes recursively |
| `setfacl -d -m ... directory` | Configures default ACL inheritance |

### ACL mask

The ACL mask limits effective permissions for named users, named groups and the owning group.

For example:

```text
user:auditor:rw-
mask::r--
```

The auditor's effective permission is read-only.

`getfacl` can display the effective permissions when the mask restricts an entry.

### Default ACLs

```bash
sudo setfacl -d -m g:developers:rwx /opt/team-project
```

Default ACLs provide inheritance rules for newly created objects, subject to the permissions requested during creation.

ACLs are useful when multiple teams need different levels of access without unnecessarily exposing files to all users.

---

## 25. Root, sudo and privilege escalation

The root user has UID 0 and extensive administrative privileges.

Check current identity:

```bash
whoami
id
```

Execute a privileged command:

```bash
sudo systemctl restart nginx
```

Execute a command as another user:

```bash
sudo -u alice whoami
```

Start a root login shell:

```bash
sudo -i
```

Switch to another user:

```bash
sudo -iu alice
```

| Command | Purpose |
|---|---|
| `sudo command` | Runs an authorized privileged command |
| `sudo -u user command` | Executes as a specified user |
| `sudo -i` | Starts a root login shell |
| `sudo -l` | Lists allowed sudo commands |
| `sudo -k` | Invalidates cached sudo authentication |
| `su - alice` | Switches to Alice's login environment |

### Sudo configuration

```text
/etc/sudoers
/etc/sudoers.d/
```

Always use `visudo` when editing sudo policy.

```bash
sudo visudo
```

### Provide limited administrative access

Suppose the developers group should be allowed to restart Nginx, but should not have unrestricted root access.

```bash
sudo visudo -f /etc/sudoers.d/developers-nginx
```

Add:

```sudoers
%developers ALL=(root) /usr/bin/systemctl restart nginx
```

Verify syntax:

```bash
sudo visudo -c
```

This demonstrates limited privilege delegation.

However, the security of such a rule also depends on whether developers can modify the service definition, executable, configuration or other resources used by the privileged service.

---

## 26. Linux security beyond chmod

Traditional permissions are only one layer of Linux security.

```text
Application requests access
          │
          ▼
Process identity and groups
          │
          ▼
Traditional permissions / ACLs
          │
          ▼
Capabilities and security policies
          │
          ▼
Filesystem and mount restrictions
          │
          ▼
Access allowed or denied
```

| Mechanism | Responsibility |
|---|---|
| DAC | Traditional owner, group and ACL permissions |
| AppArmor | Profile-based mandatory access controls |
| SELinux | Label-based mandatory access controls |
| Linux capabilities | Divides traditional root privileges into smaller privileges |
| Seccomp | Restricts available system calls |
| Namespaces | Isolates resources |
| Cgroups | Controls and accounts for resource usage |
| Filesystem attributes | Additional filesystem restrictions |

Ubuntu commonly uses AppArmor.

Check:

```bash
sudo aa-status
```

Check file capabilities:

```bash
getcap /usr/bin/ping
```

Check filesystem attributes:

```bash
lsattr application.log
```

Some filesystems support the immutable attribute, which can prevent modification or deletion even when ordinary write permissions allow them.

These mechanisms are especially relevant to Docker and Kubernetes security.

---

# Part 4 — Linux Processes, CPU and Memory

## 27. What is a process?

A program is executable code stored on disk. A process is a running instance of a program.

For example, Nginx may have:

```text
Nginx executable
/usr/sbin/nginx

Running processes
├── Master process
├── Worker process 1
└── Worker process 2
```

Every process has attributes such as:

| Attribute | Meaning |
|---|---|
| PID | Process ID |
| PPID | Parent process ID |
| UID | User identity |
| GID | Group identity |
| CPU usage | Processor utilization |
| Memory usage | Memory consumption |
| State | Current execution state |
| Priority | Scheduling-related priority |

---

## 28. Process management commands

```bash
ps -ef
```

| Flag | Purpose |
|---|---|
| `-e` | Selects all processes |
| `-f` | Full-format listing |

```bash
ps aux
```

| Flag | Purpose |
|---|---|
| `a` | Includes processes associated with other users' terminals |
| `u` | User-oriented output |
| `x` | Includes processes without controlling terminals |

Find a process:

```bash
pgrep -a nginx
```

Display process hierarchy:

```bash
pstree -p
```

Monitor processes:

```bash
top
```

Alternative:

```bash
sudo apt install -y htop
htop
```

### Process states

| State | Meaning |
|---|---|
| R | Running or runnable |
| S | Interruptible sleep |
| D | Uninterruptible sleep, often waiting for I/O |
| T | Stopped or traced |
| Z | Zombie process |

A large number of processes in `D` state can indicate storage or network filesystem problems.

A zombie process has already terminated but its parent has not collected its exit status.

---

## 29. Process signals

Linux processes can receive signals.

| Signal | Number | Purpose |
|---|---:|---|
| SIGHUP | 1 | Often used to reload configuration |
| SIGINT | 2 | Interrupt, commonly Ctrl+C |
| SIGKILL | 9 | Forces process termination |
| SIGTERM | 15 | Requests process termination |
| SIGSTOP | 19 on common Linux architectures | Stops process execution |
| SIGCONT | 18 on common Linux architectures | Resumes a stopped process |

Start a test process:

```bash
sleep 300 &
```

Get its PID:

```bash
echo $!
```

Terminate gracefully:

```bash
kill -TERM PID
```

Replace `PID` with the actual process ID.

Force termination only when appropriate:

```bash
kill -KILL PID
```

SIGKILL cannot be caught or handled by the target process, so it cannot perform normal application cleanup in response.

For systemd-managed services, prefer:

```bash
sudo systemctl stop nginx
```

---

## 30. Understanding CPU utilization and load average

Execute:

```bash
uptime
```

Example:

```text
load average: 1.20, 0.85, 0.60
```

These values represent load averages over approximately:

```text
1 minute   5 minutes   15 minutes
  1.20        0.85         0.60
```

Linux load average includes runnable tasks and tasks in uninterruptible sleep.

It is not the same as CPU utilization percentage.

For a t3.medium instance with 2 vCPUs:

| Load average | Possible interpretation |
|---:|---|
| 0.5 | Relatively light workload |
| 1.0 | Moderate workload |
| 2.0 | Potentially fully utilized CPU capacity if load is CPU-bound |
| 4.0 | Possible CPU contention or I/O-related waiting |

### CPU monitoring

```bash
top
```

Common CPU fields:

| Field | Meaning |
|---|---|
| `us` | User-space CPU time |
| `sy` | Kernel-space CPU time |
| `ni` | CPU time for adjusted-priority tasks |
| `id` | Idle CPU time |
| `wa` | I/O wait accounting |
| `hi` | Hardware interrupt processing |
| `si` | Software interrupt processing |
| `st` | CPU time stolen by the hypervisor |

Install additional monitoring tools:

```bash
sudo apt install -y sysstat
```

```bash
mpstat -P ALL 1 5
```

| Parameter | Meaning |
|---|---|
| `-P ALL` | Displays individual CPUs |
| `1` | One-second sampling interval |
| `5` | Five reports |

For burstable EC2 instances such as T3, CPU credit metrics should also be considered when investigating sustained CPU performance problems.

---

## 31. Understanding Linux memory

```bash
free -h
```

Example:

```text
               total   used   free   shared  buff/cache  available
Mem:           3.8Gi   1.2Gi  500Mi  20Mi    2.1Gi       2.4Gi
Swap:          0B      0B     0B
```

| Column | Meaning |
|---|---|
| total | Total usable memory |
| used | Memory reported as used |
| free | Completely unused memory |
| shared | Primarily shared memory usage |
| buff/cache | Kernel buffers and caches |
| available | Estimated memory available for new workloads without swapping |

### Why does Linux use so much cache?

Linux uses otherwise available memory to cache frequently accessed data.

This improves filesystem and application performance.

```text
Physical RAM
├── Application memory
├── Kernel memory
├── Filesystem cache
└── Unused memory
```

Low `free` memory does not automatically mean the server is running out of memory.

The `available` value, swap activity, memory pressure and application behaviour are generally more useful.

### Additional memory commands

```bash
cat /proc/meminfo
```

```bash
vmstat 1 5
```

Important `vmstat` fields:

| Field | Meaning |
|---|---|
| `r` | Runnable processes |
| `b` | Processes blocked on I/O |
| `swpd` | Swap usage |
| `si` | Swap-in activity |
| `so` | Swap-out activity |
| `bi` | Blocks received from block devices |
| `bo` | Blocks sent to block devices |
| `wa` | I/O wait accounting |

Find memory-intensive processes:

```bash
ps -eo pid,user,comm,%mem,rss --sort=-rss | head -n 10
```

RSS is resident memory and can include shared pages, so adding RSS values does not always produce accurate total memory usage.

---

## 32. Swap and OOM Killer

Swap provides backing storage for certain memory pages.

```text
Application memory
       │
       ▼
Physical RAM
       │
       └── Under memory pressure
                   │
                   ▼
              Swap space
```

Check swap:

```bash
swapon --show
free -h
```

Disable swap:

```bash
sudo swapoff -a
```

This is commonly used during conventional kubeadm cluster preparation.

Modern Kubernetes can support swap under appropriate configuration, but it must be configured deliberately.

### OOM Killer

When Linux cannot satisfy memory allocation requirements, the kernel may terminate processes to recover memory.

Check:

```bash
sudo journalctl -k | grep -Ei 'out of memory|oom-kill|killed process'
```

Docker or Kubernetes containers can also be terminated because they exceed their configured cgroup memory limits, even when the host has available memory.

---

# Part 5 — Linux Services and Package Management

## 33. Understanding systemd

`systemd` manages services and many aspects of system initialization.

```text
systemd
├── ssh.service
├── nginx.service
├── docker.service
├── containerd.service
├── kubelet.service
└── cron.service
```

### Important systemctl commands

| Command | Purpose |
|---|---|
| `systemctl status nginx` | Displays service status |
| `sudo systemctl start nginx` | Starts service |
| `sudo systemctl stop nginx` | Stops service |
| `sudo systemctl restart nginx` | Stops and starts service |
| `sudo systemctl reload nginx` | Requests configuration reload if supported |
| `sudo systemctl enable nginx` | Configures service startup at boot |
| `sudo systemctl disable nginx` | Removes automatic startup configuration |
| `sudo systemctl enable --now nginx` | Enables and starts service |
| `systemctl is-active nginx` | Checks current activity |
| `systemctl is-enabled nginx` | Checks startup configuration |
| `systemctl --failed` | Lists failed units |
| `systemctl cat nginx` | Displays unit definitions and overrides |
| `sudo systemctl daemon-reload` | Reloads systemd unit definitions |

### Start vs enable

```text
start  → Start the service now
enable → Configure automatic startup
```

A service can be running without being enabled, or enabled without currently running.

---

## 34. Linux logging with journalctl

```bash
sudo journalctl -u nginx
```

| Flag | Purpose |
|---|---|
| `-u nginx` | Selects Nginx service logs |
| `-f` | Follows new log entries |
| `-n 50` | Displays the last 50 entries |
| `-b` | Current boot |
| `-b -1` | Previous boot, if retained |
| `-k` | Kernel messages |
| `-p err` | Error priority and more severe messages |
| `--since` | Selects start time |
| `--until` | Selects end time |
| `--no-pager` | Disables interactive pager |

Examples:

```bash
sudo journalctl -u containerd -n 100 --no-pager
```

```bash
sudo journalctl -u kubelet --since "30 minutes ago"
```

```bash
sudo journalctl -p err -b
```

Check journal storage consumption:

```bash
sudo journalctl --disk-usage
```

In banking environments, access to system and application logs should be controlled because logs may contain confidential information.

---

## 35. Package management in Ubuntu

Ubuntu uses APT and dpkg.

```text
APT
├── Resolves dependencies
├── Downloads packages
├── Manages repositories
└── Uses dpkg for package operations
```

| Command | Purpose |
|---|---|
| `sudo apt update` | Refreshes package metadata |
| `sudo apt upgrade` | Upgrades installed packages |
| `sudo apt install nginx` | Installs Nginx and dependencies |
| `sudo apt remove nginx` | Removes package while retaining certain configuration |
| `sudo apt purge nginx` | Removes package and package-managed configuration |
| `sudo apt autoremove` | Removes dependencies no longer required |
| `apt search nginx` | Searches available packages |
| `apt show nginx` | Displays package information |
| `apt list --installed` | Lists installed packages |
| `dpkg -l` | Lists package database entries |
| `dpkg -L nginx` | Lists files belonging to a package |
| `dpkg -S /usr/sbin/nginx` | Identifies the package owning a file |

### Difference between update and upgrade

```text
apt update
    │
    └── Downloads latest package information

apt upgrade
    │
    └── Installs available package upgrades
```

In production, package upgrades should follow maintenance, testing and change-management procedures.

---

# Part 6 — Linux Networking in Detail

Networking is particularly important for cloud computing, Docker, Kubernetes, database connectivity and troubleshooting.

---

## 36. How Linux networking works

```text
Application
    │
    ▼
Socket
    │
    ▼
TCP / UDP
    │
    ▼
IP Routing
    │
    ▼
Netfilter / Firewall
    │
    ▼
Network Interface
    │
    ▼
Network
```

When a Python application connects to Oracle Database:

```text
Python Application
       │
       ▼
Oracle Driver
       │
       ▼
TCP Socket
       │
       ▼
Linux Network Stack
       │
       ▼
EC2 Network Interface
       │
       ▼
AWS VPC
       │
       ▼
Oracle Database Server :1521
```

Linux is responsible for creating sockets, selecting routes, transmitting packets and processing incoming network traffic.

---

## 37. Understanding network interfaces

A network interface is a physical or virtual communication endpoint.

```bash
ip link show
```

```bash
ip address show
```

Shorter alternatives:

```bash
ip a
ip -br addr
```

Example:

```text
lo       UNKNOWN   127.0.0.1/8 ::1/128
ens5     UP        172.31.10.25/20
docker0  UP        172.17.0.1/16
cni0     UP        10.244.1.1/24
```

| Interface | Purpose |
|---|---|
| `lo` | Loopback interface |
| `eth0` | Traditional Ethernet interface name |
| `ens5` | Common predictable interface name on EC2 |
| `docker0` | Docker's default bridge |
| `cni0` | Bridge used by certain Kubernetes CNI configurations |
| `veth...` | Virtual Ethernet interface |
| `flannel.1` | Common Flannel VXLAN interface |
| `tun0` | Tunnel interface, often associated with VPNs |

Actual interface names depend on the system.

### Understanding interface states

```bash
ip link show ens5
```

| State or flag | Meaning |
|---|---|
| UP | Interface administratively enabled |
| LOWER_UP | Lower-layer connectivity is available |
| DOWN | Interface is disabled or operationally down |
| LOOPBACK | Loopback interface |
| MULTICAST | Supports multicast |

### Enable or disable an interface

```bash
sudo ip link set ens5 up
```

```bash
sudo ip link set ens5 down
```

**Do not disable the primary network interface of an EC2 instance while connected through SSH.** You can lose access to the server.

---

## 38. Understanding IP addresses and CIDR

An IP address identifies a network-layer endpoint.

Example:

```text
172.31.10.25/20
```

The `/20` is the CIDR prefix length.

It indicates that the first 20 bits identify the network prefix and the remaining 12 bits identify addresses within that network.

```text
IPv4 address = 32 bits

/20 = 20 network bits + 12 host bits
```

### Common CIDR ranges

| CIDR | Subnet mask | Total addresses |
|---|---|---:|
| `/8` | 255.0.0.0 | 16,777,216 |
| `/16` | 255.255.0.0 | 65,536 |
| `/20` | 255.255.240.0 | 4,096 |
| `/24` | 255.255.255.0 | 256 |
| `/26` | 255.255.255.192 | 64 |
| `/28` | 255.255.255.240 | 16 |
| `/32` | 255.255.255.255 | 1 |

Cloud providers may reserve additional addresses within subnets.

For example, an AWS IPv4 VPC subnet normally reserves five addresses, so a `/24` subnet provides 251 assignable addresses.

### Example: `172.31.10.25/20`

| Property | Value |
|---|---|
| IP address | 172.31.10.25 |
| Network address | 172.31.0.0 |
| Broadcast address | 172.31.15.255 |
| Subnet mask | 255.255.240.0 |
| Total addresses | 4,096 |

Install a subnet calculation utility:

```bash
sudo apt install -y ipcalc
```

Execute:

```bash
ipcalc 172.31.10.25/20
```

---

## 39. Private IP vs public IP

An EC2 instance may have both private and public IP addresses.

```text
Internet
    │
    ▼
Public IP: 203.0.113.10
    │
    ▼
AWS Internet Gateway / Address Mapping
    │
    ▼
Private IP: 172.31.10.25
    │
    ▼
EC2 Instance
```

The public IP above is a documentation example, not a real server address.

### Private IPv4 ranges

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Check local addresses:

```bash
hostname -I
```

```bash
ip -4 addr show scope global
```

On EC2, the public IPv4 address is normally mapped by AWS rather than directly configured on the Linux network interface.

Therefore, `ip addr` may display only the private address.

### Check EC2 metadata using IMDSv2

```bash
TOKEN=$(curl -fsS -X PUT \
"http://169.254.169.254/latest/api/token" \
-H "X-aws-ec2-metadata-token-ttl-seconds: 60")
```

Get private IP:

```bash
curl -fsS \
-H "X-aws-ec2-metadata-token: $TOKEN" \
http://169.254.169.254/latest/meta-data/local-ipv4
```

Get public IP, if assigned:

```bash
curl -fsS \
-H "X-aws-ec2-metadata-token: $TOKEN" \
http://169.254.169.254/latest/meta-data/public-ipv4
```

This requires EC2 Instance Metadata Service access. The public IP endpoint may return an error if no public IPv4 address is assigned.

---

## 40. How to identify the primary network interface and IP

A server can have multiple IP addresses because of Docker, Kubernetes, VPNs and multiple network interfaces.

```bash
hostname -I
```

Example:

```text
172.31.10.25 172.17.0.1 10.244.1.1
```

Which address should the application use?

Check the default route:

```bash
ip route show default
```

Example:

```text
default via 172.31.0.1 dev ens5
```

This indicates that the default route uses `ens5`.

Check the address:

```bash
ip -4 addr show dev ens5
```

Alternatively:

```bash
ip route get 1.1.1.1
```

Example:

```text
1.1.1.1 via 172.31.0.1 dev ens5 src 172.31.10.25
```

| Field | Meaning |
|---|---|
| `via` | Next-hop gateway |
| `dev` | Outgoing interface |
| `src` | Selected source IP |

This command performs a route lookup. It does not need to send a packet to `1.1.1.1`.

The selected source IP is destination-dependent, so a multi-homed server may use different source addresses for different networks.

---

## 41. Understanding routing tables

Routing determines where Linux sends packets.

```bash
ip route
```

Example:

```text
default via 172.31.0.1 dev ens5
172.31.0.0/20 dev ens5 proto kernel scope link src 172.31.10.25
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1
10.244.1.0/24 dev cni0 proto kernel scope link src 10.244.1.1
```

### Interpretation

| Destination | Interface or gateway |
|---|---|
| 172.31.0.0/20 | Directly through ens5 |
| 172.17.0.0/16 | Docker bridge |
| 10.244.1.0/24 | Kubernetes bridge |
| Other destinations | Default gateway |

### Longest prefix match

Suppose these routes exist:

```text
10.0.0.0/8
10.10.0.0/16
10.10.20.0/24
default
```

For destination `10.10.20.15`, Linux generally chooses the most specific matching route:

```text
10.10.20.0/24
```

### Routing commands

| Command | Purpose |
|---|---|
| `ip route` | Displays main routing table |
| `ip route show default` | Displays default routes |
| `ip route get ADDRESS` | Determines route for a destination |
| `ip route show table all` | Displays all routing tables |
| `ip rule show` | Displays policy routing rules |
| `ip -6 route` | Displays IPv6 routes |

A Linux routing table and an AWS VPC route table are separate components. Both may affect whether traffic reaches its destination.

---

## 42. MAC addresses, ARP and neighbour tables

An IPv4 address identifies a network-layer destination. A MAC address identifies a link-layer endpoint.

When Linux needs to send traffic to another device on a local IPv4 network, it may use ARP to discover the appropriate link-layer address.

```text
Server A
IP: 192.168.1.10
       │
       │ Who has 192.168.1.20?
       ▼
Server B
IP: 192.168.1.20
       │
       │ Responds with link-layer address
       ▼
Server A stores neighbour information
```

Inspect:

```bash
ip neigh show
```

Example:

```text
172.31.0.1 dev ens5 lladdr 02:11:22:33:44:55 REACHABLE
```

| Field | Meaning |
|---|---|
| `172.31.0.1` | Neighbour IP |
| `dev ens5` | Associated interface |
| `lladdr` | Link-layer address |
| `REACHABLE` | Neighbour reachability state |

IPv6 uses Neighbor Discovery rather than ARP.

On cloud networks, the underlying network virtualization can handle these operations differently from a traditional physical LAN.

---

## 43. TCP, UDP and ICMP

| Protocol | Responsibility | Example |
|---|---|---|
| TCP | Reliable, ordered byte-stream communication | SSH, HTTPS, Oracle Database |
| UDP | Connectionless datagram communication | DNS, streaming, QUIC |
| ICMP | Network control and diagnostic messages | Ping |

### TCP connection establishment

```text
Client                       Server
   │                            │
   ├──────── SYN ──────────────►│
   │                            │
   │◄────── SYN-ACK ─────────────┤
   │                            │
   ├──────── ACK ──────────────►│
   │                            │
   │     Connection Established │
```

This is the TCP three-way handshake.

For Oracle Database:

```text
Client: 172.31.10.10:49152
Server: 172.31.10.20:1521
```

The client normally uses a temporary source port, while the server listens on a known destination port.

---

## 44. Understanding network ports

An IP address identifies a network endpoint, while a transport-layer port identifies a communication endpoint used by an application.

| Port | Common service |
|---:|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 1521 | Oracle Database |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6443 | Kubernetes API server |
| 10250 | kubelet API |
| 2379 | etcd client communication |
| 2380 | etcd peer communication |
| 3000 | Grafana default |
| 3100 | Loki default HTTP port |
| 9090 | Prometheus default |

Applications can be configured to use non-default ports.

### Important distinction

```text
Server IP: 172.31.10.25

Port 22   → SSH
Port 80   → Nginx
Port 1521 → Oracle
Port 3000 → Grafana
Port 9090 → Prometheus
```

Multiple applications can run on the same server using different listening ports.

---

## 45. Understanding the ss command

`ss` displays socket information.

It is the modern alternative to many `netstat` operations.

```bash
sudo ss -lntp
```

| Flag | Meaning |
|---|---|
| `-l` | Displays listening sockets |
| `-n` | Uses numeric addresses and ports |
| `-t` | Displays TCP sockets |
| `-p` | Displays associated process information |

Example:

```text
State   Local Address:Port   Process
LISTEN  0.0.0.0:22           sshd
LISTEN  127.0.0.1:8000       python
LISTEN  0.0.0.0:80           nginx
```

### Understanding listening addresses

| Address | Meaning |
|---|---|
| `127.0.0.1:8000` | Accessible through IPv4 loopback only |
| `0.0.0.0:8000` | Listens on all local IPv4 interfaces |
| `172.31.10.25:8000` | Listens on that specific local address |
| `[::]:8000` | IPv6 wildcard listener; IPv4 behaviour depends on configuration |

A wildcard listener does not automatically make an application publicly accessible. Routing, firewalls, cloud security groups and other controls still apply.

### Additional commands

```bash
sudo ss -lunp
```

Displays UDP sockets in the relevant listening/unconnected state.

```bash
sudo ss -antp
```

Displays TCP sockets, including established connections.

```bash
ss -s
```

Displays socket statistics.

```bash
sudo ss -lntp 'sport = :1521'
```

Checks listening TCP sockets on port 1521.

### Alternative using lsof

```bash
sudo lsof -nP -iTCP:1521 -sTCP:LISTEN
```

| Flag | Purpose |
|---|---|
| `-n` | Disables hostname resolution |
| `-P` | Displays numeric port numbers |
| `-iTCP:1521` | Selects TCP port 1521 |
| `-sTCP:LISTEN` | Selects listening TCP sockets |

---

## 46. Understanding DNS

DNS translates names into network-related records, including IP addresses.

```text
Application requests database.internal
                │
                ▼
Linux Name Resolution
                │
                ▼
Configured DNS Resolver
                │
                ▼
172.31.10.20
                │
                ▼
Application connects to IP
```

### Important DNS files

| File | Purpose |
|---|---|
| `/etc/hosts` | Local static hostname mappings |
| `/etc/resolv.conf` | Resolver configuration |
| `/etc/nsswitch.conf` | Name-service lookup configuration |
| `/etc/systemd/resolved.conf` | systemd-resolved configuration |

On Ubuntu, `/etc/resolv.conf` may be managed through systemd-resolved and other networking components.

Check:

```bash
cat /etc/resolv.conf
```

```bash
resolvectl status
```

### DNS troubleshooting commands

```bash
getent hosts example.com
```

Uses the configured system name-service mechanism.

Install DNS utilities:

```bash
sudo apt install -y dnsutils
```

```bash
dig example.com
```

Display only short answers:

```bash
dig +short example.com
```

Query a specific record type:

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
```

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Canonical name alias |
| MX | Mail exchange |
| NS | Authoritative name server |
| TXT | Text-based information |
| PTR | Reverse DNS mapping |

### Real-world scenario

The application reports:

```text
Could not resolve database.internal
```

But connecting directly to `172.31.10.20` works.

This suggests a name-resolution problem rather than a database server failure.

---

## 47. Understanding ping

```bash
ping -c 4 172.31.10.20
```

`ping` commonly sends ICMP Echo Requests and waits for Echo Replies.

| Flag | Purpose |
|---|---|
| `-c 4` | Sends four requests |
| `-i 2` | Two-second interval |
| `-W 2` | Reply timeout setting |
| `-4` | Uses IPv4 |
| `-6` | Uses IPv6 |

Example output:

```text
64 bytes from 172.31.10.20: icmp_seq=1 ttl=64 time=0.35 ms
```

| Field | Meaning |
|---|---|
| 64 bytes | Reported ICMP reply size |
| icmp_seq | Sequence number |
| ttl | Remaining Time To Live |
| time | Round-trip time |

### Limitations of ping

A successful ping does not prove:

- Oracle Database is running.
- TCP port 1521 is open.
- Authentication works.
- SQL queries execute successfully.

Similarly, a failed ping does not prove the server is unavailable because ICMP may be blocked.

---

## 48. Testing TCP connectivity using netcat

Install:

```bash
sudo apt install -y netcat-openbsd
```

Test Oracle Database:

```bash
nc -vz -w 5 172.31.10.20 1521
```

| Flag | Purpose |
|---|---|
| `-v` | Verbose output |
| `-z` | Checks connection without normal data transfer |
| `-w 5` | Timeout of five seconds |

### Possible results

| Result | Possible interpretation |
|---|---|
| Connection succeeded | TCP connection established |
| Connection refused | No listener or active rejection |
| Connection timed out | Traffic dropped, routing problem or unavailable destination |
| Network unreachable | No suitable network route |
| Name resolution failed | DNS or name-service problem |

A successful TCP connection is not the same as successful application authentication.

For Oracle, the next step would be testing the database service name and credentials.

---

## 49. Understanding curl

`curl` transfers data using supported application protocols, particularly HTTP and HTTPS.

```bash
curl http://127.0.0.1:80
```

### Common curl flags

| Flag | Purpose |
|---|---|
| `-I` | Requests HTTP headers using HEAD |
| `-v` | Displays verbose connection details |
| `-s` | Silent mode |
| `-S` | Displays errors when used with silent mode |
| `-f` | Returns failure for certain HTTP error responses |
| `-L` | Follows redirects |
| `-o file` | Writes response to a file |
| `-H` | Adds request header |
| `-X` | Specifies HTTP method |
| `-d` | Sends request data |
| `--connect-timeout` | Limits connection establishment time |
| `--max-time` | Limits total operation time |

Check an application health endpoint:

```bash
curl -fsS --connect-timeout 3 --max-time 10 \
http://127.0.0.1:8000/health
```

### Measure application response time

```bash
curl -sS -o /dev/null \
-w 'DNS: %{time_namelookup}s\nTCP: %{time_connect}s\nTLS: %{time_appconnect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n' \
https://example.com
```

| Measurement | Meaning |
|---|---|
| time_namelookup | Time until name resolution completes |
| time_connect | Time until connection establishment completes |
| time_appconnect | Time until TLS or related handshake completes |
| time_starttransfer | Time until first response byte |
| time_total | Total request duration |

These measurements are cumulative from the start of the operation, not independent phase durations.

This is particularly useful when investigating application latency as an SRE.

---

## 50. Traceroute and network path troubleshooting

Install:

```bash
sudo apt install -y traceroute
```

Execute:

```bash
traceroute example.com
```

Use TCP probes:

```bash
sudo traceroute -T -p 443 example.com
```

| Flag | Purpose |
|---|---|
| `-T` | Uses TCP probes |
| `-p 443` | Specifies destination port |
| `-n` | Avoids reverse DNS lookups |

Alternative:

```bash
tracepath example.com
```

For continuous path measurements:

```bash
sudo apt install -y mtr-tiny
```

```bash
mtr -rw -c 10 example.com
```

| Flag | Purpose |
|---|---|
| `-r` | Report mode |
| `-w` | Wide report format |
| `-c 10` | Ten measurement cycles |

Intermediate devices may suppress diagnostic responses while still forwarding normal traffic. Missing hops or intermediate packet loss must therefore be interpreted carefully.

---

## 51. Packet capture using tcpdump

`tcpdump` allows administrators to observe network packets.

Install:

```bash
sudo apt install -y tcpdump
```

List capture interfaces:

```bash
sudo tcpdump -D
```

Capture SSH traffic metadata:

```bash
sudo tcpdump -ni ens5 -c 20 'tcp port 22'
```

| Flag | Purpose |
|---|---|
| `-n` | Disables address name resolution |
| `-i ens5` | Selects network interface |
| `-c 20` | Stops after 20 captured packets |
| `tcp port 22` | Capture filter |

Capture Oracle connection traffic:

```bash
sudo tcpdump -ni any -c 30 'tcp port 1521'
```

### Interpret TCP flags

| Flag | Meaning |
|---|---|
| SYN | Connection initiation |
| SYN-ACK | Connection response |
| ACK | Acknowledgement |
| FIN | Connection termination |
| RST | Connection reset |

### Troubleshooting example

If repeated SYN packets are sent but no SYN-ACK is received, investigate:

- AWS security groups.
- Network ACLs.
- Linux firewall.
- Routing.
- Destination availability.

If a RST is returned, investigate whether the port has a listener or whether a firewall is actively rejecting the connection.

Packet captures in banking environments must be strictly controlled. They can contain confidential data, particularly when application traffic is not encrypted.

---

## 52. Linux firewall architecture

Linux provides packet filtering through the kernel's Netfilter framework.

```text
Firewall management tools
├── nft
├── iptables
├── UFW
└── firewalld
        │
        ▼
Linux Netfilter framework
        │
        ▼
Network packets
```

| Component | Responsibility |
|---|---|
| Netfilter | Kernel packet-processing framework |
| nftables | Modern packet filtering and NAT framework |
| iptables | Traditional firewall command interface |
| UFW | Higher-level firewall management tool |
| firewalld | Zone-based firewall management |

Modern Ubuntu commonly uses an nftables-backed iptables implementation.

Check:

```bash
iptables --version
```

---

## 53. Understanding INPUT, OUTPUT and FORWARD

```text
                 Incoming Packet
                       │
                       ▼
                 Routing Decision
                  │           │
                  │           └── Destination elsewhere
                  ▼                        │
                INPUT                      ▼
                  │                     FORWARD
                  ▼                        │
          Local Application                ▼
                  │                  Outgoing Network
                  ▼
                OUTPUT
                  │
                  ▼
           Outgoing Network
```

| Chain | Purpose |
|---|---|
| INPUT | Traffic destined for the local host |
| OUTPUT | Traffic generated by the local host |
| FORWARD | Traffic routed through the host |

Docker and Kubernetes frequently use forwarding and NAT mechanisms to implement container networking.

Inspect firewall rules:

```bash
sudo iptables -L -n -v
```

| Flag | Purpose |
|---|---|
| `-L` | Lists rules |
| `-n` | Numeric addresses and ports |
| `-v` | Verbose information including counters |

Inspect NAT:

```bash
sudo iptables -t nat -L -n -v
```

Inspect nftables:

```bash
sudo nft list ruleset
```

Do not flush firewall rules on a running Kubernetes or Docker server simply to troubleshoot connectivity. This can break container networking and existing security controls.

---

## 54. Managing firewalls using UFW

Check:

```bash
sudo ufw status verbose
```

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow Oracle only from a particular application server:

```bash
sudo ufw allow from 172.31.10.10 to any port 1521 proto tcp
```

List numbered rules:

```bash
sudo ufw status numbered
```

Delete a rule by number:

```bash
sudo ufw delete RULE_NUMBER
```

Replace `RULE_NUMBER` with the actual rule number.

Before enabling or changing a firewall on a remote EC2 server, ensure SSH or another recovery mechanism remains available.

Docker-published ports can interact with host firewall rules in ways that bypass some UFW expectations. Use AWS security groups and appropriately designed container firewall policies as additional controls.

---

## 55. Linux firewall vs AWS security groups vs NACLs

| Feature | Linux firewall | AWS security group | AWS network ACL |
|---|---|---|---|
| Location | Operating system | Associated with network interfaces | Subnet boundary |
| Stateful behaviour | Depends on rules | Stateful | Stateless |
| Allow rules | Yes | Yes | Yes |
| Deny rules | Yes | No explicit deny rules | Yes |
| Application visibility | Host networking | AWS network layer | AWS subnet layer |
| Management | nftables, iptables, UFW | AWS console/API | AWS console/API |

Example:

```text
Application Server
        │
        ▼
AWS Network ACL
        │
        ▼
Database Security Group
        │
        ▼
Linux Firewall
        │
        ▼
Oracle Listener :1521
```

All relevant network layers must allow the communication.

A correctly configured AWS security group does not guarantee that a Linux application is listening on the required port.

---

## 56. Linux bridges, veth and container networking

A Linux bridge acts as a software-based Layer 2 switch.

```text
Container A                 Container B
   eth0                        eth0
     │                           │
   veth pair                  veth pair
     │                           │
     └──────── Linux Bridge ─────┘
                    │
                    ▼
               Host Network
```

Inspect bridges:

```bash
ip link show type bridge
```

Inspect bridge ports:

```bash
bridge link
```

Inspect forwarding database:

```bash
bridge fdb show
```

Inspect virtual Ethernet interfaces:

```bash
ip link show type veth
```

Docker's default bridge network commonly uses `docker0`.

Certain Kubernetes CNI implementations use bridges such as `cni0`. Other CNI implementations use different networking mechanisms, including routed networks or eBPF.

---

## 57. IP forwarding and Kubernetes

Check:

```bash
sysctl net.ipv4.ip_forward
```

Example:

```text
net.ipv4.ip_forward = 1
```

### What does IP forwarding do?

Suppose a Linux server receives a packet whose destination is another machine.

```text
Network A
    │
    ▼
Linux Router
    │
    ▼
Network B
```

With IP forwarding enabled, Linux can route eligible packets between interfaces, subject to routing and firewall configuration.

Enable temporarily:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Configure persistence:

```bash
echo 'net.ipv4.ip_forward = 1' |
sudo tee /etc/sysctl.d/99-ip-forward.conf
```

Apply:

```bash
sudo sysctl --system
```

This is commonly required for conventional container networking.

### Bridge Netfilter

```bash
sudo modprobe br_netfilter
```

```bash
sysctl net.bridge.bridge-nf-call-iptables
```

When appropriately enabled, bridged IPv4 traffic can be passed through IP Netfilter hooks.

These settings are relevant to some Kubernetes networking implementations but are not universal requirements for every CNI.

---

## 58. Practical networking lab — Localhost vs external interfaces

Create a test web server:

```bash
mkdir -p ~/network-lab
cd ~/network-lab

echo "Linux networking demonstration" > index.html
```

Start a Python HTTP server bound to localhost:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

From another terminal:

```bash
curl http://127.0.0.1:8000
```

Check listener:

```bash
ss -lntp 'sport = :8000'
```

Expected:

```text
127.0.0.1:8000
```

A remote machine cannot normally connect directly to this listener.

Stop the server using `Ctrl+C`.

Start it on all IPv4 interfaces:

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

Check:

```bash
ss -lntp 'sport = :8000'
```

Expected:

```text
0.0.0.0:8000
```

From another authorized EC2 instance:

```bash
curl http://PRIVATE_IP:8000
```

The relevant security group and firewall rules must allow the connection.

Use only fictional content and restrict access to your training environment. Python's built-in HTTP server is not intended for production deployment.

---

# Part 7 — Linux Storage in Detail

Storage is one of the most important areas for SREs because disk capacity, inode exhaustion, I/O latency and filesystem failures can bring down otherwise healthy applications.

---

## 59. Understanding the Linux storage architecture

```text
Application
    │
    ▼
File / Directory
    │
    ▼
Virtual Filesystem (VFS)
    │
    ▼
Filesystem (ext4, XFS)
    │
    ▼
Partition or Logical Volume
    │
    ▼
Block Device
    │
    ▼
Physical Disk / AWS EBS Volume
```

Not every layer is mandatory. A filesystem can be created directly on a block device without a partition or LVM.

| Layer | Example |
|---|---|
| Physical or virtual disk | AWS EBS volume |
| Block device | `/dev/nvme1n1` |
| Partition | `/dev/nvme1n1p1` |
| LVM logical volume | `/dev/vgdata/lvapp` |
| Filesystem | ext4 |
| Mount point | `/data` |
| Application file | `/data/application.log` |

---

## 60. Disk vs partition vs filesystem vs mount point

These concepts are frequently confused.

Imagine you attach a new 20 GiB EBS volume to an EC2 instance.

```text
20 GiB EBS Volume
        │
        ▼
/dev/nvme1n1
        │
        ▼
/dev/nvme1n1p1
        │
        ▼
ext4 Filesystem
        │
        ▼
Mounted at /data
        │
        ▼
/data/application.log
```

| Component | Explanation |
|---|---|
| Disk | Storage device |
| Partition | Defined region of a storage device |
| Filesystem | Structure for organizing files and directories |
| Mount point | Directory where filesystem becomes accessible |
| File | Data stored within the filesystem |

Attaching an EBS volume does not automatically mean it is formatted or mounted.

---

## 61. Understanding lsblk

```bash
lsblk
```

Example:

```text
NAME         MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
nvme0n1      259:0    0  30G  0 disk
└─nvme0n1p1  259:1    0  30G  0 part /
nvme1n1      259:2    0  20G  0 disk
```

| Column | Meaning |
|---|---|
| NAME | Device name |
| MAJ:MIN | Kernel major and minor device numbers |
| RM | Removable device indicator |
| SIZE | Device capacity |
| RO | Read-only indicator |
| TYPE | Disk, partition, LVM or other device type |
| MOUNTPOINTS | Mounted locations |

Display filesystem information:

```bash
lsblk -f
```

Customize columns:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS
```

| Flag | Purpose |
|---|---|
| `-f` | Displays filesystem information |
| `-o` | Specifies output columns |
| `-p` | Displays full device paths |
| `-d` | Displays devices without dependent entries |
| `-J` | Produces JSON output |

### Real-world use

If an EBS volume is attached but missing from `df -h`, check `lsblk`.

It may be present as a block device but not yet mounted.

---

## 62. Understanding df

`df` reports filesystem space usage.

```bash
df -h
```

Example:

```text
Filesystem       Size  Used Avail Use% Mounted on
/dev/nvme0n1p1    30G   18G   11G  63% /
/dev/nvme1n1p1    20G    5G   14G  27% /data
tmpfs            1.9G     0  1.9G   0% /dev/shm
```

| Column | Meaning |
|---|---|
| Filesystem | Mounted filesystem source |
| Size | Filesystem capacity |
| Used | Used space |
| Avail | Available space |
| Use% | Reported utilization |
| Mounted on | Mount location |

Available space may differ from total minus used because of filesystem reservations and accounting.

### Important flags

| Command | Purpose |
|---|---|
| `df -h` | Human-readable capacity |
| `df -H` | Uses decimal units |
| `df -T` | Displays filesystem type |
| `df -hT` | Human-readable usage and type |
| `df -i` | Displays inode utilization |
| `df -h /var/log` | Displays filesystem containing `/var/log` |
| `df --output=source,size,used,avail,pcent,target` | Selects output columns |

### What is tmpfs?

`tmpfs` is a memory-backed filesystem that can use RAM and, where available, swap.

It is not an ordinary persistent EBS filesystem.

---

## 63. Understanding du

`du` reports disk usage associated with files and directories.

```bash
du -sh /var/log
```

| Flag | Purpose |
|---|---|
| `-s` | Summary |
| `-h` | Human-readable size |
| `-a` | Includes files |
| `-x` | Stays within one filesystem |
| `--max-depth=1` | Limits directory reporting depth |
| `--apparent-size` | Reports logical size rather than allocated disk usage |

Find large directories:

```bash
sudo du -xhd1 /var | sort -hr
```

Example:

```text
12G  /var
8G   /var/lib
3G   /var/log
500M /var/cache
```

Investigate further:

```bash
sudo du -xhd1 /var/lib | sort -hr
```

Find large files:

```bash
sudo find /var -xdev -type f -size +500M \
-printf '%s %p\n' | sort -nr | head -n 10
```

### df vs du

| Feature | df | du |
|---|---|---|
| Measures | Filesystem usage | Accessible file and directory usage |
| Uses filesystem accounting | Yes | Not directly |
| Can show deleted but open file space | Yes | Usually no |
| Useful for | Overall capacity | Identifying space consumers |
| Traverses directory tree | No | Yes |

---

## 64. Why df and du sometimes show different results

Suppose:

```bash
df -h /
```

Shows:

```text
Used: 29G
```

But:

```bash
sudo du -xsh /
```

Shows:

```text
Used: 15G
```

Where is the remaining space?

One possible reason is a deleted file that is still open by a running process.

```text
Application opens app.log
         │
         ▼
app.log grows to 14 GB
         │
         ▼
Administrator deletes app.log
         │
         ▼
Directory entry disappears
         │
         ▼
Application still holds file open
         │
         ▼
Disk blocks remain allocated
```

Check:

```bash
sudo lsof +L1
```

`+L1` selects open files with a link count below one.

If a deleted log file remains open, the space is generally reclaimed when the process closes the file.

Depending on the application, an authorized log reopen, graceful restart or service reload may resolve the issue.

Other causes of `df` and `du` differences include filesystem metadata, reserved space, snapshots and inaccessible or covered directory contents.

---

## 65. Understanding inodes

An inode is a filesystem data structure containing metadata about a filesystem object.

```text
Directory Entry
├── Filename: application.log
└── Inode Number: 123456
              │
              ▼
            Inode
            ├── Owner UID
            ├── Group GID
            ├── Permissions
            ├── Size
            ├── Timestamps
            ├── Link count
            └── References to file data
```

The filename is normally stored in a directory entry, not directly in the inode.

Check inode number:

```bash
ls -i application.log
```

Detailed information:

```bash
stat application.log
```

### Inode exhaustion

Suppose a filesystem has:

```text
Storage capacity: 30 GB
Storage used:     5 GB

Total inodes:     1,000,000
Used inodes:      1,000,000
```

Although 25 GB of storage appears available, creating new files may fail because no inodes are available.

Check:

```bash
df -i
```

Example:

```text
Filesystem      Inodes  IUsed   IFree  IUse% Mounted on
/dev/root       1000000 1000000 0      100%  /
```

### Real-world causes

| Application behaviour | Possible inode impact |
|---|---|
| Millions of small cache files | High |
| Temporary session files | High |
| Uncontrolled log file creation | High |
| Large database data files | Usually relatively fewer inodes |
| Container image layers | Potentially high |

Find directories with high inode usage using GNU `du`:

```bash
sudo du --inodes -x -d 2 /var | sort -nr | head -n 20
```

Do not intentionally exhaust the inodes of your main EC2 filesystem for testing.

---

## 66. Hard links and symbolic links

### Hard link

```bash
echo "Linux storage" > original.txt
ln original.txt hardlink.txt
```

Check:

```bash
ls -li original.txt hardlink.txt
```

Both filenames refer to the same inode.

```text
original.txt ──────┐
                   ├── Inode 123456 → File data
hardlink.txt ──────┘
```

Deleting one filename does not remove the data while another hard link or open reference remains.

Hard links generally cannot cross filesystem boundaries.

### Symbolic link

```bash
ln -s original.txt symlink.txt
```

```text
symlink.txt
     │
     ▼
original.txt
     │
     ▼
Inode → File data
```

A symbolic link is a separate filesystem object containing a target path.

If the target is removed, the symbolic link can become broken.

| Feature | Hard link | Symbolic link |
|---|---|---|
| Same inode as target | Yes | No |
| Can cross filesystems | No | Yes |
| Can normally reference directories | No | Yes |
| Survives deletion of original filename | Yes | Target path may break |
| Stores target path | No | Yes |

Symbolic links are commonly used for configuration files, executable versions and application deployment directories.

---

## 67. Linux filesystem types

| Filesystem | Common use |
|---|---|
| ext4 | General-purpose Linux storage |
| XFS | Large filesystems and enterprise workloads |
| Btrfs | Copy-on-write and snapshot capabilities |
| ZFS | Advanced storage and integrity features |
| tmpfs | Temporary memory-backed storage |
| OverlayFS | Container image and writable layer management |
| NFS | Network file storage |
| CIFS/SMB | Shared network file storage |

Check:

```bash
df -hT
```

```bash
lsblk -f
```

```bash
cat /proc/filesystems
```

For Ubuntu EC2 training, ext4 is a straightforward filesystem to begin with.

---

## 68. Practical Lab — Attach, format and mount an AWS EBS volume

### Objective

Attach a new 5 GiB or 10 GiB EBS volume and make it accessible at `/data`.

```text
AWS EBS Volume
      │
      ▼
Attach to EC2
      │
      ▼
Identify Linux Device
      │
      ▼
Create Partition
      │
      ▼
Create Filesystem
      │
      ▼
Mount Filesystem
      │
      ▼
Configure Persistent Mount
```

### Step 1: Create and attach an EBS volume

In AWS, create a gp3 volume in the same Availability Zone as the EC2 instance and attach it to that instance.

### Step 2: Identify the device

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Example:

```text
nvme0n1       30G disk
└─nvme0n1p1   30G part ext4 /
nvme1n1       10G disk
```

The example assumes `/dev/nvme1n1` is the newly attached empty volume.

**Verify the actual device before proceeding. Device names can vary, and formatting the root disk or an existing data disk can destroy data.**

Inspect existing signatures:

```bash
sudo wipefs -n /dev/nvme1n1
```

The `-n` option performs inspection without making changes.

### Step 3: Create a partition

```bash
sudo fdisk /dev/nvme1n1
```

For a verified new empty disk, the interactive sequence is typically:

| Input | Purpose |
|---|---|
| `g` | Creates a GPT partition table |
| `n` | Creates a new partition |
| Enter | Accepts default partition number |
| Enter | Accepts default first sector |
| Enter | Accepts default last sector |
| `p` | Displays proposed partition table |
| `w` | Writes changes |

Creating a new partition table is destructive to existing partition information.

Verify:

```bash
lsblk
```

Expected new partition:

```text
/dev/nvme1n1p1
```

### Step 4: Create a filesystem

```bash
sudo mkfs.ext4 -L appdata /dev/nvme1n1p1
```

| Component | Purpose |
|---|---|
| `mkfs.ext4` | Creates an ext4 filesystem |
| `-L appdata` | Assigns a filesystem label |
| Device path | Partition being formatted |

Formatting destroys existing filesystem data on the selected partition.

### Step 5: Create a mount point

```bash
sudo mkdir -p /data
```

### Step 6: Mount the filesystem

```bash
sudo mount /dev/nvme1n1p1 /data
```

Verify:

```bash
df -hT /data
```

```bash
findmnt /data
```

### Step 7: Configure permissions

```bash
sudo chown "$(id -un):$(id -gn)" /data
sudo chmod 750 /data
```

Create a test file:

```bash
echo "Persistent EBS storage" > /data/test.txt
```

Verify:

```bash
cat /data/test.txt
```

The file is now stored on the mounted EBS filesystem rather than the EC2 root filesystem.

---

## 69. Understanding mount and umount

Mounting makes a filesystem accessible through a directory.

```bash
sudo mount /dev/nvme1n1p1 /data
```

Unmount:

```bash
sudo umount /data
```

Notice that the command is `umount`, not `unmount`.

### Important mount commands

| Command | Purpose |
|---|---|
| `mount` | Displays mounted filesystems |
| `findmnt` | Displays mount hierarchy |
| `findmnt /data` | Displays specific mount |
| `mount -t ext4 DEVICE PATH` | Mounts specified filesystem type |
| `mount -o ro DEVICE PATH` | Mounts read-only |
| `mount -a` | Mounts eligible filesystems from fstab |
| `umount /data` | Unmounts filesystem |

### Device is busy

If unmounting fails:

```text
target is busy
```

A process may be using the filesystem.

Check:

```bash
sudo fuser -vm /data
```

Or:

```bash
sudo lsof +f -- /data
```

A terminal whose current working directory is inside `/data` can also prevent normal unmounting.

Move outside the directory and stop or close authorized users of the filesystem before retrying.

---

## 70. Persistent mounts using `/etc/fstab`

A filesystem mounted manually with `mount` may not be automatically mounted after reboot.

Linux commonly uses:

```text
/etc/fstab
```

Check:

```bash
cat /etc/fstab
```

Get the filesystem UUID:

```bash
sudo blkid /dev/nvme1n1p1
```

Example:

```text
UUID="abcd1234-example" TYPE="ext4" LABEL="appdata"
```

Back up fstab:

```bash
sudo cp -a /etc/fstab /etc/fstab.backup
```

Edit:

```bash
sudo nano /etc/fstab
```

Add an entry using the actual UUID:

```fstab
UUID=YOUR-ACTUAL-UUID /data ext4 defaults,nofail 0 2
```

### Understanding fstab fields

| Field | Example | Meaning |
|---|---|---|
| Device | UUID=... | Filesystem identifier |
| Mount point | /data | Access directory |
| Filesystem | ext4 | Filesystem type |
| Options | defaults,nofail | Mount behaviour |
| Dump | 0 | Legacy dump backup setting |
| Pass | 2 | Filesystem check ordering |

### Why UUID instead of device name?

Device names can change across reboots or attachment operations.

A filesystem UUID provides a more stable identifier.

### Validate before rebooting

```bash
sudo findmnt --verify --verbose
```

```bash
sudo systemctl daemon-reload
```

On the disposable lab server, ensure no process is using `/data`, then:

```bash
sudo umount /data
sudo mount -a
findmnt /data
```

Verify:

```bash
cat /data/test.txt
```

`nofail` is convenient for optional training volumes. For critical production application storage, allowing boot to continue without the required volume may be inappropriate because applications could accidentally write to the underlying root filesystem.

---

## 71. Understanding mount options

| Option | Purpose |
|---|---|
| `defaults` | Standard default mount behaviour |
| `ro` | Read-only |
| `rw` | Read-write |
| `noexec` | Restricts direct execution from filesystem |
| `nosuid` | Prevents honoring SUID/SGID and related privilege mechanisms on execution |
| `nodev` | Prevents interpreting device special files |
| `nofail` | Allows boot to continue when mount is unavailable |
| `noatime` | Avoids normal access-time updates |
| `relatime` | Updates access time under reduced conditions |

For a dedicated log filesystem, options such as `nodev`, `nosuid` and potentially `noexec` may provide additional protection when compatible with application requirements.

`noexec` is not a complete guarantee that code stored on the filesystem cannot be interpreted by another executable.

---

## 72. Understanding LVM

LVM stands for Logical Volume Manager.

Traditional storage:

```text
Disk → Partition → Filesystem
```

LVM storage:

```text
Physical Volumes
├── Disk 1
└── Disk 2
      │
      ▼
Volume Group
      │
      ├── Logical Volume: app
      ├── Logical Volume: logs
      └── Logical Volume: database
```

| Component | Meaning |
|---|---|
| PV | Physical Volume |
| VG | Volume Group |
| LV | Logical Volume |

Suppose we have two 20 GiB EBS volumes.

LVM can combine their capacity into a volume group and allocate logical volumes from that pool.

```text
Volume Group: 40 GiB approximately

Application LV: 10 GiB
Logs LV:        10 GiB
Database LV:    15 GiB
Free capacity:   5 GiB approximately
```

### Inspection commands

Install tools:

```bash
sudo apt install -y lvm2
```

```bash
sudo pvs
sudo vgs
sudo lvs
```

| Command | Purpose |
|---|---|
| `pvs` | Displays physical volumes |
| `vgs` | Displays volume groups |
| `lvs` | Displays logical volumes |
| `pvdisplay` | Detailed physical volume information |
| `vgdisplay` | Detailed volume group information |
| `lvdisplay` | Detailed logical volume information |

### LVM creation workflow

On a separate verified empty training disk:

```bash
sudo pvcreate /dev/NEW_DISK
sudo vgcreate vgdata /dev/NEW_DISK
sudo lvcreate -L 4G -n lvapp vgdata
sudo mkfs.ext4 /dev/vgdata/lvapp
```

Replace `/dev/NEW_DISK` with an actual unused block device.

Create mount point and mount:

```bash
sudo mkdir -p /appdata
sudo mount /dev/vgdata/lvapp /appdata
```

Extend an existing logical volume when sufficient free extents exist:

```bash
sudo lvextend -r -L +1G /dev/vgdata/lvapp
```

| Flag | Purpose |
|---|---|
| `-L +1G` | Adds 1 GiB to logical volume size |
| `-r` | Attempts to resize the filesystem as well |

LVM provides storage flexibility but does not automatically provide redundancy or backups.

---

## 73. Expanding an AWS EBS volume

Suppose the root filesystem is 30 GiB and has reached 90% utilization.

You increase the EBS volume to 50 GiB through AWS.

Linux may now see:

```text
Disk size:       50 GiB
Partition size:  30 GiB
Filesystem:      30 GiB
```

Increasing the cloud volume does not necessarily expand every Linux storage layer automatically.

### Step 1: Verify disk and partition sizes

```bash
lsblk
df -hT /
```

### Step 2: Expand the partition if required

For an illustrative root partition `/dev/nvme0n1p1`:

```bash
sudo growpart /dev/nvme0n1 1
```

Here, `1` identifies partition number 1.

Install the utility if missing:

```bash
sudo apt install -y cloud-guest-utils
```

### Step 3: Expand the filesystem

For ext4:

```bash
sudo resize2fs /dev/nvme0n1p1
```

For XFS mounted at `/`:

```bash
sudo xfs_growfs /
```

Use only the command appropriate for the actual filesystem.

### Step 4: Verify

```bash
lsblk
df -hT /
```

Expected architecture:

```text
EBS Volume:  50 GiB
Partition:   50 GiB approximately
Filesystem:  50 GiB approximately
```

LVM-based systems require additional LVM-specific steps.

Before modifying production storage, take an appropriate backup or snapshot and verify the actual device layout.

---

## 74. Understanding disk performance

Storage capacity and storage performance are different.

A disk can have 500 GiB of available capacity but still perform poorly.

| Metric | Meaning |
|---|---|
| IOPS | Input/output operations per second |
| Throughput | Amount of data transferred per second |
| Latency | Time required to complete I/O |
| Queue depth | Outstanding I/O requests |
| Utilization | Device activity measurement |

### Real-world example

A database workload performs:

```text
5,000 operations per second
Each operation transfers 4 KiB
```

Approximate throughput:

```text
5,000 × 4 KiB = 20,000 KiB/s

Approximately 19.53 MiB/s
```

A database may require high IOPS even when throughput is relatively low.

A backup workload may perform fewer operations but transfer much larger amounts of data.

---

## 75. Monitoring disk I/O with iostat

Install:

```bash
sudo apt install -y sysstat
```

Execute:

```bash
iostat -xz 1 5
```

| Flag | Purpose |
|---|---|
| `-x` | Extended statistics |
| `-z` | Suppresses devices with no activity |
| `1` | One-second interval |
| `5` | Five reports |

The first report commonly contains statistics since boot. Use `-y` to omit it when sampling:

```bash
iostat -xyz 1 5
```

### Important metrics

| Metric | Meaning |
|---|---|
| `r/s` | Read requests per second |
| `w/s` | Write requests per second |
| `rkB/s` | Read throughput |
| `wkB/s` | Write throughput |
| `r_await` | Average read completion time including queueing |
| `w_await` | Average write completion time including queueing |
| `aqu-sz` | Average I/O queue size |
| `%util` | Percentage of time the device had I/O activity |

For modern parallel storage devices, `%util` alone is not a reliable measure of maximum storage saturation.

### Identify processes generating I/O

```bash
pidstat -d 1 5
```

Alternative:

```bash
sudo apt install -y iotop
sudo iotop
```

Availability of certain statistics depends on kernel configuration.

### SRE scenario

An Oracle application is responding slowly.

```text
CPU usage:          20%
Memory available:   2 GB
Disk usage:         40%
Disk I/O latency:   Very high
```

The problem may be storage performance rather than CPU, RAM or disk capacity.

On AWS, correlate Linux measurements with relevant EBS and EC2 CloudWatch metrics.

---

## 76. Filesystem health and repair

Linux filesystems can encounter corruption because of storage failures, unexpected interruptions or software problems.

Check kernel messages:

```bash
sudo journalctl -k | grep -Ei 'ext4|xfs|I/O error|filesystem'
```

Filesystem check utilities include:

| Command | Purpose |
|---|---|
| `fsck` | Frontend for filesystem checking utilities |
| `e2fsck` | Checks ext2/ext3/ext4 |
| `xfs_repair` | Repairs XFS filesystems |
| `tune2fs -l DEVICE` | Displays ext filesystem parameters |

Filesystem repair generally requires the filesystem to be unmounted or otherwise placed in an appropriate maintenance state.

Do not run repair operations on an active mounted root filesystem without following the correct recovery procedure.

---

## 77. Docker and containerd storage

Docker and containerd store container-related data on the host.

Common locations:

```text
/var/lib/docker/
/var/lib/containerd/
```

Check:

```bash
sudo du -xhd1 /var/lib/docker
```

```bash
sudo du -xhd1 /var/lib/containerd
```

Docker-specific usage:

```bash
docker system df
```

Detailed:

```bash
docker system df -v
```

### OverlayFS

Container image layers are commonly read-only.

```text
Container writable layer
─────────────────────────
Application image layer
─────────────────────────
Dependency image layer
─────────────────────────
Base operating system layer
```

OverlayFS presents these layers through a merged filesystem.

Check:

```bash
findmnt -t overlay
```

For containerd:

```bash
sudo ctr namespaces ls
```

```bash
sudo ctr -n k8s.io images ls
```

```bash
sudo ctr -n k8s.io snapshots ls
```

Do not manually delete directories from `/var/lib/docker` or `/var/lib/containerd` to reclaim space. Use supported runtime cleanup mechanisms after verifying which resources are no longer required.

---

## 78. Block storage vs file storage vs object storage

| Feature | Block storage | File storage | Object storage |
|---|---|---|---|
| Access model | Blocks | Files and directories | Objects and API |
| AWS example | EBS | EFS | S3 |
| Linux filesystem | Usually created on device | Provided by file service | Not a native block filesystem |
| Typical use | OS, databases | Shared application files | Backups, archives, artifacts |
| Mounting | Standard filesystem mount | NFS or supported protocol | API or specialized mounting tools |
| Multi-server access | Depends on configuration | Common | Common through API |

### Banking application example

```text
Oracle Database
    └── EBS block storage

Shared application documents
    └── EFS file storage

Encrypted backup archives
    └── S3 object storage
```

A persistent disk is not a backup. A complete backup strategy requires separate copies, recovery procedures and restoration testing.

---

# Part 8 — Linux Troubleshooting for SRE and DevOps

## 79. Scenario 1 — Application is not accessible

Suppose Nginx is expected to be accessible on port 80.

Follow a layered troubleshooting approach.

```text
Is the server running?
        │
        ▼
Is Nginx running?
        │
        ▼
Is port 80 listening?
        │
        ▼
Does localhost access work?
        │
        ▼
Does private IP access work?
        │
        ▼
Are firewall rules correct?
        │
        ▼
Are AWS network rules correct?
```

Execute:

```bash
systemctl status nginx
```

```bash
sudo ss -lntp 'sport = :80'
```

```bash
curl -v http://127.0.0.1
```

```bash
sudo journalctl -u nginx -n 50 --no-pager
```

```bash
sudo nginx -t
```

```bash
ip route
```

```bash
sudo ufw status verbose
```

From an authorized remote server:

```bash
nc -vz -w 5 PRIVATE_IP 80
```

This helps isolate application, service, network and firewall problems.

---

## 80. Scenario 2 — Application receives Permission denied

Suppose Nginx cannot access:

```text
/opt/banking/index.html
```

Check which user runs the application:

```bash
ps -eo user,pid,comm | grep nginx
```

Check file ownership:

```bash
ls -l /opt/banking/index.html
```

Check directory permissions:

```bash
namei -l /opt/banking/index.html
```

Check ACL:

```bash
getfacl /opt/banking/index.html
```

Test using the actual service account, commonly `www-data` on Ubuntu:

```bash
sudo -u www-data cat /opt/banking/index.html
```

Check AppArmor or other security policy messages if ordinary permissions appear correct:

```bash
sudo journalctl -k | grep -i denied
```

Avoid fixing the problem by applying `chmod -R 777`.

Determine exactly which identity needs which permission.

---

## 81. Scenario 3 — Disk is full

Start with:

```bash
df -hT
```

Check inodes:

```bash
df -i
```

Find large directories:

```bash
sudo du -xhd1 / | sort -hr
```

Investigate logs:

```bash
sudo du -xhd1 /var/log | sort -hr
```

Check deleted but open files:

```bash
sudo lsof +L1
```

Check journal storage:

```bash
sudo journalctl --disk-usage
```

Check Docker storage:

```bash
docker system df
```

### Possible causes and solutions

| Cause | Appropriate response |
|---|---|
| Application logs growing | Configure approved log rotation and retention |
| Deleted but open log | Reopen log or gracefully restart affected service |
| Inode exhaustion | Identify and remove unnecessary small files |
| Unused container images | Perform controlled runtime cleanup |
| Database growth | Coordinate with DBA and expand storage if required |
| Filesystem too small | Expand underlying storage and filesystem |

In a banking environment, do not delete audit logs simply because storage utilization is high. Retention and compliance requirements must be respected.

---

## 82. Scenario 4 — Oracle Database connection failure

From the application server:

```bash
getent hosts database.internal
```

```bash
ip route get 172.31.10.20
```

```bash
nc -vz -w 5 172.31.10.20 1521
```

On the database server:

```bash
sudo ss -lntp 'sport = :1521'
```

```bash
docker ps -a
```

```bash
docker logs --tail 50 oracle-db
```

```bash
docker exec oracle-db lsnrctl status
```

Check resources:

```bash
free -h
df -h
df -i
iostat -xz 1 5
```

### Troubleshooting interpretation

| Observation | Likely investigation area |
|---|---|
| DNS resolution fails | DNS configuration |
| No network route | Linux or cloud routing |
| TCP connection times out | Firewall, routing or unavailable destination |
| Connection refused | Listener or service availability |
| TCP connection succeeds but login fails | Database authentication or service configuration |
| Login succeeds but SQL fails | Database permissions or SQL |
| Queries are slow | Locks, query plans, memory or storage performance |

This is how Linux administration and database administration work together.

---

## 83. Scenario 5 — Kubernetes worker node is NotReady

On the worker:

```bash
systemctl status kubelet
```

```bash
systemctl status containerd
```

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

```bash
sudo crictl ps -a
```

Native containerd alternative:

```bash
sudo ctr -n k8s.io tasks ls
```

Check resources:

```bash
free -h
df -h
df -i
```

Check network:

```bash
ip -br addr
ip route
```

Check kernel configuration:

```bash
lsmod | grep -E 'overlay|br_netfilter'
```

```bash
sysctl net.ipv4.ip_forward
```

Check API connectivity:

```bash
nc -vz -w 5 CONTROL_PLANE_IP 6443
```

From the control plane:

```bash
kubectl describe node WORKER_NAME
```

Possible causes include container runtime failure, kubelet failure, disk pressure, memory pressure, CNI problems, expired credentials and network connectivity issues.

---

# Part 9 — Linux Administration Command Cheat Sheet

## 84. Permissions and users

| Command | Purpose |
|---|---|
| `whoami` | Current effective username |
| `id` | UID, GID and group memberships |
| `getent passwd USER` | User account information |
| `useradd` | Creates user |
| `usermod` | Modifies user |
| `groupadd` | Creates group |
| `passwd` | Manages password |
| `chmod` | Changes permission bits |
| `chown` | Changes ownership |
| `chgrp` | Changes group |
| `umask` | Controls default permission masking |
| `getfacl` | Inspects ACL |
| `setfacl` | Modifies ACL |
| `namei -l` | Inspects path permissions |
| `sudo -l` | Inspects sudo authorization |
| `stat` | Detailed file metadata |
| `lsattr` | Filesystem attributes |
| `getcap` | File capabilities |

## 85. Networking

| Command | Purpose |
|---|---|
| `ip addr` | IP addresses |
| `ip link` | Network interfaces |
| `ip route` | Routing table |
| `ip route get IP` | Destination-specific route |
| `ip neigh` | Neighbour table |
| `hostname -I` | Local IP addresses |
| `ss -lntp` | Listening TCP sockets |
| `ss -antp` | TCP socket information |
| `ping` | ICMP connectivity testing |
| `nc -vz` | TCP port testing |
| `curl` | Application protocol testing |
| `dig` | DNS queries |
| `getent hosts` | System name resolution |
| `traceroute` | Network path diagnostics |
| `mtr` | Repeated path measurements |
| `tcpdump` | Packet capture |
| `iptables -L -nv` | Firewall inspection |
| `nft list ruleset` | nftables rules |
| `ufw status` | UFW configuration |
| `bridge link` | Bridge port information |
| `sysctl` | Kernel networking parameters |

## 86. Storage

| Command | Purpose |
|---|---|
| `lsblk` | Block device hierarchy |
| `lsblk -f` | Filesystem information |
| `blkid` | Filesystem identifiers |
| `df -h` | Filesystem capacity |
| `df -i` | Inode utilization |
| `du -sh` | Directory disk usage |
| `findmnt` | Mounted filesystems |
| `fdisk` | Partition management |
| `mkfs.ext4` | Creates ext4 filesystem |
| `mount` | Mounts filesystem |
| `umount` | Unmounts filesystem |
| `lsof +L1` | Deleted but open files |
| `fuser` | Processes using filesystems or files |
| `iostat` | Storage performance |
| `iotop` | Process I/O activity |
| `pvs` | LVM physical volumes |
| `vgs` | LVM volume groups |
| `lvs` | LVM logical volumes |
| `growpart` | Expands partition |
| `resize2fs` | Resizes ext filesystem |
| `xfs_growfs` | Expands XFS filesystem |

## 87. Processes and services

| Command | Purpose |
|---|---|
| `ps -ef` | Process listing |
| `top` | Resource monitoring |
| `htop` | Interactive process monitoring |
| `pgrep` | Finds processes |
| `pstree` | Process hierarchy |
| `kill` | Sends process signals |
| `free -h` | Memory information |
| `vmstat` | System performance statistics |
| `mpstat` | CPU statistics |
| `pidstat` | Per-process statistics |
| `systemctl` | Service management |
| `journalctl` | System journal |
| `dmesg` | Kernel ring buffer |
| `uptime` | Uptime and load averages |

---

# Part 10 — Recommended Practical Learning Sequence

For your SRE and DevOps training, Linux concepts should be taught progressively rather than as isolated commands.

| Lab | Topic | Practical outcome |
|---:|---|---|
| 1 | Linux architecture and filesystem | Navigate and inspect EC2 |
| 2 | File and directory management | Create application directory structure |
| 3 | Users and groups | Create development and support users |
| 4 | chmod, chown and chgrp | Implement restricted application access |
| 5 | Directory permissions | Troubleshoot traversal and deletion |
| 6 | Umask and special permissions | Create secure shared directories |
| 7 | ACL and sudo | Implement granular access control |
| 8 | Processes and services | Manage Nginx and inspect processes |
| 9 | CPU and memory | Investigate resource utilization |
| 10 | IP addressing and routing | Identify EC2 network interfaces |
| 11 | DNS, ports and connectivity | Diagnose network failures |
| 12 | Firewall | Restrict application and database access |
| 13 | Bridges and forwarding | Understand container networking |
| 14 | Storage fundamentals | Inspect disks and filesystems |
| 15 | EBS attachment | Partition, format and mount a volume |
| 16 | Inodes and disk usage | Diagnose storage exhaustion |
| 17 | LVM and volume expansion | Understand scalable Linux storage |
| 18 | Storage performance | Investigate I/O latency |
| 19 | Shell scripting | Automate health checks |
| 20 | Integrated troubleshooting | Resolve simulated production incidents |

---

# Part 11 — How everything connects in a real banking application

```text
                        CUSTOMER
                            │
                         HTTPS
                            │
                            ▼
                     LOAD BALANCER
                            │
                            ▼
                   LINUX APPLICATION SERVER
                   ┌─────────────────────┐
                   │ Nginx / Python      │
                   │                     │
                   │ Linux User          │
                   │ File Permissions    │
                   │ Processes           │
                   │ CPU and Memory      │
                   │ Network Sockets     │
                   │ Application Logs    │
                   └──────────┬──────────┘
                              │
                        TCP / TCPS
                              │
                              ▼
                   LINUX DATABASE SERVER
                   ┌─────────────────────┐
                   │ Oracle Listener     │
                   │ Oracle Instance     │
                   │ Database Users      │
                   │ Database Processes  │
                   │ Database Files      │
                   └──────────┬──────────┘
                              │
                              ▼
                         EBS STORAGE

               Prometheus + Grafana + Loki
                              │
                              ▼
                           SRE TEAM
```

Every Linux concept discussed above contributes to this architecture.

| Linux concept | Banking application responsibility |
|---|---|
| Users | Separate application and administrative identities |
| Permissions | Protect configuration, logs and credentials |
| Processes | Run application and database workloads |
| CPU | Execute application and database operations |
| Memory | Cache data and execute workloads |
| Networking | Enable application and database communication |
| Firewall | Restrict unauthorized connections |
| Filesystems | Organize and protect stored data |
| EBS | Provide persistent block storage |
| systemd | Manage application service lifecycle |
| Shell scripting | Automate operational tasks |
| Logging | Support incident investigation |
| Monitoring | Detect resource and availability problems |
| Namespaces | Isolate container resources |
| Cgroups | Control container resource consumption |

---

# Official learning resources

| Resource | Purpose |
|---|---|
| [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/?utm_source=chatgpt.com) | Ubuntu administration |
| [Linux Kernel Documentation](https://docs.kernel.org/?utm_source=chatgpt.com) | Linux kernel architecture |
| [Linux Manual Pages](https://man7.org/linux/man-pages/?utm_source=chatgpt.com) | Linux commands and system calls |
| [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/?utm_source=chatgpt.com) | File, permission and text utilities |
| [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/?utm_source=chatgpt.com) | Service and system management |
| [Netfilter Documentation](https://www.netfilter.org/?utm_source=chatgpt.com) | Linux firewall architecture |
| [AWS EBS Documentation](https://docs.aws.amazon.com/ebs/?utm_source=chatgpt.com) | Cloud block storage |
| [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/?utm_source=chatgpt.com) | Cloud networking |
| [Docker Documentation](https://docs.docker.com/?utm_source=chatgpt.com) | Container networking and storage |
| [Kubernetes Documentation](https://kubernetes.io/docs/?utm_source=chatgpt.com) | Container orchestration |

You can also access documentation directly from Linux:

```bash
man chmod
man chown
man umask
man acl
man sudoers
man ip
man ss
man tcpdump
man mount
man fstab
man lsblk
man df
man du
man lvm
man systemctl
man journalctl
```

**The fundamental skill of a Linux administrator or SRE is not remembering every command. It is understanding which operating system layer is responsible for a problem, selecting the appropriate diagnostic command, interpreting its output and making the smallest safe change necessary to resolve the issue.**

**Lab assumptions and limitations:** This guide uses Ubuntu 24.04, Bash, systemd, GNU utilities, AWS EC2 and primarily ext4 storage. Device names, IP addresses, command outputs and application paths are illustrative. The commands have not been executed on your actual EC2 instances. Storage formatting, partitioning, firewall modifications, recursive permission changes and service interruption exercises should only be performed on verified disposable training resources.
