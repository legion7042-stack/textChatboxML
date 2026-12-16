# Windows Remote Development & Tailscale Setup Guide

**Project:** textChatboxML  
**Version:** v0.9  
**Last updated:** 2026-12-16  
**Status:** Work in Progress

---

## 1. Introduction

### 1.1 Overview & Objectives

This guide establishes a secure remote development and device management environment using Tailscale, OpenSSH and Visual Studio Code. It covers the complete configuration process from a newly installed Windows device to an integrated remote computing network.

The implementation follows the sequence below:

```text
System & Hardware Inspection
            |
Development Environment Setup
            |
GitHub Repository Configuration
            |
Tailscale Network Integration
            |
OpenSSH Server Configuration
            |
SSH Public-key Authentication
            |
SSH Agent & Host Configuration
            |
Firewall & Access Control
            |
Unattended Access & Recovery
            |
RDP / SFTP / VS Code Remote SSH
            |
Subnet Routing & Exit Node
            |
Mobile Device Integration
            |
Final Acceptance Testing
```

The completed infrastructure will support secure remote access, distributed computing, remote development, file transfer, unattended device management and authorised network resource sharing.

### 1.2 System Requirements

| Component | Requirement |
|---|---|
| Operating System | **Windows 11 Home or Pro** |
| Permissions | **Windows administrator access** |
| Network | Active internet connection |
| Tailscale | **Authorised access to the target Tailnet** |
| Terminal | Windows PowerShell |
| Development Tools | Python, Git and VS Code |
| Remote Device | At least one available device for connection testing |

**Windows Home supports OpenSSH Server but cannot host native Windows Remote Desktop (RDP) sessions.**

The following example device information is used throughout this guide. Replace these values with the actual device configuration.

| Device | Username | Tailscale IPv4 |
|---|---|---|
| Dev-Laptop | developer | 100.64.0.10 |
| ML-Server | serveruser | 100.64.0.20 |

---

## 2. System & Hardware Inspection

### 2.1 Device Identity

Open PowerShell and identify the device hostname, current user and user directory.

```powershell
hostname
whoami
$env:USERPROFILE
```

Inspect the operating system and device model.

```powershell
Get-ComputerInfo |
    Select-Object WindowsProductName,
                  WindowsVersion,
                  OsBuildNumber,
                  CsManufacturer,
                  CsModel
```

### 2.2 Hardware Information

Inspect the processor:

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name,
                  NumberOfCores,
                  NumberOfLogicalProcessors
```

Inspect installed memory:

```powershell
Get-CimInstance Win32_PhysicalMemory |
    Select-Object Manufacturer, Capacity, Speed
```

Inspect graphics adapters:

```powershell
Get-CimInstance Win32_VideoController |
    Select-Object Name, DriverVersion
```

Inspect storage devices and network adapters:

```powershell
Get-PhysicalDisk
Get-NetAdapter
```

For devices equipped with an NVIDIA GPU:

```powershell
nvidia-smi
```

### 2.3 Driver Configuration

- Install available Windows updates.
- Install manufacturer-provided hardware drivers.
- For Lenovo devices, use Lenovo Vantage where applicable.
- Restart the device and repeat the hardware inspection.

**Ensure that the correct graphics drivers are installed rather than relying on Microsoft Basic Display Adapter.**

---

## 3. Development Environment Setup

### 3.1 Python

Download and install Python:

https://www.python.org/downloads/

**Ensure Python is added to PATH during installation.**

Verify the installation in a new PowerShell session:

```powershell
python --version
where.exe python
python -m pip --version
```

### 3.2 Git

Download and install Git for Windows:

https://git-scm.com/download/win

Verify the installation:

```powershell
git --version
```

Configure the Git commit identity:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Verify the configuration:

```powershell
git config --global --list
```

### 3.3 Visual Studio Code

Download and install Visual Studio Code:

https://code.visualstudio.com/

Install the Python extension and sign in to GitHub if required.

Verify the command-line installation:

```powershell
code --version
```

---

## 4. GitHub Repository Configuration

### 4.1 Local Project Directory

Create a dedicated project directory:

```powershell
New-Item -ItemType Directory `
    -Path "$env:USERPROFILE\Projects" -Force

Set-Location "$env:USERPROFILE\Projects"
```

### 4.2 Repository Cloning

Clone the required repository:

```powershell
git clone https://github.com/OWNER/REPOSITORY.git
cd REPOSITORY
```

Verify the repository configuration:

```powershell
git status
git remote -v
```

Synchronise the local repository:

```powershell
git pull origin main
```

Replace `main` if the repository uses a different branch.

### 4.3 Python Virtual Environment

Create a project-specific virtual environment:

```powershell
python -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell prevents script execution, apply a temporary execution policy to the current session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Verify the active interpreter:

```powershell
Get-Command python
```

Deactivate the environment when required:

```powershell
deactivate
```

Alternatively, execute Python directly without activation:

```powershell
.\.venv\Scripts\python.exe main.py
```

### 4.4 Git Ignore Configuration

Create or update `.gitignore` in the repository root:

```gitignore
.venv/
__pycache__/
*.pyc
.env
```

**Never commit private SSH keys, credentials, access tokens or sensitive environment files to GitHub.**

### 4.5 Project Execution

Run the project and confirm that it operates correctly:

```powershell
python main.py
```

---

## 5. Tailscale Network Integration

### 5.1 Installation & Authentication

Download and install Tailscale:

https://tailscale.com/download/windows

1. Launch the Tailscale client.
2. Authenticate using an authorised account.
3. Join the intended Tailnet.
4. Complete device approval if required.

**New users must receive appropriate Tailnet permissions. Do not share administrator account credentials.**

### 5.2 Service & Network Verification

Verify that the Tailscale service is running:

```powershell
Get-Service Tailscale
```

List available Tailnet devices:

```powershell
tailscale status
```

Retrieve the local Tailscale IPv4 address:

```powershell
tailscale ip -4
```

Example:

```text
100.64.0.10    dev-laptop    windows
100.64.0.20    ml-server     windows
```

### 5.3 Connectivity Testing

Test the connection to a remote device:

```powershell
tailscale ping 100.64.0.20
```

Example relay connection:

```text
pong from ml-server via DERP(lhr) in 28ms
```

Example direct connection:

```text
pong from ml-server via 192.168.1.20:41641 in 5ms
```

Both direct and DERP-relayed connections are acceptable for initial SSH configuration.

**If the output indicates `is local Tailscale IP`, verify that the target address belongs to the remote device rather than the current device.**

---

## 6. Windows OpenSSH Configuration

### 6.1 Component Installation

**Open PowerShell as Administrator.**

Inspect installed OpenSSH components:

```powershell
Get-WindowsCapability -Online |
    Where-Object Name -like 'OpenSSH*'
