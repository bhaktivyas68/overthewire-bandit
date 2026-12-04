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
