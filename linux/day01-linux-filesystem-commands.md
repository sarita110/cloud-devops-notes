# Day 01 — Linux Filesystem and Core Commands

## What is Linux?

- Open-source operating system kernel created by Linus Torvalds in 1991
- Powers ~96% of web servers, all AWS EC2 instances, Docker containers, CI/CD runners
- As a DevOps engineer, almost everything you do runs inside Linux

## The Linux Filesystem Tree

Everything hangs off a single root `/`

| Directory  | Purpose                              |
| ---------- | ------------------------------------ |
| `/bin`     | Essential user binaries (ls, cp, mv) |
| `/etc`     | System-wide config files             |
| `/home`    | User home directories                |
| `/var/log` | Application and system logs          |
| `/tmp`     | Temporary files, cleared on reboot   |
| `/usr/bin` | Most installed programs              |
| `/proc`    | Running processes exposed as files   |
| `/dev`     | Device files                         |
| `/root`    | Home directory of the root user      |
| `/opt`     | Optional third-party software        |

Key principle: **everything in Linux is a file** — keyboards, network sockets, processes

## Navigation Commands

| Command   | What it does                                    |
| --------- | ----------------------------------------------- |
| `pwd`     | Print current directory path                    |
| `ls`      | List files in current directory                 |
| `ls -la`  | List ALL files including hidden, in long format |
| `cd /etc` | Change to /etc directory                        |
| `cd ~`    | Go to home directory                            |
| `cd ..`   | Go up one level                                 |
| `cd -`    | Go back to previous directory                   |

### Flags used

- `-l` : long format — shows permissions, owner, size, date
- `-a` : all — includes hidden files (files starting with `.`)

## File Operations

| Command                | What it does                                  |
| ---------------------- | --------------------------------------------- |
| `touch notes.txt`      | Create empty file                             |
| `mkdir projects`       | Create directory                              |
| `mkdir -p a/b/c`       | Create nested directories, no error if exists |
| `cp file.txt copy.txt` | Copy a file                                   |
| `mv file.txt new.txt`  | Move or rename a file                         |
| `rm file.txt`          | Delete file permanently (no undo)             |
| `rm -rf folder/`       | Delete folder and all contents forcefully     |

### Flags used

- `-p` in mkdir : creates all missing parent folders in the path
- `-r` in rm : recursive — applies to folder and all its contents
- `-f` in rm : force — no confirmation prompts

## Reading Files

| Command                   | What it does                 |
| ------------------------- | ---------------------------- |
| `cat file.txt`            | Print entire file            |
| `less file.txt`           | Paginated view (q to quit)   |
| `head -n 20 file.txt`     | First 20 lines               |
| `tail -n 20 file.txt`     | Last 20 lines                |
| `tail -f /var/log/syslog` | Follow log file in real time |

### Flags used

- `-n` : number of lines to show
- `-f` : follow — keeps file open and prints new lines as they arrive

## Searching

| Command                       | What it does                              |
| ----------------------------- | ----------------------------------------- |
| `grep "error" app.log`        | Find lines containing "error"             |
| `grep -r "TODO" ./src/`       | Search recursively in a directory         |
| `grep -i "error" app.log`     | Case-insensitive search                   |
| `find /etc -name "*.conf"`    | Find all .conf files in /etc              |
| `find . -type f -name "*.js"` | Find all .js files from current directory |

### Flags used

- `-r` in grep : recursive — searches all files in a directory tree
- `-i` in grep : ignore case
- `-name` in find : match by filename pattern (`*` means anything)
- `-type f` in find : files only
- `-type d` in find : directories only

## System Info Commands

| Command    | What it does          |
| ---------- | --------------------- |
| `whoami`   | Current username      |
| `hostname` | Machine name          |
| `uname -a` | Kernel and OS details |
| `df -h`    | Disk space usage      |
| `free -h`  | RAM usage             |
| `top`      | Live process monitor  |
| `ps aux`   | All running processes |

### Flags used

- `-h` : human-readable — shows MB/GB instead of raw bytes
- `-a` in uname : all info

## File Permissions

Every file has three groups: **owner (u)**, **group (g)**, **others (o)**

Each group gets three bits: **r** (read=4), **w** (write=2), **x** (execute=1)

| Number | Meaning                    |
| ------ | -------------------------- |
| 7      | rwx — read, write, execute |
| 6      | rw- — read and write       |
| 5      | r-x — read and execute     |
| 4      | r-- — read only            |

### chmod — Change Mode

Sets who can do what with a file or directory

```bash
chmod 755 script.sh    # owner=rwx, group=r-x, others=r-x
chmod 644 config.txt   # owner=rw-, group=r--, others=r--
chmod +x deploy.sh     # add execute permission for everyone
```

### chown — Change Owner

Changes which user and group owns a file

```bash
chown alice:devops file.txt     # owner=alice, group=devops
chown -R alice:devops /var/www/ # apply recursively to folder
```

### Flags used

- `-R` in chown : recursive — applies to folder and all its contents

## Redirection and Pipes

### stdin / stdout / stderr

- `stdin (0)` : input channel — where programs read from
- `stdout (1)` : output channel — where normal output goes
- `stderr (2)` : error channel — where error messages go

### Redirection

| Symbol | What it does                               |
| ------ | ------------------------------------------ |
| `>`    | Send stdout to file (overwrites)           |
| `>>`   | Send stdout to file (appends to end)       |
| `2>`   | Send stderr to file                        |
| `2>&1` | Merge stderr into wherever stdout is going |

### Pipe

`|` sends the stdout of the left command as stdin to the right command

```bash
cat access.log | grep "404" | wc -l
# cat outputs every line → grep keeps only 404 lines → wc -l counts them
```

## Environment Variables

Key-value pairs that programs read at runtime

```bash
export NAME="Alice"   # set a variable
echo $NAME            # read it — prints Alice
echo $PATH            # where bash looks for programs
```

## Shell Shortcuts

| Shortcut  | What it does                            |
| --------- | --------------------------------------- |
| `Ctrl+C`  | Kill current running command            |
| `Ctrl+R`  | Search command history                  |
| `!!`      | Re-run last command                     |
| `history` | Show the commands history (default 500) |

## Real-World Connections

- Logs live in `/var/log/` — you tail these when debugging production
- Config files live in `/etc/` — nginx, ssh, cron all configured here
- `tail -f` is used constantly to watch live app logs during deployments
- `chmod 600` on SSH keys is required — SSH refuses keys that are too permissive
- Pipes let you chain tools: filter logs, count errors, process output in one line