```

Install any missing components:

```powershell
Add-WindowsCapability -Online `
    -Name OpenSSH.Client~~~~0.0.1.0

Add-WindowsCapability -Online `
    -Name OpenSSH.Server~~~~0.0.1.0
```

Verify the SSH client:

```powershell
ssh -V
```

### 6.2 SSH Server Configuration

Start the SSH Server service:

```powershell
Start-Service sshd
```

Configure automatic startup:

```powershell
Set-Service -Name sshd -StartupType Automatic
```

Verify service status:

```powershell
Get-Service sshd
```

Expected status:

```text
Running
```

### 6.3 Windows Firewall

Inspect the existing SSH firewall rule:

```powershell
Get-NetFirewallRule `
    -Name "OpenSSH-Server-In-TCP" `
    -ErrorAction SilentlyContinue
```

If the rule exists but is disabled:

```powershell
Enable-NetFirewallRule `
    -Name "OpenSSH-Server-In-TCP"
```

If the rule does not exist:

```powershell
New-NetFirewallRule `
    -Name "OpenSSH-Server-In-TCP" `
    -DisplayName "OpenSSH Server (sshd)" `
    -Enabled True `
    -Direction Inbound `
    -Protocol TCP `
    -Action Allow `
    -LocalPort 22
```

**The default firewall rule may permit connections from physical networks as well as Tailscale. This is a provisional configuration for initial testing. Restrict its scope during the security configuration stage.**

**Do not configure public internet port forwarding for TCP port 22.**

### 6.4 Port Verification

Check whether the SSH Server is listening:

```powershell
Get-NetTCPConnection -LocalPort 22 -State Listen
```

Expected listening addresses:

```text
::          22
0.0.0.0     22
```

Test the local SSH port:

```powershell
Test-NetConnection localhost -Port 22
```

From another Tailnet device, test the remote SSH port:

```powershell
Test-NetConnection 100.64.0.20 -Port 22
```

Required result:

```text
TcpTestSucceeded : True
```

---

## 7. SSH Password Authentication

### 7.1 Remote Account Identification

On the target device, execute:

```powershell
hostname
whoami
```

Example:

```text
ML-Server
ml-server\serveruser
```

### 7.2 Initial SSH Connection

From the client device:

```powershell
ssh serveruser@100.64.0.20
```

Use the target Windows account password when prompted.

**A Windows Hello PIN is not the Windows account password.**

### 7.3 Host Key Verification

During the initial connection, SSH may request confirmation of the server's host key fingerprint.

On the target device, obtain the ED25519 host key fingerprint through a trusted local session:

```powershell
ssh-keygen -lf `
    "$env:ProgramData\ssh\ssh_host_ed25519_key.pub"
```

Compare the fingerprint against the client's displayed fingerprint.

**Accept the host key only after confirming that both fingerprints match.**

The verified host key is stored in:

```text
%USERPROFILE%\.ssh\known_hosts
```

### 7.4 Remote Session Verification

After authentication, verify the remote identity:

```powershell
hostname
whoami
```

Test the installed development tools:

```powershell
python --version
git --version
```

For NVIDIA-equipped devices:

```powershell
nvidia-smi
```

If the remote session opens in CMD, enter PowerShell using:

```cmd
powershell
```

Exit the remote session:

```text
exit
```

Repeat the connection test in the opposite direction if bidirectional access is required.

**Retain working password authentication until public-key authentication and recovery procedures have been verified.**

---

## 8. SSH Key Preparation

### 8.1 Existing Key Inspection

Inspect the current user's SSH directory:

```powershell
Get-ChildItem -Force "$env:USERPROFILE\.ssh"
```

Common SSH files include:

| File | Description |
|---|---|
| `id_ed25519` | User private key |
| `id_ed25519.pub` | User public key |
| `known_hosts` | Verified server identities |
| `authorized_keys` | Authorised user public keys |
| `config` | SSH client configuration |

Inspect existing public-key fingerprints:

```powershell
Get-ChildItem "$env:USERPROFILE\.ssh\*.pub" |
    ForEach-Object {
        ssh-keygen -lf $_.FullName
    }
```

**Preserve existing keys. Do not overwrite keys used by GitHub or other services.**

### 8.2 Account Privilege Inspection

Check Windows account group membership:

```powershell
whoami /groups
```

Identify membership of the built-in Administrators group:

```powershell
whoami /groups |
    Select-String "S-1-5-32-544"
```

### 8.3 SSH Server Configuration Inspection

Inspect non-comment configuration lines:

```powershell
Get-Content "$env:ProgramData\ssh\sshd_config" |
    Where-Object {
        $_ -notmatch '^\s*#' -and $_ -match '\S'
    }
```

The default Windows OpenSSH configuration may contain:

```text
AuthorizedKeysFile .ssh/authorized_keys

Subsystem sftp sftp-server.exe

Match Group administrators
    AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
```

Determine the applicable authorisation file:

| Account Type | Default Authorisation File |
|---|---|
| Standard User | `%USERPROFILE%\.ssh\authorized_keys` |
| Administrator | `%ProgramData%\ssh\administrators_authorized_keys` |

**Select the authorisation file according to the actual server configuration and target account privileges.**

---

## 9. ED25519 Key Generation

### 9.1 Independent Key Pair

Generate a separate SSH key pair for each device requiring remote access.

Create the SSH directory if necessary:

```powershell
New-Item -ItemType Directory `
    -Path "$env:USERPROFILE\.ssh" -Force
```

Check whether the intended key files already exist:

```powershell
Test-Path "$env:USERPROFILE\.ssh\id_ed25519_remote"

Test-Path "$env:USERPROFILE\.ssh\id_ed25519_remote.pub"
```

If neither file exists, generate a new key pair:

```powershell
ssh-keygen -t ed25519 `
    -C "$env:COMPUTERNAME-remote" `
    -f "$env:USERPROFILE\.ssh\id_ed25519_remote"
