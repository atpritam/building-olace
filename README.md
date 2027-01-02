# How I built Olace

**Olace lets you run AI models on your own computer and use them from any of your devices, end to end encrypted.** It is live on iPhone, Android, Windows, macOS, Linux and the web.

Try it: [App Store](https://apps.apple.com/app/olace/id6785191916) · [Google Play](https://play.google.com/store/apps/details?id=app.olace) · [Web app](https://app.olace.app) · [olace.app](https://www.olace.app)

Read the code: [encryption core](https://github.com/Olace-app/olace-e2ee-go) · [my thesis](https://github.com/atpritam/Voice-Assistant)

<p>
  <img src="https://raw.githubusercontent.com/Olace-app/olace/main/assets/1-models.png" width="30%" alt="A model on a computer at home, answering on a phone">
  <img src="https://raw.githubusercontent.com/Olace-app/olace/main/assets/2-files-manage.png" width="30%" alt="The shared folders and installed models of a paired computer, opened on a phone">
  <img src="https://raw.githubusercontent.com/Olace-app/olace/main/assets/3-pairing.png" width="30%" alt="The encryption numbers for a paired computer">
</p>

## The problem

A good computer at home can run strong AI models for free, but they stay locked to that one machine. Olace opens them to your phone, laptop and browser, with no VPN, no public address and no open port.

```mermaid
flowchart LR
  D["Phone, laptop or browser"] -->|"same network: direct"| H["Home computer: Olace service and the AI model"]
  D -->|"away from home: encrypted"| R["Relay"]
  R -->|"still encrypted"| H
```

## The hard parts

**The connection has to work without set-up.** You pair a phone with a QR code. On the same network the devices connect directly. Away from home they go through a relay that carries only encrypted messages (X25519, HKDF-SHA256, AES-256-GCM). The encryption code is public.

**Local models call tools they do not need.** I trained an 8 MB model that runs on the device and reads each message before the model answers. I set the pass rule before the final test. On 600 public chat messages and three local models, needless tool calls fell by 26 to 31%, and the right tool was chosen less than two points less often. [Write-up](https://www.olace.app/journal/tool-use)

**Flutter drew at 60 Hz on a 144 Hz Linux screen.** Flutter's Linux embedder gave the engine no timing signal from the screen. I wired Wayland's presentation feedback into the engine. The sixth version of the patch held 143 to 145 frames a second, and Olace's Linux packages ship with it. [Write-up](https://www.olace.app/journal/linux-144hz)

**A voice has to know how to say 1990.** Rules list the ways a number, date or word can be read, and an 11.6 MB model I trained picks one. On 1,795 held-out examples the right reading of ambiguous text rose from 73.5% to 91.9%. [Write-up](https://www.olace.app/journal/reading-aloud)

## What I built

- **Apps:** one Flutter codebase for all six platforms, through App Store and Google Play review.
- **Home service:** Go. It manages Ollama, LM Studio and llama.cpp and tunes each model to the computer's hardware.
- **Backend:** Python, FastAPI, PostgreSQL and Redis. Streaming answers, LLM tool use, multi-step research, web search with sources, a Python sandbox, PDFs and slide decks.
- **Olace Bridge:** one local address that speaks the OpenAI and Anthropic APIs, so other AI apps can use remote models on paired computers.
- **Sync:** conversations follow you across devices, and only your devices can read them.
- **The business side:** subscriptions on the web and in both phone stores, the website and the documentation.

## How I work

I work with AI coding agents. I decide what gets built, try ideas, drop what fails and test what stays. The code has about 2,500 test files. I answer for all of it.

My thesis shows the same habit on a small scale. It is a voice assistant that finds what a customer wants with rules, sentence embeddings and a language model. On 600 test queries it got 97% right at 31 ms on average. A small language model alone got 87% at 279 ms. Before that I wrote a [programming language and compiler](https://github.com/atpritam/HorizonLang) from scratch in C++.

## What you can check

- The app is live, so you can install it today.
- The encryption core is public, with a [white paper and test vectors](https://github.com/Olace-app/transparency). The rest of the Olace code is private.
- [How I build with agents](agents.md).

Write to me: [pritam@olace.app](mailto:pritam@olace.app) · [LinkedIn](https://www.linkedin.com/in/atpritam)
