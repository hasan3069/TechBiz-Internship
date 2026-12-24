# Task 04 — Linux Fundamentals Part 1

**Platform:** TryHackMe  
**Room:** [Linux Fundamentals (Pt1)](https://tryhackme.com/room/linuxfundamentalspart1)  
**Focus:** Linux basics, terminal commands, filesystem navigation, searching, and shell operators.

## 1. Introduction

Linux is an operating system family widely used in technology and cybersecurity. It powers web servers, phones and other small devices, vehicle systems, point-of-sale systems, and parts of critical infrastructure.

This room introduces Linux through an Ubuntu lab machine that runs in the browser. The learner starts the machine, opens its terminal, practises commands, and terminates the lab machine when finished.

## 2. Talking to Linux

The Linux terminal (command-line interface or CLI) allows a user to interact with the operating system by entering commands.

Two introductory commands are:

| Command | Purpose | Example |
|---|---|---|
| `whoami` | Displays the username of the current user. | `whoami` |
| `echo` | Prints the text supplied to it. | `echo "TryHackMe"` |

Quotation marks are useful when the text contains spaces. For example:

```bash
echo "Hello world"
```

Knowing the current username is important because the account determines which files and system actions the user is allowed to access. The up and down arrow keys can also be used to move through previously entered terminal commands.

## 3. Finding Your Way Around the Filesystem

The room introduces four basic commands for navigating and reading files:

| Command | Purpose | Example |
|---|---|---|
| `ls` | Lists files and directories in the current location. | `ls` |
| `cd` | Changes the current directory. | `cd /home/tryhackme` |
| `cat` | Displays the contents of a file. | `cat notes.txt` |
| `pwd` | Prints the full path of the current working directory. | `pwd` |

### Example workflow

```bash
pwd
ls
cd /home/tryhackme
ls
cat notes.txt
```

- Use `pwd` when you need to confirm your current location.
- Use `ls` to inspect what is available in that directory.
- Use `cd` to move to another directory.
- Use `cat` to read a text file.

Understanding directory navigation is important when investigating a Linux system, locating configuration files, or reviewing evidence during a security investigation.

## 4. Searching for Files and Text

Searching manually through large directories or log files can take a long time. Linux provides commands that make this work more efficient.

| Command | Purpose | Example |
|---|---|---|
| `find` | Searches for files and directories by specified criteria, such as a name. | `find -name "passwords.txt"` |
| `grep` | Searches file contents for matching text. | `grep "password123" passwords.txt` |

### Searching a web-server log

The room uses a file named `access.log` in the lab user's home directory. The exercise demonstrates searching the log for a string that begins with `THM`.

```bash
cd /home/tryhackme
grep "THM" access.log
```

This is a useful security skill because logs can contain hundreds or thousands of entries. Searching for a keyword, indicator, username, IP address, or error message can help an analyst narrow down relevant events.

## 5. Shell Operators

Shell operators let users control how commands run and where their output goes.

| Operator | Purpose | Example |
|---|---|---|
| `&` | Runs a command in the background so the terminal can be used for other work. | `long-running-command &` |
| `&&` | Runs the second command only after the first command finishes successfully. | `command1 && command2` |
| `>` | Redirects output to a file, replacing the file's existing contents. | `echo "hello" > welcome` |
| `>>` | Redirects output to the end of a file, preserving existing contents. | `echo "another line" >> welcome` |

### Output redirection example

```bash
echo "TryHackMe" > thm
cat thm
echo "Linux" >> thm
cat thm
```

The first redirection creates the file or overwrites its previous contents. The second redirection appends another line. This distinction is important because using `>` on an existing file can replace information, while `>>` adds information to the end.

## 6. Practical Cybersecurity Relevance

The commands covered in this room are foundational for cybersecurity work:

- **System identification:** `whoami` helps establish which account is being used.
- **System navigation:** `pwd`, `ls`, and `cd` help an analyst move through a Linux filesystem.
- **File review:** `cat` can display readable configuration files and text-based evidence.
- **Log analysis:** `grep` can quickly locate relevant strings in logs.
- **File discovery:** `find` helps locate files by name or other search criteria.
- **Command automation:** `&&`, `&`, `>`, and `>>` help combine commands, run background tasks, and save command output.

These are basic skills that support later Linux administration, incident response, and security investigation tasks.

## 7. Key Takeaways

1. Linux is widely used across servers, embedded devices, phones, and other systems.
2. The terminal is an important way to interact with Linux.
3. `whoami` identifies the current user, while `echo` prints text.
4. `ls`, `cd`, `cat`, and `pwd` provide basic filesystem navigation and file-reading functions.
5. `find` searches for files, while `grep` searches within file contents.
6. Shell operators control command execution and output redirection.
7. The difference between `>` and `>>` matters when preserving file contents.

## 8. Learning Outcome

This room provides a first practical introduction to using a Linux terminal. It builds the basic command-line knowledge needed to navigate a Linux machine, inspect files, search logs, and combine commands. These skills form a foundation for more advanced Linux and cybersecurity labs.

## Reference

- [TryHackMe — Linux Fundamentals (Pt1)](https://tryhackme.com/room/linuxfundamentalspart1)

---

**Documentation note:** This README summarizes the room's learning material. Machine-specific answers, flags, and completion status are not included because they depend on the individual learner's live lab session.