```

| Parameter | Description |
|---|---|
| `-t ed25519` | Key algorithm |
| `-C` | Key identification comment |
| `-f` | Output file path |

**Protect the private key with a strong passphrase.**

### 9.2 Key Verification

Verify the generated files:

```powershell
Get-ChildItem -Force "$env:USERPROFILE\.ssh"
```

Expected files:

```text
id_ed25519_remote
id_ed25519_remote.pub
```

Retrieve the public-key fingerprint:

```powershell
ssh-keygen -lf `
    "$env:USERPROFILE\.ssh\id_ed25519_remote.pub"
```

Retrieve the public-key content:

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_remote.pub"
```

**Only transfer the `.pub` file or its contents. The private key must remain on its originating device.**

---

## 10. Public Key Deployment

### 10.1 Authorisation Direction

For bidirectional access, exchange public keys between the two devices.

```text
Device A                         Device B
--------                         --------
Private Key A                    Private Key B
Public Key A  ---------------->  Authorised Key A
Authorised Key B  <------------  Public Key B
```

Each device retains its own private key.

### 10.2 Administrator Authorisation File

The following procedure applies to the default Windows OpenSSH administrator configuration.

**On the target device, open PowerShell as Administrator.**

Define the authorisation file path:

```powershell
$authorizedKeys = `
    "$env:ProgramData\ssh\administrators_authorized_keys"
```

Assign the client's complete public key:

```powershell
$publicKey = "ssh-ed25519 REPLACE_WITH_ACTUAL_KEY client-remote"
```

Check whether the authorisation file exists:

```powershell
Test-Path $authorizedKeys
```

If the file exists, inspect and back it up:

```powershell
Get-Content $authorizedKeys
icacls.exe $authorizedKeys

Copy-Item $authorizedKeys "$authorizedKeys.backup"
```

After confirming that the public key is not already present, append it:

```powershell
Add-Content -Path $authorizedKeys `
    -Value $publicKey -Encoding ascii
```

**Append new public keys rather than overwriting existing authorised keys.**

Each public key must occupy a separate line.

### 10.3 File Permission Configuration

Configure the access control list (ACL):

```powershell
icacls.exe $authorizedKeys /inheritance:r /grant:r "*S-1-5-32-544:F" "*S-1-5-18:F"
```

| Parameter | Description |
|---|---|
| `/inheritance:r` | Remove inherited permissions |
| `/grant:r` | Replace specified explicit grants |
| `S-1-5-32-544` | Built-in Administrators group |
| `S-1-5-18` | SYSTEM account |
| `F` | Full Control |

Verify the resulting permissions:

```powershell
icacls.exe $authorizedKeys
```

**Ensure that only SYSTEM and Administrators have access to the administrator authorisation file.**

The preceding command does not remove unrelated explicit permission entries. Inspect and resolve any unexpected entries before proceeding.

### 10.4 Public Key Verification

Inspect the deployed public key:

```powershell
Get-Content $authorizedKeys
```

Verify its fingerprint:

```powershell
ssh-keygen -lf $authorizedKeys
```

Confirm that the fingerprint matches the original client public key.

Repeat the deployment process on the opposite device if bidirectional access is required.

### 10.5 Security Considerations

**The default `administrators_authorized_keys` file is shared among administrator accounts.**

This configuration should not be treated as account-specific authorisation in a multi-user environment.

Standard-user accounts normally use:

```text
%USERPROFILE%\.ssh\authorized_keys
```

Standard-user authorisation, account-specific permissions and least-privilege configuration will be covered during the security hardening stage.

---

## 11. SSH Public-key Authentication

### 11.1 Connection Testing

From the client device, execute:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_remote" `
    -o IdentitiesOnly=yes `
    -o PreferredAuthentications=publickey `
    serveruser@100.64.0.20
```

| Parameter | Description |
|---|---|
| `-i` | Specify the private identity file |
| `IdentitiesOnly=yes` | Restrict eligible authentication identities |
| `PreferredAuthentications=publickey` | Restrict authentication to public-key authentication |

Enter the private-key passphrase if prompted.

**The private-key passphrase is not the remote Windows account password.**

### 11.2 Remote Identity Verification

After authentication, execute:

```powershell
hostname
whoami
```

Confirm that the displayed identity belongs to the intended remote device.

Exit the session:

```text
exit
```

Repeat the test from the opposite device:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_remote" `
    -o IdentitiesOnly=yes `
    -o PreferredAuthentications=publickey `
    developer@100.64.0.10
```

**Both connections must succeed using public-key authentication without falling back to account-password authentication.**

### 11.3 Authentication Troubleshooting

Enable verbose SSH diagnostics:

```powershell
ssh -vvv `
    -i "$env:USERPROFILE\.ssh\id_ed25519_remote" `
    -o IdentitiesOnly=yes `
    -o PreferredAuthentications=publickey `
    serveruser@100.64.0.20
```

Inspect server-side OpenSSH event logs:

```powershell
Get-WinEvent `
    -LogName "OpenSSH/Operational" `
    -MaxEvents 20
