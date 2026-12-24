# Text Chatbot ML — Project Progress

**Project:** textChatboxML  
**Repository:** https://github.com/legion7042-stack/textChatboxML  
**Started:** November 2026  
**Target completion:** June 2027  
**Last updated:** 2026-12-24

## 1. Project Objective

Build a simple text-only conversational language model while learning Python, machine learning, neural networks, and natural language processing.

The project will progress from a basic Python chatbot to a small trainable language model.

Open-source libraries, pretrained models, and public datasets may be used.

## 2. Learning Schedule

- Duration: November 2026 – June 2027.
- Frequency: 1–2 sessions per week.
- Session length: 2–3 hours.
- Learning topics should develop alongside practical Python programming and project implementation.

## 3. Current Progress

### Completed

- [x] Created the GitHub repository `textChatboxML`.
- [x] Initialised Git version control locally.
- [x] Created `main.py`.
- [x] Implemented a basic terminal chatbot.
- [x] Added a continuous user-input loop.
- [x] Implemented an `exit` command.
- [x] Successfully executed the chatbot in Python.
- [x] Committed and pushed changes to GitHub.
- [x] Identified available hardware for future ML training.
- [x] Installed and connected Tailscale on the GPU laptop.
- [x] Installed and started Windows OpenSSH Server.
- [x] Confirmed that SSH listens on TCP port 22.

- [x] Verified GitHub read access from ChatGPT and created `progress.md`.
- [x] Implemented and locally tested `generate_response(message)` with rule-based replies for hello, hi and how are you (verified from screenshots; source push not yet verified).

- [x] Set up the ThinkPad development environment and clone the project repository.
- [x] Establish bidirectional Tailscale connectivity and SSH password authentication.
- [x] Verify both SSH host key fingerprints.
- [x] Execute the chatbot remotely on the ThinkPad and query the NVIDIA GPU on the ML server through SSH.

- [x] Generate independent ED25519 remote-access user keys and verify bidirectional public-key login.
- [x] Configure SSH Agent automatic startup and load independent remote keys on both PCs; verify matching fingerprints.
- [x] Configure SSH host aliases and verify bidirectional non-interactive Agent-backed authentication and remote command execution.
- [x] Enable and verify Tailscale unattended mode on the ML server; verify inbound SSH after Windows sign-out.

- [x] Harden ML server SSH authentication and verify public-key success and password-only rejection.

- [x] Restrict ML server dedicated OpenSSH firewall rule and verify authorised SSH connectivity.

- [x] Verify ThinkPad live public-key-only SSH authentication and password rejection; verify bidirectional connectivity (latest reverse regression user-reported).
- [x] Verify bidirectional SFTP sessions, upload/download, remote file/directory operations and SHA-256 integrity on both devices.
- [x] Configure VS Code Remote SSH from ThinkPad to ML server; verify remote terminal, disposable file creation/editing and Python execution.
- [x] Join an authorised iPhone to the existing Tailnet and verify Tailscale ping from the ML server.
- [x] Configure and verify ML server AC-powered sleep, unattended sleep timeout, display timeout and lid-close settings.
- [x] Diagnose overnight idle sleep and disable the AC hibernation timer while retaining battery-side protection settings.
- [x] Enable and test BIOS Instant Boot and automatic Tailscale/exit-node recovery after external power attachment.
- [x] Install RustDesk as an automatic system service and verify remote desktop control of the Windows Home ML server through Tailscale.
- [x] Verify Tailscale exit-node routing on cellular and mobile-hotspot networks.
- [x] Verify cross-network SSH public-key authentication, RustDesk remote control and exit-node routing.
- [x] Confirm successful real-world overseas Tailscale connectivity and RustDesk remote control (user-reported on Dec 24).

### In Progress

