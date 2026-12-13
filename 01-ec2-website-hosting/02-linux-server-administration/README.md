# Project 2: Linux Server Administration and Management

## Project Overview

This project focused on practical Linux server administration using Ubuntu on an AWS EC2 instance.

The objective was to learn how to manage users, groups, file permissions, directories, software packages, system processes, services, and system logs.

## Technologies and Tools Used

- Ubuntu Linux 24.04 LTS
- AWS EC2
- Linux Command Line
- Bash
- APT Package Manager
- systemd
- journalctl

## Tasks Performed

### 1. User Management
- Created a Linux user named `developer`.
- Verified the user's UID and home directory.
- Practised managing Linux users.

### 2. Group Management
- Created a group named `developers`.
- Added the developer user to the group.
- Verified group membership.

### 3. File and Directory Permissions
- Created a shared directory at `/opt/dev-project`.
- Changed directory ownership to `developer:developers`.
- Configured permissions using `chmod`.
- Applied the setgid permission (2775) to ensure new files inherit the directory's group ownership.

### 4. Package Management
- Updated Ubuntu package repositories using `apt update`.
- Installed the `tree` utility.
- Practised managing Linux software packages.

### 5. Process Management
Used commands such as:

```bash
ps aux
top
```

to inspect running processes and monitor system activity.

### 6. Service Management
Practised managing the Nginx web server using:

```bash
sudo systemctl status nginx
sudo systemctl restart nginx
sudo systemctl stop nginx
sudo systemctl start nginx
```

### 7. System Resource Monitoring
Used:

```bash
df -h
free -h
```

to inspect disk space and memory usage.

### 8. Log Management and Troubleshooting
Used:

```bash
sudo systemctl --failed
journalctl -p err -n 10
```

to inspect failed services and system error logs.

Investigated a kernel SMBus warning and learned how to distinguish virtual hardware warnings from critical server problems.

## Skills Demonstrated

- Linux user and group administration.
- File ownership and permission management.
- Shared directory configuration.
- Linux package management.
- Process monitoring.
- Systemd service management.
- Disk and memory monitoring.
- Log analysis and basic troubleshooting.

## Key Learning Outcomes

This project provided practical experience administering a Linux server and understanding the responsibilities of a system administrator in a cloud environment.

These skills are important for managing AWS EC2 instances and supporting cloud infrastructure.

## Project Status

Completed.