```

| Error | Configuration to Inspect |
|---|---|
| Connection timed out | Network, firewall and device availability |
| Connection refused | SSH Server and listening port |
| Permission denied (publickey) | Public key, account and file permissions |
| Host key verification failed | Server identity and known host records |
| Enter passphrase for key | Local private-key passphrase |

**Do not remove existing host key records without independently verifying the server's identity.**

---

## 12. Configuration Checklist

- [ ] Operating system and hardware inspected.
- [ ] Required hardware drivers installed.
- [ ] Python, Git and VS Code configured.
- [ ] GitHub repository cloned and tested.
- [ ] Python virtual environment configured.
- [ ] Device authorised within the Tailnet.
- [ ] Tailscale connectivity verified.
- [ ] OpenSSH Client and Server installed.
- [ ] SSH service configured for automatic startup.
- [ ] TCP port 22 connectivity verified.
- [ ] SSH host key fingerprint verified.
- [ ] Initial SSH password authentication verified.
- [ ] Independent ED25519 key pair generated.
- [ ] Public key deployed to the correct authorisation file.
- [ ] Authorisation file permissions verified.
- [ ] SSH public-key authentication verified.
- [ ] Bidirectional access verified, where required.
- [ ] Working fallback access retained.
- [ ] SSH server configuration backup and syntax validated.
- [ ] Public-key-only SSH policy and positive/negative login tests verified.
- [ ] Firewall policy backed up and overlapping allow rules reviewed.
- [ ] Dedicated SSH firewall rule restricted and authorised-source connectivity verified.
- [ ] Tailnet policy and unauthorised-source access tested.
- [ ] SSH Agent automatic startup and fingerprints verified.
- [ ] Host aliases and non-interactive Agent-backed login verified.
- [ ] Unattended mode and sign-out access verified on each target.
- [ ] Pre-login reboot recovery and post-reboot Agent persistence verified.
- [ ] SFTP connection, upload, download and remote file/directory operations verified.
- [ ] SHA-256 hashes of transferred files match on both devices.
- [ ] VS Code Remote SSH connection and remote terminal verified.
- [ ] Disposable remote file creation, editing and Python execution verified.
- [ ] Mobile client enrolled and Tailnet ping verified.
- [ ] ML-Server AC power settings read back and verified.
- [ ] Extended idle and cross-network remote availability verified.

---

## 13. Planned Configuration Modules

The following table tracks configuration modules and their verification status.

| Section | Configuration Module | Status |
|---|---|---|
| 14 | SSH Agent & Passphrase Management | Verified on both devices |
| 15 | SSH Config & Host Aliases | Verified on both devices |
| 16 | Firewall & Tailnet Access Control | Public-key-only login verified on both devices; ML-Server dedicated firewall rule verified; Dev-Laptop firewall evidence and Tailnet acceptance pending |
| 17 | Unattended Access & Automatic Startup | ML-Server sign-out verified; second device pending confirmation |
| 18 | Remote Restart & Recovery | Procedure documented; final acceptance pending |
| 19 | Remote Desktop | Pending |
| 20 | SFTP File Transfer | Verified on both devices; SHA-256 integrity confirmed |
| 21 | VS Code Remote SSH | Dev-Laptop to ML-Server verified; remote Python execution confirmed |
| 22 | Direct P2P Connectivity | Pending |
| 23 | Subnet Routing | Pending |
| 24 | Exit Node Configuration | Pending |
| 25 | Mobile Device Integration | iOS enrolment and ML-Server-to-mobile Tailscale ping verified; cellular and service-level access pending |
| 26 | Wake-on-LAN & Power Management | ML-Server AC power settings verified; overnight, reboot, lid-close and Wake-on-LAN acceptance pending |
| 27 | Final Acceptance Testing | Pending |
| 28 | Remote ML & CUDA Environment | Pending |

---

## 14. SSH Agent & Passphrase Management

### 14.1 Service Configuration

On each device, open PowerShell with **administrator privileges**.

```powershell
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
Get-Service ssh-agent | Select-Object Name, Status, StartType
```

Confirm that the service is Running and Automatic.

### 14.2 Identity Loading

Under the Windows account that will initiate SSH connections, run:

```powershell
ssh-add "$env:USERPROFILE\.ssh\id_ed25519_remote"
ssh-add -l
ssh-keygen -lf "$env:USERPROFILE\.ssh\id_ed25519_remote.pub"
```

Enter the private-key passphrase when prompted. Verify that the two fingerprints match. **Keep independent private keys on each device. Never transfer private keys to another device.**

---

## 15. SSH Config & Host Aliases

### 15.1 Client Configuration

Open the client configuration file without overwriting existing entries.

```powershell
$config = "$env:USERPROFILE\.ssh\config"
if (-not (Test-Path $config)) {
    New-Item -Path $config -ItemType File
}
notepad $config
```

On Dev-Laptop, add the following block using the actual target address and account.

```ssh-config
Host ml-server
    HostName 100.64.0.20
    User serveruser
    Port 22
    IdentityFile ~/.ssh/id_ed25519_remote
    IdentitiesOnly yes
    PreferredAuthentications publickey
    ForwardAgent no
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

On ML-Server, configure the reverse connection.

```ssh-config
Host dev-laptop
    HostName 100.64.0.10
    User developer
    Port 22
    IdentityFile ~/.ssh/id_ed25519_remote
    IdentitiesOnly yes
    PreferredAuthentications publickey
    ForwardAgent no
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

**Save the file as config without a .txt extension.**

### 15.2 Connection Verification

On Dev-Laptop:

```powershell
ssh -G ml-server
ssh -v -o BatchMode=yes ml-server hostname
```

On ML-Server:

```powershell
ssh -v -o BatchMode=yes dev-laptop hostname
```

Confirm explicit agent, successful public-key authentication, the expected remote hostname and exit status 0. Both directions have been verified on the project devices.

Client-side authentication preferences do not disable server-side password authentication.

---

## 16. Firewall & Tailnet Access Control

### 16.1 Read-only Security Inspection

On the target server, open elevated PowerShell.

```powershell
Get-Content "$env:ProgramData\ssh\sshd_config"
sshd -T | Select-String '^(port|listenaddress|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|authenticationmethods|authorizedkeysfile|allowusers|allowgroups|denyusers|denygroups|maxauthtries|allowagentforwarding|allowtcpforwarding) '
icacls "$env:ProgramData\ssh\administrators_authorized_keys"
icacls "$env:USERPROFILE\.ssh\id_ed25519_remote"
whoami
whoami /groups
```

Inspect the existing SSH firewall rule:

```powershell
$rule = Get-NetFirewallRule -Name "OpenSSH-Server-In-TCP"
$rule | Select-Object Name, Enabled, Direction, Action, Profile
$rule | Get-NetFirewallAddressFilter
$rule | Get-NetFirewallInterfaceFilter
$rule | Get-NetFirewallPortFilter
```

Check the administrator Match Group block separately; unqualified sshd -T does not establish the effective per-user configuration. Confirm that the administrator authorisation file grants access only to SYSTEM and Administrators. Review all applicable inbound rules before determining actual exposure.

**ML-Server inspection verified. Retain working fallback authentication until key access and local recovery are available. Preserve TCP forwarding for VS Code Remote SSH.**

### 16.2 Configuration Backup & Effective Settings

On the target server, use **local elevated PowerShell** and retain physical recovery access.

```powershell
$config = "$env:ProgramData\ssh\sshd_config"
$backup = "$config.backup-$(Get-Date -Format 'yyyyMMdd-HHmmss')"
Copy-Item $config $backup
Get-FileHash $config, $backup
sshd -t
$LASTEXITCODE
```

Confirm matching hashes and exit code 0. Hash comparison is an additional verification step; the project backup was checked by file size. Inspect the effective settings for the intended account using the example connection parameters below.

```powershell
sshd -T -C "user=serveruser,host=dev-laptop,addr=100.64.0.10,laddr=100.64.0.20,lport=22"
Get-NetConnectionProfile |
    Select-Object Name,InterfaceAlias,NetworkCategory,IPv4Connectivity
