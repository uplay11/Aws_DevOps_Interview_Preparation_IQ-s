# Linux Basic Commands

## 1. Basic Linux Commands

| Command | Description |
|---|---|
| `ls` | List files and directories |
| `pwd` | Print working directory |
| `cd` | Change directory |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `cat` | Display file contents |
| `less` | View files page by page |
| `tail` | View the last lines of a file |
| `grep` | Search text inside files |
| `chmod` | Change file permissions |
| `systemctl` | Manage system services |

## 2. Check Running Processes

```bash
ps aux
top
htop
```

- `ps` – Snapshot of running processes.
- `top` – Real-time process monitoring.
- `htop` – Interactive process monitoring.

## 3. Check Disk Usage

```bash
df -h
du -sh
```

- `df -h` – Shows disk usage by filesystem.
- `du -sh` – Shows the total size of the current directory.

## 4. Search for a String Inside Files

```bash
grep "keyword" filename
grep -r "keyword" /path
```

- `grep` – Search for a specific keyword in a file.
- `grep -r` – Search recursively inside directories.

## 5. Find Top 10 Largest Files in a Directory

```bash
du -ah /path | sort -rh | head -n 10
```

- `du -ah` – Displays file and directory sizes.
- `sort -rh` – Sorts sizes in descending order.
- `head -n 10` – Displays the top 10 entries.

## 6. Check System Resource Usage (CPU & Memory)

```bash
free -m
vmstat
sar
top
```

- `free -m` – Displays memory usage in MB.
- `vmstat` – Reports memory, CPU and system statistics.
- `sar` – Collects and displays system activity reports.
- `top` – Monitors CPU and memory usage in real time.

## 7. Check Open Ports

```bash
netstat -tuln
ss -tuln
lsof -i
```

- `netstat -tuln` – Displays listening TCP/UDP ports.
- `ss -tuln` – Displays listening sockets and ports.
- `lsof -i` – Shows processes using network connections.

**Note:** `netstat` may require the `net-tools` package. `ss` is generally available by default on Ubuntu.

ps -ef                     # Shows all running processes in full detail

ps -ef | grep nginx        # Finds a specific process (e.g., nginx)

pgrep nginx                # Displays process ID(s) for nginx

top                        # Live view of running processes (CPU, memory usage)

htop                       # Interactive version of top (easier to read/manage)

sudo systemctl status nginx # Checks if a service like nginx is active or stopped

pidof nginx                # Shows the PID of a running service

kill <PID>                 # Gracefully stops a process by its PID

kill -9 <PID>              # Forcefully kills a process (use with caution)
