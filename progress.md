# Text Chatbot ML — Project Progress

**Project:** textChatboxML  
**Repository:** https://github.com/legion7042-stack/textChatboxML  
**Started:** November 2026  
**Target completion:** June 2027  
**Last updated:** 2026-12-07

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

### In Progress

- [x] Maintain `progress.md` through the latest verified milestone.
- [x] Generate independent ED25519 remote-access user keys and test bidirectional public-key login.
- [ ] Harden SSH remote access with restricted access policies and configure SSH Agent.
- [ ] Complete remote development using VS Code Remote SSH.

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
- OS: Windows 11 Home.
- Network: Tailscale.
- Remote access: bidirectional OpenSSH password login verified.
- Python: 3.13.7; Git: 2.51.0.windows.2.
- SSH public-key authentication verified by user-reported bidirectional tests; unattended access and CUDA computation remain unverified.

### Portable Development Laptop

- Model: Lenovo ThinkPad X13 Gen 2.
- CPU: Intel Core i5-1145G7.
- RAM: 16GB.
- SSD: 512GB.
- OS: Windows 11 Pro.
- Purchase date: 2026-11-16.
- Delivered; Python 3.12.10, Git, VS Code and project clone configured.
- Tailscale and OpenSSH Server installed; bidirectional SSH tested.
- Lenovo driver updates and reboot completed; full graphics validation pending.

## 5. Current Software

- Python
- Visual Studio Code
- Git
- GitHub
- Tailscale
- Windows OpenSSH Server

PyTorch and the ML development environment have not yet been configured.

## 6. Next Tasks

1. Practise Python-style lists, nested arrays, dictionaries (if supported), and hash-table fundamentals in The Farmer Was Replaced. Implement a list-based hash table if native dictionaries are unavailable or to understand hashing and collision handling.
2. Commit and push the locally tested rule-based chatbot changes.
3. Resume Week 2, Lesson 3: store conversation history as a list of role/content dictionaries, pass history into `generate_response`, retrieve the latest user name, and implement `history` and `clear` commands. This task has not been started.
4. Configure independent ED25519 user keys, SSH Agent, and firewall/Tailnet access policies. Test unattended startup, remote restart, Wake-on-LAN feasibility, direct P2P connectivity, SFTP, VS Code Remote SSH and remote desktop.
5. Begin foundational machine learning lessons.

## 7. Development Log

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