```

### 16.3 SSH Authentication Policy

**Verify working key-based access before disabling password authentication.** Open the server configuration as administrator.

```powershell
notepad "$env:ProgramData\ssh\sshd_config"
```

Add the following global directives after the opening comments and before any active Match block. Replace serveruser with the intended lowercase Windows account name. Avoid conflicting active directives and preserve the existing administrator authorisation and SFTP configuration.

```ssh-config
# Remote Access Security Policy
PubkeyAuthentication yes
PasswordAuthentication no
AuthenticationMethods publickey
PermitEmptyPasswords no
AllowUsers serveruser
AllowAgentForwarding no
AllowTcpForwarding yes
MaxAuthTries 3
```

Validate the saved configuration before restarting the service.

```powershell
sshd -t
$LASTEXITCODE
sshd -T -C "user=serveruser,host=dev-laptop,addr=100.64.0.10,laddr=100.64.0.20,lport=22" |
    Select-String '^(authorizedkeysfile|pubkeyauthentication|passwordauthentication|authenticationmethods|allowagentforwarding|allowtcpforwarding|allowusers|maxauthtries|permitemptypasswords) '
```

**Proceed only if the syntax check returns 0 and the effective settings match the intended policy.**

```powershell
Restart-Service sshd
Get-Service sshd
```

### 16.4 Positive & Negative Authentication Tests

From Dev-Laptop, verify ML-Server access using a new connection.

```powershell
ssh -v -o BatchMode=yes ml-server hostname
```

Confirm the expected hostname, exit status 0 and successful public-key authentication via the Agent.

Then disable client-side public-key authentication and request password authentication.

```powershell
ssh -v -o PubkeyAuthentication=no -o PreferredAuthentications=password -o NumberOfPasswordPrompts=1 ml-server hostname
```

Expected server response:

```text
Authentications that can continue: publickey
Permission denied (publickey).
```

Both live tests have been verified on ML-Server and Dev-Laptop. Account allowlist and forwarding enforcement have been checked in effective configuration but not independently tested at runtime. Repeat the procedure on Dev-Laptop using its own authorised account and reverse host alias.

### 16.5 Recovery

If the new policy prevents authorised access, restore the backup from local elevated PowerShell. Use the actual backup path if the original PowerShell variables are no longer available.

```powershell
Copy-Item $backup $config -Force
sshd -t
if ($LASTEXITCODE -eq 0) {
    Restart-Service sshd
}
```

**Do not proceed to firewall changes until the authentication tests succeed.**

### 16.6 Firewall Policy Inspection & Backup

On the target server, use **local elevated PowerShell**.

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Select-Object Name,Enabled,DefaultInboundAction,DefaultOutboundAction

$fwBackup = "$env:USERPROFILE\firewall-backup-$(Get-Date -Format 'yyyyMMdd-HHmmss').wfw"
netsh advfirewall export "$fwBackup"
Get-Item $fwBackup | Select-Object Name,Length,LastWriteTime
```

Confirm that the backup exists. Inspect active inbound allow rules and their port, application, service, address and interface filters. Include TCP 22, Any ports and port ranges containing 22. For a complete review, account for application/package identity and other effective policy conditions.

```powershell
Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound -Action Allow |
    Where-Object { $_.DisplayName -eq 'Tailscale-In' -or $_.Name -eq 'OpenSSH-Server-In-TCP' } |
    ForEach-Object {
        $_ | Select-Object Name,DisplayName,Profile,Action
        $_ | Get-NetFirewallPortFilter
        $_ | Get-NetFirewallApplicationFilter
        $_ | Get-NetFirewallServiceFilter
        $_ | Get-NetFirewallAddressFilter
        $_ | Get-NetFirewallInterfaceFilter
    }
```

**Overlapping allow rules may independently permit the same traffic.** On the tested ML-Server, Tailscale-In rules allow traffic to the local Tailscale IPv4 and IPv6 addresses without a port restriction. Preserve these rules; restrict Tailnet traffic through the central access policy.

### 16.7 OpenSSH Firewall Rule Restriction

Confirm the actual interface name, authorised peer address and existing rule profile before applying this example on ML-Server.

```powershell
Set-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -PolicyStore PersistentStore -Profile Private -InterfaceAlias "Tailscale" -RemoteAddress "100.64.0.10"

$rule = Get-NetFirewallRule -PolicyStore ActiveStore -Name "OpenSSH-Server-In-TCP"
$rule | Select-Object Name,Enabled,Direction,Action,Profile
$rule | Get-NetFirewallAddressFilter | Select-Object LocalAddress,RemoteAddress
$rule | Get-NetFirewallInterfaceFilter | Select-Object InterfaceAlias
$rule | Get-NetFirewallPortFilter | Select-Object Protocol,LocalPort
```

From Dev-Laptop:

```powershell
Test-NetConnection 100.64.0.20 -Port 22
ssh -o BatchMode=yes ml-server hostname
```

Confirm TCP success and the expected hostname. The ML-Server rule modification and authorised-source regression test have been verified. **This does not prove that other Tailnet nodes are blocked:** overlapping Tailscale-In rules remain active. Unauthorised-source testing and central access-policy enforcement are pending.

If access fails, restore the original rule settings from local elevated PowerShell. The following values apply to the original rule inspected in this project; use the actual original values on other devices.

```powershell
Set-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -PolicyStore PersistentStore -Profile Private -InterfaceAlias Any -RemoteAddress Any
```

The exported firewall backup is retained for broader recovery if necessary; restoration has not been tested.

---

## 17. Unattended Access & Automatic Startup

### 17.1 Service Configuration

On the target device, open elevated PowerShell.

```powershell
Get-Service ssh-agent,sshd,Tailscale | Select-Object Name, Status, StartType
tailscale set --unattended=true
tailscale debug prefs | Select-String 'ForceDaemon|WantRunning|LoggedOut'
```

Confirm sshd and Tailscale are running with automatic startup. On the tested Tailscale version, expect WantRunning and ForceDaemon to be true, and LoggedOut to be false. Alternatively, confirm **Run unattended** in Tailscale preferences. Debug fields may vary by version.

### 17.2 Sign-out Verification

**Save open files and retain physical access to the target device.**

On ML-Server, sign out:

```powershell
shutdown /l
```

Keep ML-Server at the Windows sign-in screen. On Dev-Laptop:

```powershell
tailscale status
tailscale ping 100.64.0.20
Test-NetConnection 100.64.0.20 -Port 22
ssh -o BatchMode=yes ml-server hostname
```

