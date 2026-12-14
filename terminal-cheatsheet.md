# Terminal Cheat Sheet

Mac (zsh), Linux / Kali (bash or zsh), and Windows (PowerShell) side by side.

Placeholders in `<angle brackets>` get replaced with your own values (leave the brackets out).

## Contents

- [Paths](#paths)
- [Navigation](#navigation)
- [Files and Folders](#files-and-folders)
- [Viewing Files](#viewing-files)
- [Searching](#searching)
- [Pipes and Redirection](#pipes-and-redirection)
- [Processes and Ports](#processes-and-ports)
- [Networking](#networking)
- [System Info](#system-info)
- [Package Managers](#package-managers)
- [Environment Variables and PATH](#environment-variables-and-path)
- [Shell Config and Aliases](#shell-config-and-aliases)
- [Permissions and Admin](#permissions-and-admin)
- [Archives](#archives)
- [Open Things from the Terminal](#open-things-from-the-terminal)
- [SSH](#ssh)
- [Java Setup](#java-setup)
- [Conda](#conda)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Getting Help](#getting-help)
- [Gotchas](#gotchas)

---

## Paths

| Symbol | Meaning |
|---|---|
| `~` | your home folder (works in PowerShell too) |
| `.` | current folder |
| `..` | parent folder |
| `/` | root of the drive (Mac/Linux) |
| `C:\` | root of the C drive (Windows) |

- Mac/Linux use `/`. Windows uses `\`, but PowerShell accepts `/` too.
- Quote paths with spaces: `cd "My Projects"`.
- Press `Tab` to autocomplete names.

---

## Navigation

| Task | Mac / Linux | PowerShell |
|---|---|---|
| Where am I | `pwd` | `pwd` |
| List files | `ls` | `ls` |
| List with details and hidden files | `ls -la` | `ls -Force` |
| Go into a folder | `cd <folder>` | `cd <folder>` |
| Go up one level | `cd ..` | `cd ..` |
| Go home | `cd ~` or `cd` | `cd ~` |
| Go to previous folder | `cd -` | `cd -` (PowerShell 7) |
| Clear screen | `clear` or `Ctrl+L` | `cls` |

---

## Files and Folders

| Task | Mac / Linux | PowerShell |
|---|---|---|
| Make folder | `mkdir <name>` | `mkdir <name>` |
| Make nested folders | `mkdir -p a/b/c` | `mkdir a\b\c` |
| Make empty file | `touch file.txt` | `New-Item file.txt` |
| Copy file | `cp <src> <dest>` | `Copy-Item <src> <dest>` |
| Copy folder | `cp -r <src> <dest>` | `Copy-Item <src> <dest> -Recurse` |
| Move or rename | `mv <old> <new>` | `Move-Item <old> <new>` |
| Delete file | `rm file.txt` | `Remove-Item file.txt` |
| Delete folder and contents | `rm -rf <folder>` | `Remove-Item <folder> -Recurse -Force` |
| Delete empty folder | `rmdir <folder>` | `Remove-Item <folder>` |

Deleting from the terminal skips the Trash / Recycle Bin. There's no undo.

---

## Viewing Files

| Task | Mac / Linux | PowerShell |
|---|---|---|
| Print whole file | `cat file.txt` | `cat file.txt` |
| Scroll through file | `less file.txt` (`q` to quit) | `Get-Content file.txt \| more` |
| First 20 lines | `head -n 20 file.txt` | `Get-Content file.txt -Head 20` |
| Last 20 lines | `tail -n 20 file.txt` | `Get-Content file.txt -Tail 20` |
| Watch a file as it grows (logs) | `tail -f log.txt` | `Get-Content log.txt -Wait -Tail 10` |
| Count lines | `wc -l file.txt` | `(Get-Content file.txt).Count` |
| Quick edit in terminal | `nano file.txt` | `notepad file.txt` |

nano: `Ctrl+O` then Enter to save, `Ctrl+X` to exit.

---

## Searching

| Task | Mac / Linux | PowerShell |
|---|---|---|
| Find text in a file | `grep "text" file.txt` | `Select-String "text" file.txt` |
| Find text in all files below here | `grep -rn "text" .` | `Get-ChildItem -Recurse -File \| Select-String "text"` |
| Case-insensitive | `grep -i "text" file.txt` | `Select-String` is case-insensitive by default |
| Find files by name | `find . -name "*.java"` | `Get-ChildItem -Recurse -Filter *.java` |
| Where is a command installed | `which java` | `Get-Command java` |
| Search command history | `Ctrl+R`, then type | `Ctrl+R`, then type |

---

## Pipes and Redirection

| Symbol | Meaning | Example |
|---|---|---|
| `\|` | send output to another command | `ls \| grep java` |
| `>` | write output to a file (overwrite) | `ls > files.txt` |
| `>>` | append output to a file | `echo "done" >> log.txt` |
| `2>&1` | include errors in the output | `javac Main.java > build.txt 2>&1` |
| `&&` | run next only if the first succeeds | `javac Main.java && java Main` |
| `;` | run next no matter what | `cd src; ls` |

Windows PowerShell 5.1 (the built-in one) doesn't support `&&`. Use `;`, or install PowerShell 7 (`winget install Microsoft.PowerShell`).

---

## Processes and Ports

| Task | Mac / Linux | PowerShell |
|---|---|---|
| List running processes | `ps aux` | `Get-Process` |
| Find a process | `ps aux \| grep java` | `Get-Process java` |
| Live resource view | `top` (`q` to quit) | `Ctrl+Shift+Esc` (Task Manager) |
| Stop by process ID | `kill <PID>` | `Stop-Process -Id <PID>` |
| Force stop | `kill -9 <PID>` | `Stop-Process -Id <PID> -Force` |
| Stop by name | `pkill java` | `Stop-Process -Name java` |
| What's using a port | `lsof -i :8080` | `netstat -ano \| findstr :8080` |
| Stop a running command | `Ctrl+C` | `Ctrl+C` |

"Port already in use" when starting a server: find the process on that port, then stop it by its process ID (PID).

---

## Networking

| Task | Mac | Linux | PowerShell |
|---|---|---|---|
| Your IP address | `ipconfig getifaddr en0` | `ip a` | `ipconfig` |
| Test a connection | `ping google.com` | `ping google.com` | `ping google.com` |
| Test a specific port | `nc -zv <host> 443` | `nc -zv <host> 443` | `Test-NetConnection <host> -Port 443` |
| Fetch a URL | `curl https://example.com` | `curl https://example.com` | `curl.exe https://example.com` |
| Download a file | `curl -O <url>` | `curl -O <url>` or `wget <url>` | `curl.exe -O <url>` |
| DNS lookup | `nslookup <domain>` | `nslookup <domain>` | `nslookup <domain>` |

Ping runs forever on Mac/Linux until `Ctrl+C`. Add `-c 4` to send four.

---

## System Info

| Task | Mac / Linux | PowerShell |
|---|---|---|
| OS version | `sw_vers` (Mac), `cat /etc/os-release` (Linux) | `winver` or `Get-ComputerInfo` |
| Disk space | `df -h` | `Get-PSDrive` |
| Folder size | `du -sh <folder>` | `(Get-ChildItem <folder> -Recurse \| Measure-Object Length -Sum).Sum` |
| Current user | `whoami` | `whoami` |
| Uptime | `uptime` | `(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime` |

---

## Package Managers

| Task | Mac (Homebrew) | Linux / Kali (apt) | Windows (winget) |
|---|---|---|---|
| Refresh package list | `brew update` | `sudo apt update` | (automatic) |
| Search | `brew search <name>` | `apt search <name>` | `winget search <name>` |
| Install | `brew install <name>` | `sudo apt install <name>` | `winget install <name>` |
| Upgrade everything | `brew upgrade` | `sudo apt full-upgrade` | `winget upgrade --all` |
| List installed | `brew list` | `apt list --installed` | `winget list` |
| Uninstall | `brew uninstall <name>` | `sudo apt remove <name>` | `winget uninstall <name>` |

Kali routine update: `sudo apt update && sudo apt full-upgrade -y`

---

## Environment Variables and PATH

| Task | Mac / Linux | PowerShell |
|---|---|---|
| Show one variable | `echo $HOME` | `$env:USERPROFILE` |
| Show PATH | `echo $PATH` | `$env:PATH` |
| Set for this session only | `export NAME=value` | `$env:NAME = "value"` |
| Set permanently | add the `export` line to `~/.zshrc` or `~/.bashrc` | `[Environment]::SetEnvironmentVariable("NAME", "value", "User")` |
| Add a folder to PATH permanently | `export PATH="$PATH:/new/folder"` in `~/.zshrc` | Settings > search "environment variables" > Path > Edit > New |

After changing permanent settings, open a new terminal window (or run `source ~/.zshrc` on Mac/Linux).

---

## Shell Config and Aliases

| | Mac | Linux / Kali | PowerShell |
|---|---|---|---|
| Config file | `~/.zshrc` | `~/.bashrc` (bash) or `~/.zshrc` (zsh, Kali default) | `$PROFILE` |
| Edit it | `nano ~/.zshrc` | `nano ~/.bashrc` | `notepad $PROFILE` |
| Reload it | `source ~/.zshrc` | `source ~/.bashrc` | `. $PROFILE` |

PowerShell profile doesn't exist yet? Create it first:

```powershell
New-Item -Path $PROFILE -ItemType File -Force
```

If PowerShell refuses to run the profile ("running scripts is disabled"):

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**Aliases** (shortcuts for long commands)

Mac / Linux, in the config file:

```bash
alias gst="git status"
alias gl="git log --oneline --graph --all"
alias ll="ls -la"
```

PowerShell, in `$PROFILE` (use a function when the command has arguments):

```powershell
function gst { git status }
function gl { git log --oneline --graph --all }
```

---

## Permissions and Admin

| Task | Mac / Linux | PowerShell |
|---|---|---|
| Run as admin | `sudo <command>` | Right-click Terminal > Run as administrator |
| Rerun last command as admin | `sudo !!` | (no equivalent) |
| Make a script runnable | `chmod +x script.sh` | (not needed) |
| Run a script in this folder | `./script.sh` | `.\script.ps1` |
| Change file owner | `sudo chown <user> <file>` | (use file Properties > Security) |

`chmod` numbers: `755` = owner can do everything, others read and run. `644` = owner read/write, others read only.

---

## Archives

| Task | Mac / Linux | PowerShell |
|---|---|---|
| Zip a folder | `zip -r out.zip <folder>` | `Compress-Archive <folder> out.zip` |
| Unzip | `unzip out.zip` | `Expand-Archive out.zip <dest>` |
| Make .tar.gz | `tar -czf out.tar.gz <folder>` | `tar -czf out.tar.gz <folder>` |
| Extract .tar.gz | `tar -xzf out.tar.gz` | `tar -xzf out.tar.gz` |

---

## Open Things from the Terminal

| Task | Mac | Linux | PowerShell |
|---|---|---|---|
| Open current folder in file browser | `open .` | `xdg-open .` | `explorer .` |
| Open a file in its default app | `open file.pdf` | `xdg-open file.pdf` | `start file.pdf` |
| Open folder in VS Code | `code .` | `code .` | `code .` |
| Copy file contents to clipboard | `pbcopy < file.txt` | `xclip -selection clipboard < file.txt` | `Get-Content file.txt \| Set-Clipboard` |
| Paste clipboard into a file | `pbpaste > file.txt` | `xclip -o -selection clipboard > file.txt` | `Get-Clipboard > file.txt` |

`code .` on Mac needs a one-time setup: in VS Code, `Cmd+Shift+P` > "Shell Command: Install 'code' command in PATH".

Show hidden files in Finder: `Cmd+Shift+.`

---

## SSH

Works the same on all three (OpenSSH is built into Windows 10 and 11).

```bash
ssh <user>@<host>                              # connect
ssh -p 2222 <user>@<host>                      # connect on a different port
scp file.txt <user>@<host>:/home/<user>/       # copy a file to the server
scp <user>@<host>:/path/file.txt .             # copy a file from the server
exit                                           # disconnect
```

Key setup is in the Git cheat sheet under Authentication.

---

## Java Setup

| Task | Mac | Linux | PowerShell |
|---|---|---|---|
| Java version in use | `java -version` | `java -version` | `java -version` |
| List installed JDKs | `/usr/libexec/java_home -V` | `update-alternatives --list java` | `Get-ChildItem "C:\Program Files\Java"` |
| Switch default JDK | set `JAVA_HOME` (below) | `sudo update-alternatives --config java` | set `JAVA_HOME` and PATH (below) |

Mac, add to `~/.zshrc`:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v <version>)
```

Windows, permanent `JAVA_HOME`:

```powershell
[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Java\jdk-<version>", "User")
```

Then add `%JAVA_HOME%\bin` to the user Path in the environment variables window, and open a new terminal.

---

## Conda

```bash
conda env list                                 # list environments
conda activate <env>                           # switch to an environment
conda deactivate                               # leave the current environment
conda config --set auto_activate_base false    # stop "(base)" from starting in every terminal
```

---

## Keyboard Shortcuts

| Shortcut | Action | Works in |
|---|---|---|
| `Tab` | autocomplete | all |
| `Up` / `Down` | previous / next command | all |
| `Ctrl+C` | stop the running command | all |
| `Ctrl+R` | search command history | all |
| `Ctrl+L` | clear screen | all |
| `Ctrl+A` / `Ctrl+E` | jump to start / end of line | Mac, Linux |
| `Home` / `End` | jump to start / end of line | PowerShell |
| `Ctrl+U` | delete from cursor to start of line | Mac, Linux |
| `Ctrl+W` | delete previous word | Mac, Linux |
| `Ctrl+Backspace` | delete previous word | PowerShell |
| `Option+Left/Right` | jump by word | Mac |
| `Ctrl+Left/Right` | jump by word | Linux, PowerShell |
| `!!` | repeat last command | Mac, Linux |
| `Ctrl+D` | exit the terminal or SSH session | Mac, Linux |

---

## Getting Help

| Task | Mac / Linux | PowerShell |
|---|---|---|
| Manual for a command | `man ls` (`q` to quit) | `Get-Help Get-ChildItem` |
| Short help | `ls --help` (Linux) | `Get-Help Get-ChildItem -Examples` |
| Find a command by keyword | `apropos copy` | `Get-Command *copy*` |
| What a PowerShell alias really runs | | `Get-Alias ls` |

---

## Gotchas

- Mac and Windows treat `File.java` and `file.java` as the same name. Linux treats them as different files. Git on Mac can miss a rename that only changes capitalization, so use `git mv Old.java New.java`.
- In Windows PowerShell 5.1, `curl` is an alias for `Invoke-WebRequest` and doesn't accept curl options. Type `curl.exe` for the real one.
- `ls`, `cat`, `rm`, and `cp` work in PowerShell as aliases, but their options don't. `rm -rf` fails, so use `Remove-Item -Recurse -Force`.
- Windows line endings (CRLF) can break shell scripts copied from Windows to Linux ("bad interpreter" errors). Set `core.autocrlf` in Git (see Git cheat sheet).
- `.DS_Store` (Mac) and `Thumbs.db` (Windows) are hidden system files. Keep them out of Git with `.gitignore`.
- Changes to PATH or config files don't affect terminals that are already open.