- [ ] Confirm both PCs' pre-login reboot recovery and post-reboot Agent key persistence under explicit test conditions; verify ThinkPad unattended settings and power management.
- [ ] Confirm ThinkPad dedicated firewall rule in ActiveStore; complete both hosts' effective access-policy review, Tailnet grants and unauthorised-source tests.
- [ ] Review RustDesk access restrictions and verify explicit pre-login remote desktop recovery; native RDP to the Windows Pro ThinkPad remains optional and unconfigured.
- [ ] Verify overnight ML server availability while locked and plugged in; test SSH/Remote SSH after extended idle and check explicit reboot recovery.
- [ ] Configure an independent mobile SSH key and test SSH/SFTP with appropriate access controls; cellular exit-node routing is verified.
- [ ] Investigate intermittent DISCO ping timeouts and optional Wake-on-LAN/direct P2P without disrupting working services.
- [ ] Defer authorised subnet routing and an always-on Raspberry Pi management node to a subsequent infrastructure phase; confirm any newly invited device is enrolled in the intended tailnet.

### Not Started

- [ ] Learn foundational machine learning concepts.
- [ ] Learn NumPy and data preparation.
- [ ] Implement basic machine learning algorithms.
- [ ] Learn PyTorch.
- [ ] Build a simple text prediction model.
- [ ] Implement a small Transformer.
- [ ] Train and evaluate a text-only conversational model.
- [ ] Create a usable chat interface.

## 4. Development Hardware

### ML Server

- GPU: NVIDIA GeForce RTX 4060 Laptop GPU.
- VRAM: 8GB.
- RAM: 24GB.
- OS: Windows Home China edition (native RDP hosting unavailable; exact Windows release not reverified).
- Network: Tailscale.
- Remote access: bidirectional Agent-backed public-key login verified. ML server now requires public-key authentication; password-only login rejected in a live test. ThinkPad live public-key-only authentication has also been verified; final dedicated firewall filters and Tailnet access-policy acceptance remain pending.
- Python: 3.13.7; Git: 2.51.0.windows.2.
- Tailscale unattended mode confirmed; SSH after Windows sign-out verified. Automatic power-attachment startup and Tailscale/exit-node recovery tested. RustDesk, SSH and Tailscale services verified as running with automatic startup. Cross-network remote access verified; overseas remote desktop use confirmed by the user. Exact pre-login/no-reload conditions, sustained availability and CUDA computation remain pending.

### Portable Development Laptop

- Model: Lenovo ThinkPad X13 Gen 2.
- CPU: Intel Core i5-1145G7.
- RAM: 16GB.
- SSD: 512GB.
- OS: Windows Pro edition (exact Windows release not reverified).
- Purchase date: 2026-11-16.
- Delivered; Python 3.12.10, Git, VS Code and project clone configured.
- Tailscale and OpenSSH Server installed; bidirectional Agent-backed SSH and host alias tested. Inbound and outbound connectivity observed in the reboot-test sequence; explicit reboot/no-reload/pre-login conditions and unattended configuration still need confirmation.
- Lenovo driver updates and reboot completed; full graphics validation pending.

## 5. Current Software

- Python
- Visual Studio Code
- Git
- GitHub
- Tailscale
- Windows OpenSSH Server
- RustDesk

PyTorch and the ML development environment have not yet been configured.

## 6. Next Tasks

1. Practise Python-style lists, nested arrays, dictionaries (if supported), and hash-table fundamentals in The Farmer Was Replaced. Implement a list-based hash table if native dictionaries are unavailable or to understand hashing and collision handling.
2. Commit and push the locally tested rule-based chatbot changes.
3. Resume Week 2, Lesson 3: store conversation history as a list of role/content dictionaries, pass history into `generate_response`, retrieve the latest user name, and implement `history` and `clear` commands. This task has not been started.
4. Wrap up the remaining infrastructure acceptance checks: sustained availability, explicit pre-login recovery and Agent persistence, Windows Firewall/Tailnet access restrictions, and mobile SSH/SFTP. Core cross-network remote development, remote desktop, power recovery and exit-node routing are functional; overseas Tailscale and remote desktop access are user-confirmed. Keep optional native RDP, P2P, Wake-on-LAN and authorised subnet routing as separate follow-up tasks. The core infrastructure milestone has been reached; resume the separate ML learning schedule.
5. Begin foundational machine learning lessons.

## 7. Development Log