Confirm successful TCP connectivity and the expected hostname without signing in locally. Repeat in the opposite direction where required. DERP relay connectivity is acceptable.

ML-Server sign-out access has been verified. Dev-Laptop unattended settings and final test conditions require confirmation.

---

## 18. Remote Restart & Recovery

### 18.1 Persistence Verification

**The procedure is documented; explicit pre-login reboot and no-key-reload acceptance conditions remain to be confirmed on both devices. Remote restart initiated over SSH has not been verified.**

Save open files and restart one target at a time from local PowerShell.

```powershell
Restart-Computer
```

Keep the target at the sign-in screen and repeat Section 17.2 from the other device. Allow network initialisation time.

After the inbound test, sign in locally and verify Agent persistence without re-adding the key.

```powershell
Get-Service ssh-agent,sshd,Tailscale | Select-Object Name, Status, StartType
ssh-add -l
ssh -v -o BatchMode=yes dev-laptop hostname
```

The final command applies to ML-Server; use ml-server on Dev-Laptop. Verify the original fingerprint, explicit agent, public-key authentication and exit status 0.

### 18.2 Troubleshooting

If the target remains offline, inspect it locally.

```powershell
Get-Service Tailscale,sshd,ssh-agent,WlanSvc,Dhcp,Dnscache | Select-Object Name,Status,StartType
tailscale status
tailscale ip -4
tailscale debug prefs | Select-String 'ForceDaemon|WantRunning|LoggedOut'
Get-NetAdapter | Select-Object Name,Status,LinkSpeed
tailscale netcheck
```

| Result | Inspect |
|---|---|
| Target offline | Physical network, Tailscale service and unattended settings |
| Tailnet reachable, TCP 22 unavailable | SSH service, listener and firewall |
| TCP 22 reachable, authentication fails | SSH keys, account and authorisation settings |
| Sign-out succeeds, restart fails | Boot-time network and service initialisation |

**Do not regenerate SSH keys or remove trusted host records to troubleshoot an offline Tailscale node.** Sleep, lid closure, power-loss recovery and Wake-on-LAN require separate testing.

---

## 20. SFTP File Transfer

### 20.1 Test File Preparation

**Verify public-key SSH access and the SFTP subsystem before testing.** On each device, open PowerShell and create a dedicated test directory and uniquely named disposable file.

```powershell
$testDir = "$env:USERPROFILE\sftp-test"
New-Item -ItemType Directory -Path $testDir -Force
$testFile = Join-Path $testDir "$(hostname)-test.txt"
if (-not (Test-Path $testFile)) {
    "File created on $(hostname)" | Set-Content $testFile
}
Get-ChildItem $testDir
Get-FileHash $testFile -Algorithm SHA256
Set-Location $testDir
```

Record the original filename and SHA-256 hash on each device. The examples below use the generic device names from Section 1.2; substitute the actual filenames.

### 20.2 Upload & Download

From Dev-Laptop, start SFTP using its configured SSH host alias.

```powershell
sftp ml-server
```

At the SFTP prompt, execute:

```text
cd sftp-test
pwd
lpwd
ls
lls
put Dev-Laptop-test.txt
get ML-Server-test.txt
ls
lls
bye
```

| Command | Operation |
|---|---|
| `cd`, `pwd`, `ls` | Change, display and list the remote directory |
| `lcd`, `lpwd`, `lls` | Change, display and list the local directory |
| `put` | Upload a local file to the remote device |
| `get` | Download a remote file to the local device |
| `bye` | Close the SFTP session |

Confirm that both transfers complete and both directories contain the two test files. **Use only disposable files; an existing destination file may be replaced.**

### 20.3 Reverse Connection & Remote File Management

From ML-Server, enter its local test directory and use the reverse SSH alias configured in Section 15.

```powershell
Set-Location "$env:USERPROFILE\sftp-test"
sftp dev-laptop
```

At the SFTP prompt, use a new, empty disposable directory (choose another name if it already exists).

```text
cd sftp-test
pwd
lpwd
ls
mkdir remote-test
put ML-Server-test.txt remote-test/upload.txt
rename remote-test/upload.txt remote-test/renamed.txt
ls remote-test
rm remote-test/renamed.txt
rmdir remote-test
bye
```

**Delete only the test file and directory created for this exercise.** If an alias cannot be resolved, inspect the local SSH config and confirm that the alias belongs to the current client.

### 20.4 SHA-256 Integrity Verification

Run on both devices after completing the transfers.

```powershell
Get-ChildItem "$env:USERPROFILE\sftp-test" -File |
    Get-FileHash -Algorithm SHA256 |
    Format-List
```

Compare each filename's full SHA-256 hash against its original value and its copy on the other device.

**Verified on both project devices:** SFTP sessions in both directions, upload/download, remote directory and file operations, and identical SHA-256 hashes for both test files. Large-file performance, interrupted transfers and unauthorised-source access require separate tests.

---

## 21. VS Code Remote SSH

### 21.1 Client Preparation

On Dev-Laptop, verify the local development tools and existing SSH alias.

```powershell
code --version
Get-Command ssh
ssh -o BatchMode=yes ml-server hostname
code --list-extensions
code --install-extension ms-vscode-remote.remote-ssh
```

**Verify successful public-key SSH access before connecting.** If the extension is already installed, no forced update is required. Preserve the server's permitted TCP forwarding configuration.

### 21.2 Remote Connection

In VS Code on Dev-Laptop, open the Command Palette (Ctrl+Shift+P), select **Remote-SSH: Connect to Host...**, and select `ml-server`. Choose **Windows** if prompted for the remote platform.

Allow the extension to download and install VS Code Server on the target device. Confirm that the VS Code status bar displays `SSH: ml-server`. If deployment fails or stalls, inspect **Remote-SSH: Show Log** before changing the working SSH configuration.

### 21.3 Remote Terminal Verification

In the connected VS Code window, select Terminal > New Terminal and use PowerShell.

```powershell
hostname
whoami
$env:USERPROFILE
Get-Location
python --version
git --version
nvidia-smi
```

Confirm the target identity, Python interpreter and Git version. Run `nvidia-smi` on NVIDIA-equipped targets only. GPU detection does not verify CUDA Toolkit installation or GPU computation.

### 21.4 Remote File Editing & Python Execution

In the connected VS Code window, select File > Open Folder and open the target user's `sftp-test` directory from Section 20. Verify the expected test files. Create a new disposable file named `remote_test.py`, choosing a different filename if one already exists.

