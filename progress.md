# Text Chatbot ML — Project Progress

**Project:** textChatboxML  
**Repository:** https://github.com/legion7042-stack/textChatboxML  
**Started:** November 2026  
**Target completion:** June 2027  
**Last updated:** 2026-11-25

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

### In Progress

- [ ] Maintain `progress.md`.
- [ ] Configure secure SSH remote access.
- [ ] Set up remote development using the new ThinkPad.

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
- Remote access: OpenSSH Server installed and running.
- Security configuration and remote login testing are pending.

### Portable Development Laptop

- Model: Lenovo ThinkPad X13 Gen 2.
- CPU: Intel Core i5-1145G7.
- RAM: 16GB.
- SSD: 512GB.
- OS: Windows 11 Pro.
- Purchase date: 2026-11-16.
- Delivery and setup pending.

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
4. Configure SSH keys and firewall access and test remote development.
5. Begin foundational machine learning lessons.

## 7. Latest Session

**Date:** 2026-11-25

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
