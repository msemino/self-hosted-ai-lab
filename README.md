<div align="center">

# 🧠🏠 Self-Hosted AI Lab

### A personal, two-node AI system: a 24/7 agent orchestrator with a local-LLM brain, controlled over chat, with on-device voice transcription

**No cloud APIs. No data leaving the house. An always-on mini-PC is the *body*; a GPU workstation is the *brain*. They talk over a private mesh, and the whole thing is driven from a regular messaging app.**

[![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-000000?logo=ollama&logoColor=white)](https://ollama.com)
[![Whisper](https://img.shields.io/badge/Whisper.cpp-CUDA-5A29E4)](https://github.com/ggerganov/whisper.cpp)
[![systemd](https://img.shields.io/badge/systemd-24%2F7%20services-30B6E6?logo=linux&logoColor=white)](https://www.freedesktop.org/wiki/Software/systemd/)
[![Tailscale](https://img.shields.io/badge/Tailscale-mesh%20VPN-242424?logo=tailscale&logoColor=white)](https://tailscale.com)
[![License](https://img.shields.io/badge/License-MIT-3DA639)](LICENSE)

</div>

> **Case study.** This repository documents the *architecture* of a real, always-on system running on my own
> hardware. It is the written design argument — the decisions and the trade-offs — **not the implementation**:
> no IPs, tokens, phone numbers or account names. The components it describes have their own deep-dives:
> [local-agent-orchestrator](https://github.com/msemino/local-agent-orchestrator) (agent + LLM tuning) and
> [whatsapp-voice-transcriber](https://github.com/msemino/whatsapp-voice-transcriber) (the transcription worker, with code).

---

## The idea

I wanted a personal AI assistant that is **always on**, that I can **drive from my phone** (no app to build — just chat), that can **understand voice notes**, and that runs **entirely on hardware I own** — no per-token bills, no audio or messages shipped to a third party.

The trick is splitting it across two machines by their strengths:

| Node | Role | Why |
|---|---|---|
| 🟢 **Mini-PC** (low-power, always on, ~20 W) | **The body** — 24/7 services: agent orchestrator, chat gateways, job queues | Cheap to run forever; stable host for anything that must never sleep |
| 🔴 **GPU workstation** (single 24 GB NVIDIA GPU) | **The brain** — heavy compute: local LLM inference + speech-to-text | Only powered when needed; does the work the mini-PC can't |

They're stitched together over a **private mesh VPN**, so the body can reach the brain as if they were on the same LAN — from anywhere.

---

## Architecture

```mermaid
flowchart LR
    PHONE([📱 My phone<br/>messaging app]) <-->|messages & voice notes| GW

    subgraph BODY [🟢 Mini-PC · always on · ~20 W]
        direction TB
        GW[Chat gateway<br/>WhatsApp + Telegram<br/>local API + token]
        ORCH[Agent orchestrator<br/>24/7 service]
        Q[(Voice-note<br/>queue)]
        GW --> ORCH
        GW --> Q
    end

    subgraph BRAIN [🔴 GPU workstation · 24 GB NVIDIA GPU · on-demand]
        direction TB
        LLM[Local LLM<br/>via Ollama]
        STT[Speech-to-text<br/>Whisper.cpp · CUDA]
    end

    ORCH -->|OpenAI-compatible API<br/>over mesh VPN| LLM
    Q -->|pull queue every few min| STT
    STT -->|transcribed text| GW

    classDef body fill:#064e3b,stroke:#34d399,color:#ecfdf5;
    classDef brain fill:#7f1d1d,stroke:#f87171,color:#fef2f2;
    class GW,ORCH,Q body;
    class LLM,STT brain;
```

**Cerebro/cuerpo (brain/body) split** is the core design decision: the always-on node holds *state and connectivity*, the GPU node provides *capability on demand*. If the GPU box is asleep, the body still answers and queues work for when it wakes — **graceful degradation**, not an outage.

---

## What it does

### 1. Control from chat (no custom app)
The mini-PC runs a **gateway daemon** that owns a messaging session and exposes a tiny **local, token-protected HTTP API**. The security boundary is SSH: from any machine I run `ssh mini-pc "send ..."` / `"read ..."`. So *any* tool — including an AI coding session — can read and send my messages without ever holding my credentials. A parallel Telegram bot lets services push me alerts the same way.

### 2. Voice notes become text — locally
This is the part I like most:

```mermaid
sequenceDiagram
    participant P as 📱 Sender
    participant G as 🟢 Gateway (mini-PC)
    participant Q as 🟢 Queue
    participant W as 🔴 Whisper (GPU node)
    P->>G: voice note
    G->>Q: enqueue audio + sender metadata
    Note over W: watcher pulls the queue<br/>every few minutes
    W->>W: transcribe locally (CUDA, large model)
    W->>G: send labelled text back to my self-chat
    Note over P,W: audio never leaves the house
```

Incoming voice notes (and ones I forward to myself) are queued on the always-on node, transcribed on the GPU box with a local Whisper model, and the **text comes back to my chat, tagged with who sent it** — so I can read long audios instead of listening, and an AI assistant can "hear" them as text. Zero cloud, zero cost.

### 3. A 24/7 agent with a local brain
The orchestrator runs as a persistent service on the mini-PC and uses the **local LLM on the GPU box** (served over the mesh via an OpenAI-compatible endpoint) as its reasoning engine — persistent memory, tool use, reachable from chat.

---

## 🛠️ Tech Stack

| Concern | Choice |
|---|---|
| Always-on host | Low-power mini-PC, Linux, **systemd** services (`Restart=always`) |
| Heavy compute | Single 24 GB NVIDIA GPU workstation, powered on-demand |
| Local LLM | **Ollama** (OpenAI-compatible API) |
| Speech-to-text | **Whisper.cpp** (CUDA build, large model) |
| Networking | **Tailscale** mesh VPN (nodes reachable anywhere, privately) |
| Chat control | Gateway daemon + local token API; `ssh` as the trust boundary |
| Alerts | Telegram bot |

---

## 🧠 Design principles

1. **Brain/body split** — separate *always-on connectivity* from *on-demand capability*. Cheap to keep alive, powerful when it matters.
2. **Graceful degradation** — if the GPU node is off, the always-on node still responds and queues work. Nothing hard-fails because a machine slept.
3. **Local-first / privacy by construction** — audio, messages and reasoning stay on owned hardware. The cloud is an option, never a dependency.
4. **SSH as the security boundary** — services bind to localhost + token; remote access is only via the mesh + SSH, so secrets never travel.
5. **Chat is the UI** — the lowest-friction interface already lives on the phone. No app to build or install.

---

## Why I built it

Most "AI assistant" setups are a thin wrapper over a paid cloud API. I wanted to know how far you get on **consumer hardware you already own**, with **everything private**, running **unattended for months**. This is that system — and the patterns here (brain/body, graceful degradation, local-first) are how I think about deploying AI in general.

---

<div align="center">
<sub>Built and operated in a private lab · mini-PC + a single 24 GB NVIDIA GPU · 100% self-hosted</sub>
</div>
