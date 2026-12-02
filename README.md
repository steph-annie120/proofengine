# ProofEngine
**Autonomous 3-Agent Multimodal Content & Case Study Pipeline**

ProofEngine converts raw B2B voice notes, client calls, and transcripts into verified, human-sounding marketing assets—a Case Study, LinkedIn Post, 5-Tweet X Thread, and Newsletter—in under a minute.

Unlike single-prompt AI wrappers that hallucinate metrics and generate robotic copy, ProofEngine separates fact extraction, drafting, and editorial QA across three specialized Gemini-powered agents, outputting a transparent **QA Score** and **Autonomous Changelog** with every run.

🔗 **Live App:** https://steph-annie120.github.io
🎥 **Demo Video:** 

---


## Key Features

* **In-Browser Voice Recorder:** Record voice notes directly inside the app and send them straight into the multimodal audio pipeline without needing external recording tools.
* **Custom Brand Voice:** Select a preset tone or type any custom brand voice profile, dynamically passed into the 3-agent workflow to control style, attitude, and pacing.
* **One-Click `.md` Export:** Download all four generated assets (Case Study, LinkedIn Post, X Thread, and Newsletter) along with the QA score and verdict as a single formatted Markdown file.
* **Local Campaign History:** Automatically saves your last 5 runs in browser `localStorage` so you can reload past campaigns anytime, even after refreshing the page.


## System Architecture

ProofEngine pairs a lightweight, zero-dependency HTML/JS frontend with a dual-branch Make.com orchestration engine powered by Gemini 2.5 Flash-Lite.

    [ Web Frontend (index.html) ]
            │  (POST JSON: input_type, tone, text OR audio_base64 + mime_type)
            ▼
    [ Make.com Custom Webhook ]
            │
            ▼
    [ Dual-Branch Router ]
       ├── Branch 1: Text Transcripts
       │     ├── Agent 1: Research Analyst (Fact & Quote Extraction) ──► [503 Error Handler]
       │     ├── Agent 2: Content Strategist (4-Format Drafting)      ──► [503 Error Handler]
       │     ├── Agent 3: Brand-Voice QA Critic (Human Rewrite + JSON)──► [503 Error Handler]
       │     └── Webhook Response (Structured JSON)
       │
       └── Branch 2: Multimodal Audio (MP3, WAV, M4A, OGG)
             ├── Agent 1: Audio Research Analyst (Inline Base64)      ──► [503 Error Handler]
             ├── Agent 2: Content Strategist (4-Format Drafting)      ──► [503 Error Handler]
             ├── Agent 3: Brand-Voice QA Critic (Human Rewrite + JSON)──► [503 Error Handler]
             └── Webhook Response (Structured JSON)

![ProofEngine Orchestration Architecture](./architecture.png)

---

## 3-Agent Orchestration Design

| Agent | Role | Temperature | Core Responsibility |
| :--- | :--- | :---: | :--- |
| **Agent 1** | **Research Analyst** | `0.2` | Ingests raw audio (via inline Base64) or text transcripts and extracts *only* factual proof: client name, core problem, measurable metrics, and verbatim quotes. Prevents downstream hallucination. |
| **Agent 2** | **Content Strategist** | `0.7` | Takes Agent 1's verified brief and the user's selected Brand Voice to draft four distinct B2B formats: Case Study, LinkedIn Post, 5-Tweet X Thread, and Newsletter (Subject, Preview, Body). |
| **Agent 3** | **Brand-Voice QA Critic** | `0.55` | Audits Agent 2's drafts using a three-lens human editorial framework: strips AI clichés, breaks overly rigid sentence patterns, enforces a strict zero-dash formatting rule, and returns structured JSON containing a `qa_score`, `qa_verdict`, `changelog`, and `final_assets`. |

---

## Engineering & Reliability Highlights

* **Multimodal Dual-Branch Routing:** The frontend encodes uploaded audio files into Base64 payloads with dynamic MIME-type detection. A router inspects `input_type` and directs text vs. audio down isolated execution paths.
* **Zero-Crash Payload Sanitization:** Multi-agent HTTP chains frequently break when an LLM outputs unescaped double quotes, hidden tabs, or raw line breaks inside a JSON string. ProofEngine applies nested `escapeHTML()` and `replace()` sanitization between every agent handoff to guarantee valid JSON payloads.
* **Graceful Error Handling & Rate-Limit Resilience:** Every HTTP agent module across both branches (6 modules total) is wired to a dedicated error-handler route returning a structured `503` JSON fallback response. If an upstream API hits a temporary rate limit (`429`) or timeout, the pipeline handles it gracefully without terminating the scenario.
* **Strict Structured Output Schema:** Agent 3 enforces `responseMimeType: "application/json"` so the frontend reliably parses and renders tabbed assets, tweet cards, and the QA audit card without regex hacks.

---

## Repository Structure

* `index.html` — Complete frontend application (UI, Base64 audio encoder, webhook client, Demo Mode fallback, and tabbed asset renderer).
* `architecture.png` — Visual export of the dual-branch Make.com orchestration and error-handling topology.
* *Note on Security:* The raw Make.com `.json` blueprint is intentionally excluded from this public repository to protect live API credentials and proprietary QA prompt IP.

---

## Future Roadmap
* Direct one-click publishing integrations for LinkedIn, X, and Beehiiv/Substack.
* Automated meeting ingestion via Zoom and Google Meet webhooks.
* Custom brand-voice fine-tuning from historical company newsletters and blog posts.

---

## Hackathon Disclosure & Build Timeline

In the interest of full transparency for hackathon judges, the initial concept and early Make.com workflow prototyping for ProofEngine began prior to December 1, 2026.

All major product features, frontend engineering, and multimodal upgrades in this repository were built and committed during the official hackathon window (December 1–7, 2026), including:

* **Standalone Web Frontend (`index.html`):** Full UI, responsive layout, and live webhook integration.
* **In-Browser Voice Recorder:** Direct microphone capture and Base64 multimodal audio routing.
* **Custom Brand Voice:** Dynamic tone control allowing users to define any custom voice profile on the fly.
* **One-Click `.md` Export:** Bundled Markdown download for all four generated assets and QA telemetry.
* **Local Campaign History:** Client-side `localStorage` caching for reloading recent runs.
* **End-to-End QA & Architecture Polish:** Dual-branch routing refinements, strict formatting enforcement, and full documentation.


---


## Author

**Stephanie E. Ogbonna**  
Communications, Content Lead & AI Automation Specialist  
* GitHub: [@steph-annie120](https://github.com/steph-annie120)
* LinkedIn: [Stephanie E. Ogbonna](https://www.linkedin.com/in/stephanie-e-ogbonna-056766169)


---

## License

This project is licensed under the MIT License.
