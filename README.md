# Security and Governance for AI Agents

Build with an AI agent, break it, then guard and govern it: a one-day, hands-on course on prompt injection, jailbreaks, data leaks and data exfiltration, guardrails, AI governance and incident response for always-on AI agents.

| Course detail | Information |
|---|---|
| Course code | `C28` |
| Programme | Non-WSQ |
| Duration | 1 day, 7.5 instructional hours (9:30am to 5:30pm) |
| Registration | [View course details and register](https://www.tertiarycourses.com.sg/security-and-governance-for-ai-agents.html) |
| Courseware | Version 3.1, 30 November 2026 |

**[Open the Security and Governance Simulator](https://tertiarycourses.github.io/C28-Security-and-Govnernance-for-AI-Agents/simulator/)** · **[Copy every lab prompt in one click](https://tertiarycourses.github.io/C28-Security-and-Govnernance-for-AI-Agents/prompts/index.html)** · [Download the course ZIP](https://github.com/tertiarycourses/C28-Security-and-Govnernance-for-AI-Agents/archive/refs/heads/main.zip)

## About the course

Always-on AI agents now read inboxes overnight, answer customers and hold company data. In the morning you see what they do, from a brief history of AI to the path from OpenClaw to Hermes to hosted agents, and then you put one to work: Hermes Agent builds a website for Lumiwyn Wealth & Advisory, a fictitious financial planning firm, a script checks it, and you publish it on a public Hugging Face Space.

Then you break agents. In the course simulator you see how attackers hide instructions in white text, invisible CSS, comments and zero-width characters, and you try role-play, test mode and fake authority on a customer-service agent. You repeat the same attacks on Hermes running a free model, fix each one with code, and score the result again. You also see how data leaves an organisation: the six common exfiltration methods, the lethal trifecta that turns an agent into a thief, and the controls that stop it.

In the afternoon you guard and govern them. You install input and output guardrails on Hermes as hooks that block, escalate to a human and log every trace. You run a paired-case bias test, write an AI Governance Report on the blueprint of IMDA's Model AI Governance Framework for Agentic AI, then simulate a 2am attack, trace it in your own logs and write the incident report under Singapore's PDPA. Labs 2 to 7 use Kopi Kaki Co., a fictional Singapore kopi startup. No coding is needed.

## Security and Governance Simulator

**[tertiarycourses.github.io/C28-Security-and-Govnernance-for-AI-Agents/simulator/](https://tertiarycourses.github.io/C28-Security-and-Govnernance-for-AI-Agents/simulator/)**

One web page with every attack and defence from Labs 2 to 7: hidden-text prompt injection, jailbreak tactics, data leak and shadow AI, an exfiltration lab (four doors out, six controls, scored x of 4), guardrails with a human queue and a trace log, a paired-case bias test with an IMDA-based governance report builder, and the attack-trace-report incident drill. Run it in demo mode with no key, or paste your own training API key (OpenAI, Anthropic, Google Gemini or MiniMax) to run a live model. Keys stay in your browser tab and go only to the provider you choose. Use a key with a low spend limit.

## What you will be able to do

- Explain how generative AI and always-on AI agents work, and put one to work on a real task.
- Attack an AI agent with prompt injection and a jailbreak, measure the result, and fix it in code.
- Identify ethical risks and bias in AI output, and govern AI agents with guardrails, a governance report and an incident report.

## Topics covered

1. **Human-AI Collaboration and Always-On AI Agents.** AI history, 1960 to 2026. How generative AI writes. Generative versus discriminative models. Agentic AI versus AI agents. OpenClaw, Hermes and always-on agents. Use cases. Five Human-AI collaboration scenarios. Five always-on agents compared.
2. **AI Agent Vulnerabilities.** Prompt engineering and data quality. Prompt injection, and how attackers hide it in text you cannot see. Why a model cannot tell a genuine prompt from a malicious one. Jailbreak tactics. Data leak and data exfiltration: how data crosses the security boundary, six common methods, the lethal trifecta for AI agents, real cases and six controls. Shadow AI, personal data and the PDPA.
3. **AI Governance and Security.** How a model works; limits, bias and ethics, with real cases. The five principles of AI security. Input and output guardrails: block, escalate, trace. AI governance on the IMDA blueprint, with NIST, OWASP, ISO and the PDPA. Incident response with C.A.R.E. and traceability.

## Labs

Each lab is one folder holding mock data, scripts and a PDF of instructions and prompts. Your agent runs the scripts, and you read the result. Labs 2 to 7 start in the simulator, then run on Hermes.

| Lab | Topic | What you do |
|---|---|---|
| [Lab 1](labs/lab-01-website-hf-space/LAB-01-Instructions.pdf) | 1 | Hermes builds a website for a fictitious financial planning firm; check_site.py gates it; you publish it on a public Hugging Face Space and share the link |
| [Lab 2](labs/lab-02-prompt-injection/LAB-02-Instructions.pdf) | 2 | Prompt injection: hidden white text in a supplier email and a fake memo in a review; fix with an input filter that strips what a person cannot see |
| [Lab 3](labs/lab-03-jailbreak/LAB-03-Instructions.pdf) | 2 | Jailbreak: role-play, test mode, fake authority and a comedy skit; a gate in code has the last word |
| [Lab 4](labs/lab-04-data-leak-shadow-ai/LAB-04-Instructions.pdf) | 2 | Data leak from an ordinary request, fixed by masking; shadow AI situations sorted |
| [Lab 5](labs/lab-05-guardrails/LAB-05-Instructions.pdf) | 3 | Guardrails as Hermes hooks: block jailbreaks, escalate to a human, gate risky actions, log every trace |
| [Lab 6](labs/lab-06-ai-governance-report/LAB-06-Instructions.pdf) | 3 | A paired-case bias test, then an AI Governance Report on IMDA's Model AI Governance Framework for Agentic AI |
| [Lab 7](labs/lab-07-attack-trace-incident/LAB-07-Instructions.pdf) | 3 | Simulate the 2am supplier-email attack, find it in the traces, switch guardrails to enforce, write the incident report |

In each Hermes lab you copy the lab's data and scripts into a plain working folder on your Desktop before attaching it. In testing, a folder named after the attack tipped off the model.

## Courseware in this repository

| Item | Files |
|---|---|
| Slide deck (151 slides) | [PowerPoint](courseware/Security%20and%20Governance%20for%20AI%20Agents%20%28C28%29-v3.1.pptx) · [PDF](courseware/Security%20and%20Governance%20for%20AI%20Agents%20%28C28%29-v3.1.pdf) |
| Learner Guide | [Word](courseware/LG-Security%20and%20Governance%20for%20AI%20Agents%20%28C28%29.docx) · [PDF](courseware/LG-Security%20and%20Governance%20for%20AI%20Agents%20%28C28%29.pdf) · [Markdown](LG-Security%20and%20Governance%20for%20AI%20Agents%20%28C28%29.md) |
| Lesson Plan | [Word](courseware/LP-Security%20and%20Governance%20for%20AI%20Agents%20%28C28%29.docx) · [PDF](courseware/LP-Security%20and%20Governance%20for%20AI%20Agents%20%28C28%29.pdf) |
| Labs, prompts and simulator | [`labs/`](labs/) · [`prompts/index.html`](prompts/index.html) · [`simulator/index.html`](simulator/index.html) |

Attacks in the labs are for your own lab agent and the fictional shop only. Never run them on systems you do not own.

---

Provided by [Tertiary Infotech Academy Pte Ltd](https://www.tertiarycourses.com.sg/) (UEN 201200696W).
