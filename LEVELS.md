# OverTheWire Bandit – Level-wise Learning Report

This document records my practical learning journey through the OverTheWire Bandit wargame. It focuses on the commands, Linux concepts, problem-solving approaches, and lessons learned at each level.

Passwords and sensitive challenge answers are intentionally excluded.

---

## Level 0 → 1: Introduction to SSH and Linux Terminal

### 1. Challenge Objective
Connect to the Bandit server using SSH and retrieve the information required to progress to the next level.

### 2. Approach
- Connected to the remote Bandit machine using SSH.
- Used the provided hostname, username, and port.
- Explored the remote Linux environment using basic terminal commands.
- Located and read the relevant file.

### 3. Commands and Concepts

| Command | Purpose |
|---|---|
| `ssh` | Establishes a secure remote connection |
| `pwd` | Displays the current working directory |
| `ls` | Lists files and directories |
| `cat` | Displays file contents |

**SSH connection syntax:**

`ssh -p 2220 username@hostname`

- `ssh`: Secure Shell client
- `-p`: Specifies the port
- `2220`: Bandit server's SSH port
- `username@hostname`: Remote account and server

### 4. Key Concepts Learned

- What SSH is and why it is used.
- How to connect to a remote Linux machine.
- What a terminal and shell are.
- How to navigate and inspect a basic Linux environment.
- Difference between a local machine and a remote server.

### 5. Key Takeaways

This level introduced me to remote access through SSH and basic Linux terminal interaction. It established the foundation for using command-line tools to investigate files and solve subsequent challenges.

**Status:** Completed

---

## Level 1 → 2: Handling Filenames Beginning with a Hyphen

### 1. Challenge Objective
Read the contents of a file whose filename consists of a single hyphen (`-`).

### 2. Approach
- Inspected the contents of the home directory.
- Identified the unusual filename `-`.
- Investigated why a normal `cat` command did not behave as expected.
- Learned how to reference filenames that begin with special characters.

### 3. Commands and Concepts

| Command | Purpose |
|---|---|
| `ls` | Lists files and directories |
| `cat ./-` | Reads a file named `-` using its relative path |
| `cat -- -` | Uses `--` to indicate that subsequent arguments are not command options |

### 4. Key Concepts Learned

**Why is `-` unusual?**

Many Linux commands interpret arguments beginning with `-` as options or flags.

For example, `cat -` has a special meaning: it reads from standard input rather than treating `-` as an ordinary filename.

**Two ways to handle this:**

- `./-` explicitly identifies the file in the current directory.
- `--` tells the command that option processing has ended.

### 5. Challenges Faced
Initially, the filename looked like a command option rather than a normal file. Understanding how Linux interprets command-line arguments helped resolve the issue.

### 6. Key Takeaways
Linux filenames can contain special characters that create ambiguity when passed to commands. Understanding relative paths and the `--` option helps safely reference such files.

**Status:** Completed
