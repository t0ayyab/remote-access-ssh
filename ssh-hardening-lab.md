# SSH Hardening Lab

**Date:** 2026-06-13
**Project:** 11 – Remote Access and SSH
**Certification Objective:** CompTIA A+ 220-1202 1.6 / Linux+ XK0-006 2.2

---

## Project Overview

This project focused on remote access using SSH. I generated an SSH key pair, configured the SSH server, changed the default SSH port, disabled root login, disabled password authentication, and tested key-based login.

SSH is important in cybersecurity because it is commonly used to securely manage Linux servers remotely. If SSH is not configured properly, attackers can try password attacks, brute-force login attempts, or root login attacks.

---

## What is SSH?

SSH stands for Secure Shell. It is a secure protocol used to remotely access and manage systems over a network.

Common SSH uses:

* Remote Linux server administration
* Secure file transfer
* Managing cloud servers
* Secure command-line access
* Cybersecurity labs and CTF machines

---

## SSH Key Pair Generated

I generated an ED25519 SSH key pair using:

```bash
ssh-keygen -t ed25519 -C "tayyab-project11"
```

Files created:

| File             | Purpose     |
| ---------------- | ----------- |
| `id_ed25519`     | Private key |
| `id_ed25519.pub` | Public key  |

Important security note:

```text
The private key must never be shared or uploaded publicly.
Only the public key is safe to share.
```

---

## Public Key Installed

The public key was added to the authorized keys file:

```bash
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

This allows the user to log in through SSH using the private key.

---

## SSH Server Installed

The OpenSSH server was installed and started using:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
```

The SSH service was checked using:

```bash
sudo systemctl status ssh
```

---

## SSH Hardening Configuration

A new SSH hardening configuration file was created:

```bash
sudo nano /etc/ssh/sshd_config.d/99-project11-hardening.conf
```

The following settings were added:

```text
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
```

---

## Explanation of SSH Hardening Settings

| Setting                           | Meaning                                        |
| --------------------------------- | ---------------------------------------------- |
| `Port 2222`                       | Changes SSH from default port 22 to port 2222  |
| `PermitRootLogin no`              | Blocks direct root login                       |
| `PasswordAuthentication no`       | Disables password login                        |
| `PubkeyAuthentication yes`        | Allows SSH key login                           |
| `KbdInteractiveAuthentication no` | Disables keyboard-interactive password prompts |

---

## Problem Faced During Lab

At first, SSH connection to port 2222 failed with:

```text
Connection refused
```

The reason was that SSH was still listening on the default port 22.

The listening ports were checked using:

```bash
sudo ss -tulnp | grep ssh
```

The fix was to disable the SSH socket and restart SSH:

```bash
sudo systemctl disable --now ssh.socket
sudo systemctl restart ssh
```

After this, SSH started listening on port 2222.

---

## Configuration Verification

The final SSH configuration was verified using:

```bash
sudo sshd -T | grep -E "port|permitrootlogin|passwordauthentication|pubkeyauthentication"
```

Result:

```text
port 2222
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
gatewayports no
```

This proves that SSH hardening settings were applied successfully.

---

## SSH Login Test

SSH login was tested using:

```bash
ssh -i ~/.ssh/id_ed25519 -p 2222 tayyab@127.0.0.1
```

The login was successful and showed:

```text
Welcome to Ubuntu 26.04 LTS
Last login from 127.0.0.1
```

Inside the SSH session, these commands were tested:

```bash
whoami
hostname
exit
```

Result:

```text
tayyab
Tayyabs-OMEN
Connection to 127.0.0.1 closed.
```

---

## Security Improvements Made

| Security Improvement        | Why It Matters                        |
| --------------------------- | ------------------------------------- |
| Changed SSH port            | Reduces default port scanning noise   |
| Disabled root login         | Prevents direct root access           |
| Disabled password login     | Prevents password brute-force attacks |
| Enabled key authentication  | More secure than password login       |
| Set correct key permissions | Prevents insecure key usage           |

---

## What I Learned

In this project, I learned how SSH remote access works and how to harden an SSH server. I generated SSH keys, installed and configured OpenSSH server, changed the SSH port, disabled risky login methods, and successfully connected using key-based authentication.

This was a real hands-on system administration and cybersecurity task because SSH hardening is commonly used on real Linux servers.