### 2026-12-24 — Overseas Remote-Access Acceptance

**User-confirmed:** During overseas travel, Tailscale connectivity and RustDesk remote desktop to the UK-based ML server both operated smoothly. This advances the project from a mobile-hotspot simulation to a real-world international remote-office workflow. Cross-border SSH, exit-node egress, throughput, latency and continuous uptime were not independently measured during this session.

**Next action:** Retain the working infrastructure while travelling. Resume the remaining reliability and least-privilege checks when convenient, then return to the chatbot conversation-history lesson and ML fundamentals.

### 2026-12-20 — Unattended Power Recovery, Remote Desktop & Cross-Network Acceptance

**Power management:** Windows event logs showed system-idle sleep during three overnight interruptions, rather than an observed unexpected-shutdown event. The battery report showed AC during recorded active periods. Verified that the AC sleep, unattended sleep and hibernation timers were disabled and that lid closure takes no action on AC. Battery-side settings were left unchanged. Extended-idle and overnight reliability still require explicit acceptance.

**Firmware recovery:** Located and enabled BIOS Instant Boot. A shutdown and external-power reconnection test successfully started the ML server and restored Tailscale and exit-node functionality. While off, the exit node did not forward traffic even though the client briefly displayed a green status indicator; fresh external IP checks confirmed traffic recovery after startup. This establishes power-attachment boot, not a guarantee of recovery from all outages.

**Remote desktop:** Confirmed that the ML server has a Windows Home edition and cannot host native RDP. Installed RustDesk and tested direct IP remote desktop over Tailscale. RustDesk, Windows OpenSSH Server and Tailscale were verified as running with automatic startup. The client successfully reached the RustDesk listening service and controlled the server. Detailed pre-login recovery and effective allowlist/firewall scope remain to be verified.

**Cross-network tests:** Used a mobile hotspot for the portable development laptop while the ML server remained on a separate wired network. Non-interactive SSH returned the expected remote hostname, the remote desktop TCP test succeeded via Tailscale, and actual RustDesk control was user-confirmed. Exit-node use on both mobile and laptop clients was verified by matching the server's public egress. The default Tailscale DISCO ping timed out during one test despite successful subsequent application traffic; the exact cause and transport path remain undetermined.