```python
import socket
import sys
import os
from pathlib import Path

print("Remote development test")
print("Hostname:", socket.gethostname())
print("Python executable:", sys.executable)
print("Working directory:", os.getcwd())
print("Script location:", Path(__file__).resolve())
```

Save the file and run the following in the remote PowerShell terminal.

```powershell
Set-Location "$env:USERPROFILE\sftp-test"
Get-ChildItem
python .\remote_test.py
Get-FileHash .\remote_test.py -Algorithm SHA256 | Format-List
```

Confirm the expected remote hostname, Python executable, working directory and script path. From an independent local PowerShell session on Dev-Laptop, check the same saved file using SSH. Substitute the target account and path.

```powershell
ssh ml-server 'powershell -NoProfile -Command "Get-FileHash C:\Users\serveruser\sftp-test\remote_test.py -Algorithm SHA256 | Format-List"'
```

Compare the complete SHA-256 values rather than truncated table output.

**Verified on the project devices:** Dev-Laptop to ML-Server Remote SSH connection, remote terminal, remote file creation and Python execution. The independent SSH hash check succeeded and the visible prefix matched; complete equality for this script requires untruncated output from both terminals. Actual project edits, reverse Remote SSH and CUDA computation remain separate tests.

---

## 25. Mobile Device Integration

### 25.1 Tailnet Enrolment

Install Tailscale on the authorised mobile device from the platform's official app store. Sign in using an account authorised for the target Tailnet and approve the VPN configuration. Confirm the connected state and the device's assigned Tailscale address. Leave Exit Node unselected unless Section 24 has been configured and tested.

### 25.2 Connectivity Verification

On ML-Server, use PowerShell. Substitute the actual mobile client's Tailscale address.

```powershell
tailscale status
tailscale ping 100.64.0.30
```

Confirm replies from the mobile device. A DERP relay path is acceptable; the message `direct connection not established` does not indicate failed communication if ping replies were received.

Repeat while the phone uses cellular data with Wi-Fi disabled. Keep Tailscale connected. **iOS enrolment and ML-Server-to-mobile Tailscale ping have been verified. The cellular-only condition, mobile SSH/SFTP and remote desktop remain pending.** A connected device listing or successful Tailscale ping does not establish application-level access. Generate an independent mobile SSH identity and review the Tailnet and host firewall policies before authorising access. Never copy existing private keys between devices.

---

## 26. Wake-on-LAN & Power Management

### 26.1 Inspect Supported Power States

On the intended always-on Windows host, use local elevated PowerShell.

```powershell
hostname
powercfg /a
powercfg /getactivescheme
powercfg /qh SCHEME_CURRENT SUB_SLEEP
powercfg /qh SCHEME_CURRENT SUB_BUTTONS
powercfg /query SCHEME_CURRENT SUB_VIDEO
```

Record the original values for recovery before making changes. The tested ML-Server supports S3 sleep and hibernation, but not S0 Modern Standby or hybrid sleep.

### 26.2 AC-Powered Operation

**Keep the device on external power with adequate ventilation.** Change the active power plan's AC settings only. Retain battery safeguards and manual sleep/hibernate controls.

```powershell
powercfg /change standby-timeout-ac 0
powercfg /change monitor-timeout-ac 5
powercfg /setacvalueindex SCHEME_CURRENT SUB_SLEEP 7bc4a2f9-d8fc-4469-b07b-33eb785aaca0 0
$LASTEXITCODE
powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
powercfg /setactive SCHEME_CURRENT
```

The GUID selects the unattended idle sleep timeout. The alias `UNATTENDTIMEOUT` was rejected on the tested system; its local alias is `UNATTENDSLEEP`. The GUID-based command succeeded. Lid-close action is optional for hosts that must remain running when closed; keep cooling vents unobstructed and prefer an open lid for sustained GPU workloads where appropriate.

### 26.3 Readback & Acceptance

```powershell
powercfg /qh SCHEME_CURRENT SUB_SLEEP
powercfg /qh SCHEME_CURRENT SUB_BUTTONS
powercfg /query SCHEME_CURRENT SUB_VIDEO
```

| Setting | Expected AC index | Meaning |
|---|---|---|
| STANDBYIDLE | 0x00000000 | Never automatically sleep due to idle time |
| Unattended idle timeout | 0x00000000 | Never automatically sleep due to this unattended timeout |
| VIDEOIDLE | 0x0000012c | Turn off the display after 300 seconds |
| LIDACTION | 0x00000000 | Do nothing when the lid closes |

These four AC settings were verified on the ML-Server Balanced plan. Battery settings, the power-button sleep action and the existing hibernate-after-sleep timeout were preserved.

Lock the server with Win+L, leave it plugged in, and allow the display to turn off. From another authorised device, verify availability after extended idle using:

```powershell
tailscale status
tailscale ping 100.64.0.20
Test-NetConnection 100.64.0.20 -Port 22
ssh -o BatchMode=yes ml-server hostname
```

Repeat after an overnight interval and verify VS Code Remote SSH reconnection. Test lid closure separately if required. These runtime checks are pending; settings readback alone does not prove continuous availability. If the server becomes unreachable, distinguish sleep, power loss, network failure and service failure before changing authentication settings. Restore prior power values if the server is returned to portable use.

### 26.4 Wake-on-LAN

**Pending:** Assess firmware, network adapter, local network authorisation and supported power states. Do not assume a sleeping or powered-off Tailscale node can receive a wake packet directly. Wake-on-LAN remains a separate best-effort investigation.

---

## References

