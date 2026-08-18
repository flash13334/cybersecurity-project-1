# Day 2 — SSH & Linux Log Analysis

## Objective

The objective of Day 2 was to configure the OpenSSH service on Ubuntu and learn how to monitor and investigate SSH-related system and authentication logs.

## Environment

- Operating System: Ubuntu 26.04 LTS
- Shell: Bash
- SSH Server: OpenSSH
- SSH Port: 22

## Tasks Completed

- Installed the OpenSSH server
- Started the SSH service
- Verified that SSH was running
- Enabled SSH to start automatically at boot
- Checked the SSH configuration for syntax errors
- Checked SSH service logs
- Examined Linux authentication logs
- Established a local SSH connection using `ssh localhost`
- Verified the successful SSH authentication in the logs
- Properly closed the SSH session

## Commands Used

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl status ssh
sudo systemctl enable ssh
sudo systemctl is-enabled ssh
sudo sshd -t
sudo journalctl -u ssh --no-pager -n 20
sudo journalctl _SYSTEMD_UNIT=ssh.service --no-pager
sudo tail -n 20 /var/log/auth.log
ssh localhost
sudo grep "sshd" /var/log/auth.log | tail -n 10


## Key Findings

- The OpenSSH server was successfully installed.
- SSH was running and listening on port 22.
- SSH was enabled to start automatically at boot.
- A local SSH connection was successfully established using `ssh localhost`.
- The authentication log recorded a successful SSH login.