**Known issue and deferred work:** The iPhone hotspot temporarily lost connectivity for a connected device while an exit node was in use; similar upstream reports exist ([#15352](https://github.com/tailscale/tailscale/issues/15352), [#13305](https://github.com/tailscale/tailscale/issues/13305)). Causality on these devices remains unconfirmed. Ethernet Wake-on-LAN feasibility was assessed, but the Windows wake-authorisation command failed and no physical wake test was completed. Subnet routing was deferred rather than advertising a shared accommodation network without authorisation. A Raspberry Pi can later serve as a dedicated management node.

**Additional devices and identities:** Reviewed device enrolment, external-user invitations and the distinction between tailnet membership and registration of an individual node. An invited account's device was not yet visible in the intended tailnet; successful enrolment remains unverified.

**Verification boundary:** Core remote access is functional. Long-term stability, explicit pre-login SSH/RustDesk and SSH Agent recovery, final access-control validation, mobile SSH and optional native RDP are not yet fully accepted. New records intentionally omit personal account details, network addresses, machine-specific identifiers and credentials.

### 2026-12-16 — ML Server Power Management & Mobile Tailnet Integration

**Trigger:** The user observed that Tailscale and VS Code Remote SSH were unreachable while the ML server appeared to be in standby. Pressing the physical power button restored the server's online status in the mobile app. This supports the sleep-related explanation but no corresponding event-log evidence was collected.

**Power configuration verified:** The ML server supports S3 sleep, S4 hibernation and Fast Startup; S0 Modern Standby and hybrid sleep are unavailable. The active Balanced plan was configured to prevent idle sleep on AC, prevent unattended idle sleep after an unattended wake, turn off the display after five minutes and take no action on lid closure. The initial unattended timeout alias failed; setting GUID `7bc4a2f9-d8fc-4469-b07b-33eb785aaca0` succeeded with exit status 0. The local alias is `UNATTENDSLEEP`. Readback confirmed AC sleep and unattended sleep timeouts of 0 seconds, display timeout of 300 seconds and lid action 0. Battery settings were not modified: normal sleep 600 seconds, unattended sleep 120 seconds, display timeout 180 seconds and lid-close sleep. The existing power-button sleep action and three-hour hibernate-after-sleep setting were retained on both AC and DC.

**Mobile connectivity verified:** Installed Tailscale on an authorised iPhone, joined the existing Tailnet and confirmed the connected device listing. The ML server received ten of ten Tailscale ping replies via London DERP (77–400 ms; mean 140.7 ms). Direct P2P was not established and the cellular-only condition was not explicitly confirmed. Exit node remains unselected; no mobile SSH key, service-level access or mobile remote desktop has been configured.

**Verification boundary:** Power settings have been read back but extended idle, overnight, lid-close and explicit post-reboot availability tests remain pending. No claim of uninterrupted availability or protection from power failure, automatic restart or network outage is made. Mobile SSH/SFTP authorisation, cellular testing and least-privilege Tailnet access remain pending. No new account identifiers or network addresses are recorded.

**Next action:** Leave the ML server connected to power and locked overnight with adequate ventilation. Confirm availability from the mobile client and test TCP 22, SSH and VS Code Remote SSH from the ThinkPad the following day. Continue with mobile SSH setup and native RDP as planned; retain Dec 23 as the infrastructure target.

### 2026-12-16 — VS Code Remote SSH & Remote Python Execution

**Completed and verified:** On the ThinkPad, confirmed VS Code 1.148.0, OpenSSH 9.5 and Remote - SSH 0.128.0. Existing public-key SSH access through the ML server alias succeeded. Connected through the Remote - SSH extension, selected Windows as the target platform, and observed VS Code Server deployment followed by the connected SSH status.

Opened a remote PowerShell terminal and confirmed the ML server hostname, Windows account, user profile and working directory. Python 3.13.7 and Git 2.51.0.windows.2 were available remotely. NVIDIA diagnostics reported the RTX 4060 Laptop GPU, 8188 MiB total VRAM, 404 MiB in use, 35°C, 2 W and 0% utilisation (single observation); CUDA UMD version 13.5 was reported by the driver. This is hardware detection, not a CUDA or PyTorch computation test.

**Remote file and execution acceptance:** Opened the remote SFTP test directory and created a disposable Python script in VS Code. Executed the script with the remote Python interpreter; it reported the ML server hostname, executable, working directory and script location as expected. An independent SSH command calculated SHA-256 for the saved remote script. The visible hash prefix matched the remote VS Code terminal's hash; the first output was truncated, so full hash equality for this script was not established. This does not affect the verified remote file creation and execution. Full SHA-256 acceptance for the earlier SFTP test files remains verified.

**Verification boundary:** ThinkPad-to-ML-server remote development is verified using a disposable script. Reverse VS Code Remote SSH, formal project-folder edits, Python environment isolation, remote extension installation and actual GPU computation have not yet been tested. Tailnet least-privilege policy and final reboot/power acceptance remain pending.

**Next action:** Configure native RDP to the Windows 11 Pro ThinkPad from the ML server, keeping NLA and appropriate Windows Firewall protections. Then select a supported remote desktop alternative for the Windows Home host. Preserve the Dec 23 infrastructure deadline and the separate long-term ML learning plan.

### 2026-12-14 to 2026-12-16 — SFTP File Transfer & Integrity Verification

**Completed and verified:** Established SFTP sessions from both devices using their respective SSH host aliases. Uploaded a 31-byte text file from the ThinkPad to the ML server and downloaded a 29-byte text file in the opposite direction. Both remote and local directory listings confirmed both files. From the ML server, created a disposable remote directory on the ThinkPad, uploaded and renamed a test file, listed the renamed file, and removed the test file and directory.

**Integrity acceptance:** Computed SHA-256 hashes on both hosts. Each of the two test files had an identical full hash on both devices; both transfers passed the integrity check. Final matching output was supplied on Dec 16.

**Troubleshooting:** An initial SFTP attempt used the client alias belonging to the other device and failed hostname resolution. Using the correct reverse alias restored access. No DNS or SSH configuration change was necessary.

**Verification boundary:** Basic bidirectional SFTP access, file transfer and file management are verified. Large-file performance, interrupted-transfer recovery, restricted-directory access and unauthorised-source enforcement have not been tested. The dedicated ThinkPad firewall rule still requires final ActiveStore evidence; Tailnet policy remains allow-all by the user's decision.

**Next action:** Configure VS Code Remote SSH on the ThinkPad, connect to the Windows ML server and verify a remote terminal, project-folder access, a disposable file edit and remote Python/GPU diagnostics. Do not mark VS Code Remote SSH complete until tested. Continue with the revised remote desktop and recovery schedule; the Dec 23 infrastructure deadline is unchanged.

### 2026-12-14 — ThinkPad SSH Authentication & Bidirectional Regression

**Completed and verified:** Inspected the ThinkPad SSH configuration, account-specific effective settings, administrator authorisation-file ACL and client private-key ACL. Created an SSH configuration backup with matching SHA256 hashes, exported a firewall policy backup (352,256 bytes), and verified the original configuration syntax. Both live SSH authentication tests succeeded: Agent-backed public-key login returned the expected hostname with exit status 0, while a password-only attempt was rejected with Permission denied (publickey). Both devices now advertise publickey only.

**Firewall and regression:** The ThinkPad's original OpenSSH rule was Private, TCP 22, with unrestricted remote addresses and interfaces; Tailscale is Private and the observed physical Wi-Fi is Public. The prescribed symmetric rule restriction is pending final ActiveStore address/interface output. ThinkPad-to-ML-server TCP 22 and non-interactive SSH succeeded in the latest transcript; the reverse direction was reported successful by the user. This does not establish exclusive source access. The user explicitly retained the Tailnet allow-all policy for now.

**Next action:** Confirm the ThinkPad effective firewall filters and proceed with bidirectional SFTP upload/download and SHA256 integrity checks using disposable test files, followed by VS Code Remote SSH. Tailnet least-privilege enforcement, independent account/forwarding negative tests, and full unattended recovery acceptance remain pending.

### 2026-12-14 — ML Server Firewall Rule Hardening

**Completed and verified:** All three Windows Firewall profiles are enabled with default inbound Block and outbound Allow. Exported a timestamped firewall policy backup (561,152 bytes). Audited potential TCP 22 inbound allow rules, including application, service, port, address and interface filters. Identified overlapping Tailscale-In rules for the local Tailscale IPv4 and IPv6 addresses, allowing any protocol and port. Other application/system rules were not modified.

Restricted the existing OpenSSH-Server-In-TCP rule in PersistentStore to the Private profile, Tailscale interface and the authorised peer's Tailscale IPv4 address. ActiveStore output confirmed the intended effective rule, with TCP 22 and the original enabled inbound allow action preserved. From the authorised peer, TCP 22 connectivity and non-interactive SSH hostname execution succeeded.

**Verification boundary:** This verifies the dedicated OpenSSH rule and permitted-source regression test, not exclusive network access. Overlapping Tailscale-In rules remain enabled; application/package rules with ambiguous filters have not been fully resolved. No unauthorised-source negative test or firewall backup restore test has been performed. Tailnet grants must be reviewed and tested before claiming peer-exclusive SSH access.

**Tailnet policy decision:** The admin console screenshot confirms an allow-all grant (`src: ["*"]`, `dst: ["*"]`, `ip: ["*"]`). The user could not locate the JSON editor and explicitly chose to retain the current policy temporarily. No Tailnet policy changes were made. Device-level least-privilege enforcement and unauthorised-source testing remain pending; do not treat the dedicated Windows Firewall rule as exclusive SSH access.

**Revised next action:** Complete the ThinkPad SSH authentication and dedicated firewall rule checks first, then prioritise SFTP (Dec 15), VS Code Remote SSH (Dec 16), native RDP on Windows Pro (Dec 17), a Windows Home remote desktop alternative (Dec 18), and power/restart validation (Dec 19). Assess authorised subnet routing and exit node on Dec 20, mobile access and best-effort P2P/Wake-on-LAN on Dec 21, and return to Tailnet least-privilege policy and final acceptance on Dec 22. These are revised planning targets, not verified completions. The Dec 23 deadline remains unchanged.

### 2026-12-12 to 2026-12-13 — ML Server SSH Authentication Hardening

**Completed and verified:** Inspected the ML server's SSH configuration, account membership, private-key permissions and shared administrator authorisation-file ACL. The authorisation file grants full control to SYSTEM and Administrators only; no ACL changes were made. Created a timestamped configuration backup and confirmed that the original and revised configurations pass `sshd -t` (exit code 0). Used `sshd -T -C` to verify the effective configuration for the intended account, including the administrator authorisation-file override.

Configured public-key-only authentication, disabled password authentication and agent forwarding, restricted SSH login to the intended local account, reduced MaxAuthTries to 3 and retained TCP forwarding for remote development. After service reload, a new Agent-backed SSH session returned the expected hostname with exit status 0. A password-only negative test reached the server but was rejected with `Permission denied (publickey)`; both live traces advertised only publickey. The server host key remained unchanged.

**Network inspection:** The existing SSH allow rule is enabled for the Private profile, with unrestricted source addresses and interfaces. The Tailscale interface is Private and the observed physical network interfaces are Public. This does not establish the complete firewall policy.

**Pending:** Audit active inbound firewall rules and restrict SSH access to authorised Tailscale sources; apply corresponding SSH security configuration on the ThinkPad; review Tailnet grants and account privileges. Independent negative tests of the account allowlist, agent forwarding and firewall scope remain pending. Preserve local administrator recovery and the configuration backup. SFTP and VS Code Remote SSH are not yet tested.

### 2026-12-09 to 2026-12-10 — SSH Agent, Host Aliases and Unattended Access

**Completed and verified:**

- Enabled `ssh-agent` automatic startup on both PCs and added each independent `id_ed25519_remote` private key using `ssh-add`. Verified each Agent fingerprint against its corresponding public key; the two identities are distinct.
- Configured SSH client host aliases `ml-server` (ThinkPad to ML server) and `thinkpad` (reverse), with explicit identity selection, public-key authentication, agent forwarding disabled, and keepalive settings.
- Verified both directions with `ssh -v -o BatchMode=yes <alias> hostname`. Logs show `explicit agent`, successful public-key authentication, matching known host keys, expected remote hostnames and exit status 0. Both connections negotiated `curve25519-sha256`, `ssh-ed25519` host authentication and `chacha20-poly1305@openssh.com`.
- On the ML server, confirmed Tailscale, sshd, ssh-agent, DHCP, DNS Client and WLAN AutoConfig running with automatic startup. Ethernet was active. Tailscale preferences showed `WantRunning: true`, `LoggedOut: false` and `ForceDaemon: true` after unattended mode was enabled.
- ML server sign-out test succeeded: Tailnet reachable, TCP 22 reachable, and non-interactive SSH command returned the expected hostname while the local desktop session was signed out. All ten Tailscale ping attempts received replies through London DERP (24–43 ms); direct P2P was not established.
- During subsequent reboot-test sequences, successful inbound SSH and outbound Agent-backed authentication were observed on both devices; the original Agent fingerprints remained available and the expected hostnames were returned.

**Troubleshooting:** Initial ML server reboot test showed the node offline, Tailscale ping timeouts and TCP 22 failure. Current service/Internet diagnostics and the later sign-out and connection tests succeeded. The root cause of the initial outage is not established; startup delay is only a hypothesis.

**Verification boundary:** Terminal output confirms successful connectivity and Agent-backed authentication, but does not independently establish the exact reboot, pre-desktop-login or no-key-reload conditions. Confirm these explicitly for both devices, along with ThinkPad unattended settings and power management. Remote restart initiated through SSH, cross-network recovery, and sleep/lid behaviour have not yet been verified. Password and keyboard-interactive authentication remain advertised by both servers; no security hardening changes have been made. No new private keys, fingerprints, account identifiers or IP addresses are recorded in this update.

**Schedule adjustment (Dec 10):** SSH Agent/aliases completed and unattended/restart testing advanced ahead of the original order. Prioritise outstanding security checks and power/recovery validation, then remote desktop, SFTP and VS Code Remote SSH. Aim to retain the Dec 15 core milestone and Dec 22 final acceptance, with Dec 23 as the completion deadline. Allow up to four hours for the catch-up session; P2P, Wake-on-LAN and authorised subnet routing remain conditional on external constraints.

**Next action:** Read-only inspection of both `sshd_config` files, effective authentication settings, administrator authorization-file ACLs, SSH firewall filters and existing Tailnet grants. Preserve password fallback and local recovery access until changes are tested one host at a time. Update the separate English setup tutorial after the relevant steps are verified.


### 2026-12-07 — SSH Public-key Authentication (Day 1)

**Completed:** Inspected both Windows accounts, existing keys, SSH services and server configuration. Generated independent `id_ed25519_remote` key pairs with matching public-key fingerprints; preserved the ML server's existing default key. Both accounts belong to Administrators and both configurations select the shared administrators authorization file. User reported successful bidirectional SSH login with explicit remote identity file, `IdentitiesOnly=yes` and `PreferredAuthentications=publickey`; ThinkPad hostname and account confirmed in supplied remote terminal output. Password fallback remains enabled. Both SSH Agent services were stopped at inspection.

**Device names:** ThinkPad is `Thinkpad-7042`; ML server is `Laptop-7042`. Tailscale connectivity remains relayed via DERP London; direct connection not established.

**Verification boundary:** Final ACL listings and reverse-direction terminal transcript were not supplied; bidirectional success is user-reported. Shared administrator authorization and least-privilege review remain pending.

**Next action (Dec 8):** Configure SSH Agent on both devices, load the independent remote keys, configure SSH client host aliases and verify login without repeatedly entering the private-key passphrase. Keep password fallback until recovery and access policies are reviewed.


### 2026-12-06 — Remote Infrastructure Sprint Plan

**Status:** Planning session. Existing ED25519 user key pair discovered on one PC; device identity, key purpose and administrator membership remain to be checked. No new keys or configuration changes verified today.

**Objective:** By 23 December 2026, establish a secure, reliable personal remote development and device management network using the existing two Windows PCs and optionally a mobile client.

**Schedule:** 7–22 December inclusive, 2 hours of practice daily (16 days, 32 hours). Core remote development target: 15 December. Final acceptance testing: 22 December. This is a temporary infrastructure sprint, not a replacement for the long-term ML learning schedule.

| Date | Planned task |
|---|---|
| Dec 7 | Inspect existing keys and server permissions; generate separate ED25519 user keys and verify bidirectional public-key authentication. |
| Dec 8 | Configure SSH Agent and host aliases. |
| Dec 9 | Review Tailnet grants/ACLs, Windows firewall rules and account privileges; retain password fallback until key access is verified. |
| Dec 10 | Configure Tailscale unattended mode, automatic networking and power settings. |
| Dec 11 | Test remote restart and reconnection without local login. |
| Dec 12 | Configure and test native RDP on Windows Pro. |
| Dec 13 | Configure remote desktop on Windows Home using a suitable alternative or licensed edition upgrade. |
| Dec 14 | Test bidirectional SFTP and file access permissions. |
| Dec 15 | Configure VS Code Remote SSH and verify remote project editing and execution. |
| Dec 16 | Diagnose NAT, UDP and DERP relay connectivity; investigate direct P2P. |
| Dec 17 | Study subnet routing, CIDR and IP forwarding. |
| Dec 18 | Configure and test a subnet router for an explicitly authorised physical LAN. |
| Dec 19 | Configure an exit node and verify the public IP and traffic routing. |
| Dec 20 | Join an authorised mobile device and test SSH and remote desktop. |
| Dec 21 | Assess Wake-on-LAN support, BIOS, network adapter and power states. |
| Dec 22 | Perform cross-network acceptance tests, recovery checks and documentation. |

**Acceptance criteria:** Verify SSH public-key login, remote desktop control, bidirectional file transfer, VS Code remote development, unattended restart/reconnection, authorised remote LAN access, exit-node routing, mobile access and least-privilege access controls. Test from a separate physical network, such as a mobile hotspot.

**Constraints:** Direct P2P and Wake-on-LAN are best-effort objectives dependent on network and hardware support. Subnet routing is limited to networks owned or explicitly authorised by the user; avoid advertising shared university, accommodation or hotel networks without permission. Check overlapping subnet addresses and gateway availability. Cross-border connectivity is not guaranteed. No new hardware purchase is required for this sprint.

**Next action:** Resume SSH key and administrator/configuration checks on both PCs. Preserve existing keys and working password access. Mark tasks complete only after verification. PyTorch/CUDA setup and the deferred chatbot conversation-history lesson remain separate subsequent tasks.

### 2026-12-01 — Remote Development Infrastructure

**Objective:** Establish a bidirectional remote development channel between the portable ThinkPad and the NVIDIA GPU laptop.

**Completed and verified:**

- Installed/configured the ThinkPad development environment, cloned the GitHub repository, and tested the chatbot.
- Installed Lenovo driver updates and successfully rebooted; full graphics functionality has not yet been reverified.
- Joined both Windows PCs to the same Tailscale network. Bidirectional connectivity and TCP port 22 tests succeeded.
- Verified DERP London relay connectivity with observed round-trip latency of approximately 27–34 ms. Direct P2P connectivity was not established.
- Confirmed OpenSSH Server running on both PCs; automatic startup of SSH and Tailscale was verified on the ThinkPad.
- Verified both ED25519 SSH host fingerprints and successfully authenticated with Windows account passwords in both directions.
- Remotely ran Python 3.12.10, Git status and `main.py` on the ThinkPad; the working tree was clean and reported up to date with its tracking branch at the time of testing.
- Remotely queried the GPU laptop using `nvidia-smi`: RTX 4060 series, 8188 MiB VRAM, driver 621.01, 32°C and 0% utilization at the time of measurement. Verified Python 3.13.7 and Git 2.51.0.windows.2. Actual CUDA/PyTorch computation has not been tested.
- Observed Steam Remote Play availability after connecting Tailscale; the actual streaming transport path has not been verified.

**Concepts studied:** Mesh VPN, DERP versus direct P2P, control/data planes, TCP ports, Windows services, SSH host/user keys, SHA-256 fingerprints, password versus passphrase, Tailscale machine/node/auth keys, access control, unattended access, Wake-on-LAN, and PowerShell object pipelines.

**Next remote infrastructure session:** Configure independent ED25519 user key pairs and SSH Agent; review Tailnet and Windows firewall permissions; investigate P2P connectivity; configure unattended mode and verify restart recovery; assess Wake-on-LAN; test SFTP, remote desktop and VS Code Remote SSH. Windows 11 Home cannot host native RDP; choose an alternative or a licensed edition upgrade. Subsequently configure and test PyTorch GPU computation.

**Learning track:** Week 2 Lesson 3 remains deferred; resume the previously planned data structures practice and conversation-history task separately.

### 2026-11-25 — Rule-based Chatbot

**Completed:** Locally implemented and tested rule-based chatbot responses and function return values. GitHub progress log is readable.

**Pending:** Source-code push verification, SSH security configuration and remote connection testing. Hardware setup status has not been reverified.

**Next learning topic:** Data structures practice in The Farmer Was Replaced, followed by Week 2 Lesson 3 (conversation history and context management). The user has explicitly deferred implementation of Lesson 3 until after this practice.

## 8. Instructions for Future Sessions

At the beginning of a new project session:

1. Read `progress.md`.
2. Inspect the relevant source files and recent Git commits when available.
3. Identify the latest completed milestone.
4. Continue from the next unfinished task.
5. Update this progress log after completing a meaningful milestone.

Do not mark a task as completed until it has been verified.
