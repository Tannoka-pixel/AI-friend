# AI-Friend: Self-Hosted Local AI Companion for Discord

A lightweight, privacy-friendly AI companion built in Python for the **FabLab-USTH 6-Week Challenge (2026–2027)**. Inspired by modular open-source virtual companion architectures such as [Project AIRI](https://github.com/moeru-ai/airi), this project focuses on running a responsive Discord bot entirely offline on consumer laptop hardware with zero cloud API costs.

## Developer Information

* **Author:** Nguyễn Khánh Hưng
* **Student ID:** 2510437
* **Programme:** Data Science — Department of Information and Communication Technology (ICT), USTH
* **Project Format:** Individual (Solo) Track
* **Target Hardware:** ASUS TUF Gaming A15 (AMD Ryzen 7 7445HS, 16 GB RAM, NVIDIA GeForce RTX 3050 4 GB VRAM, Windows 11)

## Core Features & Validation Targets

To ensure smooth operation within a strict 4 GB VRAM budget, the prototype is designed around three measurable technical benchmarks:

1. **Local Inference Latency:** Average text response time under **4 seconds** using 4-bit quantised 3B-parameter models via Ollama (e.g., `qwen2.5:3b` or `llama3.2:3b`).
2. **Memory Efficiency:** Peak GPU footprint kept strictly under **3.5 GB VRAM** to prevent out-of-memory crashes.
3. **Runtime Stability:** Zero unhandled exceptions during a **30-minute** continuous Discord chat and interactive text-based mini-game session.

## Planned Repository Structure

```text
AI-friend/
├── docs/               # Weekly reports, system diagrams, and teach-back notes
├── logs/               # Testing logs, bug/error logs, and VRAM/latency benchmarks
├── src/                # Python source code (LLM interface, Discord bot, memory & mini-game)
├── .env.example        # Environment variable template (never commit real tokens)
├── requirements.txt    # Python package dependencies
└── README.md           # Project overview and 6-week progress tracker
