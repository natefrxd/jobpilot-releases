<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="JobPilot logo: a dark navy paper plane on a cyan rounded square">
</p>

<h1 align="center">JobPilot</h1>

<p align="center"><strong>A local AI desktop app for Windows</strong> that fills out and submits job applications for you, and pauses to ask when it needs your input.</p>

<p align="center">
  <a href="https://github.com/natefrxd/jobpilot-releases/releases/latest"><strong>Download the latest installer</strong></a>
</p>

---

## What it does

JobPilot runs on your Windows PC. It reads your resume and each job posting, drafts honest answers with AI, fills in the application in your own browser, and stops so you can review it. When it is not sure about an answer, or a site needs you to sign in or finish something by hand, it pauses and asks you instead of guessing.

Local AI is the default: models run on this PC through Ollama, so your resume and answers stay on your machine. Cloud AI is optional and only used if you turn it on and paste your own API key.

## Key features

- **Local AI with a hardware check.** On first launch (and again in Settings), JobPilot looks at your GPU and VRAM, RAM, and CPU, then recommends a model:
  - A GPU with 8 GB or more of VRAM: a 14B model (`qwen2.5:14b`)
  - CPU-only with 16 GB or more of RAM: a 7B or 3B model (`qwen2.5:7b` or `qwen2.5:3b`), sized to fit
  - A very low-end PC: opt-in Cloud AI
- **You can override the recommendation** before anything is downloaded. The chosen Ollama model downloads with a progress bar. The setup wizard can install Ollama for you.
- **Opt-in Cloud AI.** Paste your own API key for an OpenAI-compatible endpoint — OpenAI, Groq, OpenRouter, Anthropic, Gemini, xAI, or a custom base URL and model. Keys are stored in **Windows Credential Manager**, never in a file or in logs. JobPilot shows a clear notice that questions will be sent to that provider.
- **Worker pool** you can set from 1 to 6 concurrent application workers.
- **Signed auto-updates.** The app checks this releases page for a signed manifest, verifies the signature and checksum, and can install the update.
- **Your data stays on your PC.** Resumes, answers, and job data are saved locally. Cloud AI is off unless you opt in.

## System requirements

- Windows 10 or 11 (64-bit)
- Microsoft Edge (included with Windows) or Google Chrome
- An internet connection for job sites and for updates
- **For local AI:** a dedicated GPU with 8 GB+ VRAM, *or* 16 GB+ of RAM for a CPU-only 7B/3B model, plus enough free disk space for the model. The first-run wizard checks your hardware and recommends a fit.
- **For Cloud AI (optional):** your own API key from a supported provider. This is the recommended path on very low-end PCs.

## Install

1. Download the latest installer from **[Releases](https://github.com/natefrxd/jobpilot-releases/releases/latest)**.
2. Run `JobPilot-Setup-….exe` and follow the prompts. Admin rights are not required.
3. If **Windows SmartScreen** or **Smart App Control** says it prevented an unrecognized app from starting, that is expected — the installer is not code-signed yet. Click **More info**, then **Run anyway**.
4. Open JobPilot and finish the setup wizard (hardware check, model or Cloud AI, and your resume).

Already installed? JobPilot will offer signed updates from this page when a new version is available.

## Support

- **Discord support server:** [https://discord.gg/nx3sPRu5VR](https://discord.gg/nx3sPRu5VR)
- **Contact:** tagochi on Discord

## Responsible use

Review what JobPilot is about to submit before you send an application. Follow each job site's terms of use. You are responsible for how you use the app on each site.

---

This repository hosts JobPilot installers, signed update manifests, and support info only.
