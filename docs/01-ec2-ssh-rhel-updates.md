# Lab 01 — AWS EC2 Deployment, SSH Access, and RHEL Updates

## Objective

Deploy a Red Hat Enterprise Linux 10 instance in AWS EC2, connect securely with SSH key authentication, troubleshoot a Windows private-key permission issue, and update the operating system with DNF.

## Environment

- Cloud platform: AWS EC2
- Operating system: Red Hat Enterprise Linux 10
- Remote access: SSH
- Local client: Windows PowerShell
- Package manager: DNF

> Sensitive values such as public IP addresses, instance IDs, account information, and private keys are intentionally omitted.

## Tasks Completed

### 1. Deployed a RHEL EC2 Instance

Created a RHEL 10 EC2 instance and configured an EC2 key pair for SSH authentication.

### 2. Connected with SSH

The SSH connection initially failed because Windows could not read the private key:

```text
Load key "rhel-lab-key.pem": Permission denied
```

I verified the Windows account and corrected the ACL on the PEM file so that my account had read access while inherited permissions were removed.

Example workflow:

```powershell
whoami
$key = "$HOME\Desktop\rhel-lab-key.pem"
icacls $key /reset
icacls $key /inheritance:r
icacls $key /grant:r "$($env:USERDOMAIN)\$($env:USERNAME):(R)"
icacls $key
```

I then connected with:

```powershell
ssh -i "$HOME\Desktop\rhel-lab-key.pem" ec2-user@<PUBLIC-IP>
```

### 3. Verified the RHEL System

```bash
whoami
hostname
cat /etc/redhat-release
uname -r
ip addr
df -h
free -h
```

### 4. Updated RHEL Packages

```bash
sudo dnf check-update
sudo dnf upgrade -y
```

The instance retrieved packages through the AWS Red Hat Update Infrastructure (RHUI) repositories.

### 5. Rebooted and Verified the Kernel

```bash
sudo reboot
```

After reconnecting:

```bash
uname -r
cat /etc/redhat-release
sudo dnf check-update
```

## Troubleshooting Lesson

A `Permission denied (publickey)` message does not always mean the AWS key pair is incorrect. In this lab, the SSH client first failed to load the local PEM file because of its Windows ACL. Checking the error immediately before the server authentication failure helped isolate the problem to the local private-key permissions.

## Skills Practiced

- AWS EC2 provisioning
- RHEL administration
- SSH public-key authentication
- Windows ACL troubleshooting with `icacls`
- DNF package management
- Linux system information commands
- Basic infrastructure troubleshooting

## Next Lab

Users, groups, ownership, and Linux file permissions.