- [Microsoft Learn — OpenSSH Installation](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
- [Microsoft Learn — OpenSSH Server Configuration](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-server-configuration)
- [Microsoft Learn — OpenSSH Key-based Authentication](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)
- [Tailscale Documentation](https://tailscale.com/docs/)
- [Python Documentation](https://docs.python.org/3/)
- [Git Documentation](https://git-scm.com/doc)
- [Visual Studio Code Documentation](https://code.visualstudio.com/docs)
- [Visual Studio Code — Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh)
- [Microsoft Learn — Powercfg Command-Line Options](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options)
- [Microsoft Learn — Sleep Unattended Idle Timeout](https://learn.microsoft.com/en-us/windows-hardware/customize/power-settings/sleep-settings-sleep-unattended-idle-timeout)
- [Tailscale — Install on iOS](https://tailscale.com/docs/install/ios)

---

## Revision History

| Version | Date | Changes |
|---|---|---|
| v0.1 | 2026-12-07 | Initial configuration guide covering Windows, development tools, Tailscale and SSH authentication. |
| v0.2 | 2026-12-07 | Restructured into a concise, operation-focused English configuration manual. |
| v0.3 | 2026-12-07 | Added AI-assisted documentation guidelines for consistent future updates. |
| v0.4 | 2026-12-12 | Added SSH Agent, host aliases, unattended access, restart tests and read-only security inspection. |
| v0.5 | 2026-12-13 | Added verified ML-Server SSH authentication policy, backup, effective configuration checks, acceptance tests and recovery. |
| v0.6 | 2026-12-14 | Added firewall inspection, backup, overlapping-rule findings, verified dedicated OpenSSH rule restriction and recovery instructions. |
| v0.7 | 2026-12-16 | Added verified SFTP file transfer, remote file management and SHA-256 integrity checks; updated reverse SSH authentication status. |
| v0.8 | 2026-12-16 | Added verified VS Code Remote SSH deployment, remote terminal, file editing and Python execution. |
| v0.9 | 2026-12-16 | Added verified iOS Tailnet enrolment, Tailscale ping and AC power configuration; documented extended-idle acceptance and remaining limitations. |

---

## Appendix A — AI-Assisted Documentation Guidelines (Vibe Coding)

This section defines the documentation standards for future AI-assisted updates. All contributors, including AI assistants, must follow these requirements when extending, revising or maintaining this guide.

### A.1 Writing Style

- Use **clear, concise and professional technical English**.
- Maintain an instructional writing style consistent with technical setup guides and software documentation.
- Prioritise practical configuration procedures over theoretical explanations.
- Avoid conversational language, unnecessary commentary, repetitive explanations and subjective recommendations.
- Use direct, imperative instructions when describing configuration procedures.
- Keep all background information, overall objectives and the implementation roadmap within **Section 1.1**.
- Subsequent technical sections must focus on **environment requirements, configuration procedures, commands, verification and essential security considerations**.

### A.2 Document Structure

- Maintain the existing Markdown heading hierarchy and section numbering.
- Use consistent English terminology throughout the document.
- Organise each configuration module in its actual execution order.
- Divide complex configurations into numbered subsections.
- Avoid unnecessary subsections and excessive fragmentation.
- Preserve existing section titles and numbering unless structural changes are necessary.
- Keep this appendix at the end of the document regardless of future chapter additions.

### A.3 Formatting Standards

Apply the following formatting conventions consistently:

| Element | Formatting |
|---|---|
| Main section | `## N. Section Title` |
| Subsection | `### N.N Subsection Title` |
| Important requirements | **Bold text** |
| Critical operations | **Bold text** |
| Security warnings | **Bold text** |
| Commands and scripts | Language-specific fenced code blocks |
| File paths and filenames | Inline code |
| Command parameters | Inline code |
| Expected terminal output | Fenced text blocks |
| Parameter comparisons | Markdown tables |
| Acceptance criteria | Markdown checkboxes |

Use bold formatting selectively to highlight important requirements, operations and security restrictions. Do not use excessive emphasis, emojis or decorative elements.

### A.4 Command Documentation

- Provide complete, executable commands wherever possible.
- Use `powershell` as the default language identifier for Windows PowerShell commands.
- Clearly specify whether commands must be executed on the client device or the target server.
- Explicitly identify operations requiring **administrator privileges**.
- Use consistent environment variables, filenames and example device identities.
- Use PowerShell environment variables where appropriate to avoid hard-coded user directories.
- Present commands in their actual execution order.
- Include expected outputs or verification commands where necessary.
- Ensure that configuration changes do not unintentionally overwrite existing files, credentials or working settings.

### A.5 Technical Accuracy & Verification

- **Do not present planned or untested configurations as verified implementations.**
- Base documentation updates on actual configuration results, terminal outputs and confirmed user feedback.
- Clearly distinguish verified procedures from supplementary instructions that have not been tested.
- Consult official technical documentation when introducing unfamiliar commands, configuration parameters or security requirements.
- Retain relevant troubleshooting procedures and known limitations.
- Do not assume that a successful installation guarantees correct operation.
- Include a verification procedure for each significant configuration module.

### A.6 Security & Privacy

- Never include real private keys, passwords, passphrases, access tokens or authentication credentials.
- Replace personal usernames, email addresses, device identifiers and network addresses with consistent generic examples.
- Preserve existing security warnings and recovery procedures.
- Follow the principle of least privilege.
- Avoid disabling working authentication methods until alternative access and recovery procedures have been verified.
- Ensure that network access and resource sharing remain limited to explicitly authorised devices and networks.

### A.7 Documentation Maintenance Workflow

For every future documentation update:

1. Read the latest versions of `progress.md` and `remote_setup_guide.md`.
2. Identify newly completed and verified configuration milestones.
3. Convert relevant implementation steps into concise, reproducible instructions.
4. Extend the appropriate existing section or introduce a new configuration module.
5. Preserve the established writing style, terminology and Markdown formatting.
6. Update the configuration checklist and planned module list.
7. Update Section 1.1 if the overall implementation roadmap has changed.
8. Update the document version, modification date and revision history.
9. Review the complete document for technical accuracy, consistency, duplication and security risks.

**Do not rewrite unrelated sections or remove previously verified instructions without a technical reason.**

### A.8 Project Documentation Responsibilities

| File | Responsibility |
|---|---|
| `progress.md` | Development progress, experimental results, learning records, unresolved issues and future tasks. |
| `remote_setup_guide.md` | Reproducible configuration procedures, commands, verification methods and essential security requirements. |
| `README.md` | Project overview and navigation to relevant documentation. |

Personal learning notes and detailed experimental discussions should remain in `progress.md` rather than being incorporated into the configuration guide.

### A.9 Version Control

Use incremental document versions to track meaningful configuration updates.

| Version Change | Application |
|---|---|
| v0.x | Development-stage documentation updates |
| v1.0 | First complete and verified release |
| v1.x | Subsequent configuration additions and improvements |
| v2.0 | Major architectural or structural revisions |

Each revision must include an updated modification date and a concise description of the changes.

### A.10 AI Collaboration Principles

The role of AI is to assist with documentation maintenance, technical verification and procedural organisation while preserving the author's established requirements.

**Documentation must remain reproducible, technically accurate, concise and consistent throughout its development.**

The final document should function as a standalone technical setup guide that can be followed by a new user without requiring access to previous conversations, personal development logs or undocumented configuration decisions.

---

**End of document.**
