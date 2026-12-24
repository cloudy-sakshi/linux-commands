# Linux Commands – DevOps Learning

## 1. Basic Linux Commands

| Command | Use |
|---|---|
| `pwd` | Show current directory |
| `ls` | List files and directories |
| `ls -l` | Detailed file listing |
| `ls -a` | Show hidden files |
| `cd` | Change directory |
| `clear` | Clear terminal |
| `whoami` | Show current user |
| `date` | Display date and time |

## 2. File and Directory Management

| Command | Use |
|---|---|
| `mkdir test` | Create directory |
| `touch file.txt` | Create file |
| `cat file.txt` | Display file content |
| `cp file.txt backup.txt` | Copy file |
| `mv file.txt new.txt` | Rename or move file |
| `rm file.txt` | Delete file |
| `rmdir test` | Remove empty directory |

## 3. User Management

- `whoami` – Current user
- `id` – User ID and group ID
- `sudo adduser sakshi` – Create user
- `sudo passwd sakshi` – Set password
- `groups` – Display groups

## 4. Permissions

- `chmod` – Change permissions
- `chown` – Change file ownership
- `ls -l` – Check permissions

Example:
`chmod 755 script.sh`

## 5. Process Management

- `ps` – Show processes
- `top` – Monitor processes
- `kill` – Stop process
- `free -h` – Check memory
- `df -h` – Check disk space
- `uptime` – System running time

## 6. Networking Commands

- `ip addr` – Show IP address
- `ping google.com` – Test connectivity
- `hostname` – Show hostname
- `curl` – Transfer data from URL
- `ss -tulnp` – Show listening ports

## 7. Package Management (Ubuntu)

- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt install nginx`
- `sudo apt remove nginx`

## 8. Service Management

- `systemctl status nginx`
- `sudo systemctl start nginx`
- `sudo systemctl stop nginx`
- `sudo systemctl restart nginx`
- `sudo systemctl enable nginx`

**Learning Goal:** Practicing Linux commands for Cloud Computing and DevOps.
