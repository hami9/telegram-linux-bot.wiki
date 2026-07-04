

# 🐧 Telegram Linux Terminal Bot Documentation Wiki

Welcome to the official system documentation wiki for the Telegram Linux Terminal Bot kernel. This comprehensive guide covers the architecture, privilege levels, command manuals, and core configurations.

---

## 📑 Table of Contents

1. [[Overview](https://www.google.com/search?q=%23-1-overview)](https://www.google.com/search?q=%23-1-overview)
2. [[Privilege & Access Control System](https://www.google.com/search?q=%23-2-privilege--access-control-system)](https://www.google.com/search?q=%23-2-privilege--access-control-system)
3. [[System Command Manual (Man Pages)](https://www.google.com/search?q=%23-3-system-command-manual-man-pages)](https://www.google.com/search?q=%23-3-system-command-manual-man-pages)
4. [[Gemini AI Core Architecture](https://www.google.com/search?q=%23-4-gemini-ai-core-architecture)](https://www.google.com/search?q=%23-4-gemini-ai-core-architecture)
5. [[Troubleshooting & Error Logs](https://www.google.com/search?q=%23-5-troubleshooting--error-logs)](https://www.google.com/search?q=%23-5-troubleshooting--error-logs)

---

## 🔍 1. Overview

This bot is an advanced automation and moderation utility for Telegram groups and channels, built using the asynchronous `Pyrogram` framework and powered by Google's `gemini-2.5-flash` model.

The core philosophy of this project is to **completely replace traditional chatbot UI with a pure Linux Command Line Interface (CLI) simulation**. Instead of buttons or generic chat commands, administrators and users interface with the group state using native shell-like syntax.

---

## 🛡️ 2. Privilege & Access Control System

To safeguard group operations, the bot implements a strict 3-tier user privilege architecture. Roles are evaluated dynamically via the Telegram API kernel on every incoming transaction:

### 👑 a) `root` (Superuser)

* **Target:** The absolute creator/owner of the chat framework.
* **Capabilities:** Full system access, alias allocation, channel configuration, system overrides, and structural modification permissions.

### 🛡️ b) `sudoers` (System Administrators)

* **Target:** Promoted channel or group administrators.
* **Capabilities:** Execution of administrative binaries using the `sudo` prefix (e.g., process purging, message clearing, thread moderation).

### 👤 c) `users` (Standard Accounts)

* **Target:** Standard chat members or channel subscribers.
* **Capabilities:** Execution of non-privileged binaries, public asset lookups, custom alias running, and interactive AI queries.

---

## 📖 3. System Command Manual (Man Pages)

### 📌 Identity & Core System

```bash
whoami

```

* **Description:** Queries the system kernel to return the executing account's display name, Telegram UID, and active privilege status (`root`, `sudoer`, or `user`).
* **Privilege Level:** All Users

### 🧹 Interface Maintenance

```bash
clear --terminal

```

* **Description:** Purges the caller's command execution log from the live terminal chat buffer to prevent interface congestion.
* **Privilege Level:** `root` / `sudoers`

### 🧠 Deep Learning Execution

```bash
/ai [query_prompt]
/gemini [query_prompt]

```

* **Description:** Forwards an unprivileged prompt string to the `gemini-2.5-flash` text-generation pipe. Returns answers isolated within highly structured Markdown code/shell blocks.
* **Privilege Level:** All Users

### 📦 Package Shortcuts (Alias Module)

```bash
alias add [shortcut_name] [@user1 @user2 ...]

```

* **Description:** Maps an array of Telegram user handles into a local memory-indexed alias array for rapid deployment.
* **Privilege Level:** `root` / `sudoers`

```bash
alias run [shortcut_name]

```

* **Description:** Instantly parses and prints the user mentions tied to the given shortcut alias, summoning all assigned users to the thread.
* **Privilege Level:** All Users

### 🧹 Process Purging & Security

```bash
sudo userdel -f [@username or raw_id]

```

* **Description:** Generates a forced (`-f`) chat ban sequence against a malicious thread identifier. Can be executed seamlessly via trailing arguments or by replying directly to a target user's message.
* **Privilege Level:** `root` / `sudoers`

---

## 🧠 4. Gemini AI Core Architecture

The embedded AI core is bound to a immutable system instruction layout that governs output parameters:

* All responses are evaluated to maintain a technical, slightly witty Linux systems engineer persona.
* The pipeline supports localized query scaling (e.g., fully responding in Persian if queried in Persian), but must preserve raw system/shell command representations in plain English.
* All textual answers containing blocks of data, logs, or script parameters are forced into native Markdown block outputs.

---

## 🛠️ 5. Troubleshooting & Error Logs

### ❌ Log Entry: `bash: userdel: Permission denied`

* **Root Cause:** The calling identity does not map to the local `sudoers` file (is not a Telegram admin), or the bot binary itself lacks sufficient administrative `Ban Users` clearance inside the group.
* **Mitigation:** Verify chat promotion trees and ensure the bot has permission to delete messages and restrict members.

### ❌ Log Entry: `AI core failed: ...`

* **Root Cause:** The `GEMINI_API_KEY` environmental variable is either corrupted, missing, or the server host IP is failing geolocation clearance tests established by Google AI Studio.
* **Mitigation:** Audit your runtime `.env` structures and confirm server network compliance.

### ❌ Log Entry: `src refspec main does not match any` (Git Deployment)

* **Root Cause:** An explicit `git push` sequence was triggered on a brand new repository branch before any localized state history had been written via a `git commit` sequence.
* **Mitigation:** Run `git add .` followed by `git commit -m "init"` to create history before pushing.

---

## 📢 Community Support & Upstream Tracking

For active system kernel updates, upstream pull requests, or to discuss structural configurations, map your clients to our official community channel:

🌐 **Telegram:** [[@ssh_to_mylinux](https://www.google.com/search?q=https://t.me/ssh_to_mylinux)](https://www.google.com/search?q=https://t.me/ssh_to_mylinux)