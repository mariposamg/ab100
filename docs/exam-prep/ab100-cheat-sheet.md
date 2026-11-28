# AB-100 Cheat Sheet

> Aligned to the AB-100 skills measured as of **November 16, 2026**. Canonical objectives:
> [`ab100-exam-objectives.md`](../ab100-exam-objectives.md). Practice items:
> [`ab100-practice-question-bank.md`](ab100-practice-question-bank.md).

## Exam at a glance

| Item | Value |
| --- | --- |
| Domains and weights | Plan **35-40%**, Design **30-35%**, Deploy **20-25%** |
| Change since the July 2026 version | Plan and Design went up; Deploy went down from 40-45% |
| Passing score | 700 |
| Certification | Agentic AI Business Solutions Architect Expert (needs AB-100 plus one prerequisite associate certification) |
| Prerequisite watch-out | Azure AI Engineer Associate (AI-102) is **NO LONGER** on the list |
| Practice assessment | Free, on AI Skills Navigator: <http://aka.ms/AB100-PA> |
| Languages | 13, including French |

**Study priority:** spend roughly 40% of your time on Plan, 35% on Design, and 25% on Deploy.

## Plan (35-40%)

### Cloud Adoption Framework AI adoption phases

| Phase | What happens there |
| --- | --- |
| AI strategy | Business outcomes, use cases, executive sponsorship, AI decision tree |
| AI plan | Turn use cases into a production plan; assess skills; build proofs of concept |
| AI ready | Fit AI workloads into the Azure landing zone |
| Govern AI, Secure AI, Manage AI | Continuous processes; revisit strategy, plan, and ready as needed |

### AI Center of Excellence (CoE)

- Responsibilities: define AI strategy, develop AI skills, lead pilots, define and enforce standards, run intake and
  prioritization, build reusable assets, and measure outcomes.
- Needs executive sponsorship and a named leader.
- If a Cloud CoE already exists, integrate AI into it. Create a standalone team only when existing teams cannot
  support AI or critical risks exist.
- Start centralized, then evolve to an advisory model as maturity grows.

### Extend Microsoft 365 Copilot or build a custom agent

| Choose | When |
| --- | --- |
| Declarative agent | Work happens in Microsoft 365 apps; Copilot orchestrator and models are enough; inherit Microsoft 365 compliance and RAI; low-code |
| Custom engine agent | Custom orchestration or models, proactive messaging, group collaboration, channels outside Microsoft 365; you own compliance and hosting |

### Multi-agent in Copilot Studio

| Choose | When |
| --- | --- |
| Child agent | Same team owns it; ships with the parent; no separate publishing, settings, or ALM; no reuse |
| Connected agent | Different team owns it; published on its own channels; reused by more than one agent; its own model or ALM |
| A2A connection | The agent runs outside Copilot Studio and exposes the Agent2Agent protocol |

- Consider splitting into connected agents at roughly 30 to 40 tools, topics, and agents in one agent.
- Connected-agent delegation supports one level only.

### Customize the model: prompt, retrieval, or fine-tune

| Technique | Best for |
| --- | --- |
| Prompt engineering | First step; instructions and few-shot examples |
| Retrieval (RAG) | Facts that change; grounding on company content |
| Fine-tuning | Stable style, tone, format, or schema; shrinking long few-shot prompts; distilling to a smaller model |
| Small language model (for example Phi) | Narrow tasks, offline or on-device (Foundry Local), data that must stay local, low latency |

### Model router (Microsoft Foundry)

| Routing mode | Picks | Fits |
| --- | --- | --- |
| Balanced (default) | Most cost-effective model within a small quality range | Most workloads |
| Quality | Highest-quality model, ignores cost | Legal review, medical summaries, complex reasoning |
| Cost | Most cost-effective model within a wider quality range | High-volume classification, simple Q&A |

### Cost and value

- Build, buy, or extend: prefer prebuilt features (for example, Copilot in Dynamics 365 Customer Service for case
  summaries and email drafts) when they meet the requirement.
- Savings calculator on the Copilot Studio agent **Analytics** page gives an ROI figure with no data engineering.
- Prompts in prompt builder live in a prompt library that supports ALM, role-based access control, and sharing.

## Design (30-35%)

### Language understanding in Copilot Studio

| Option | Use when |
| --- | --- |
| Generative orchestration (default) | Multi-intent utterances, chaining tools, topics, and knowledge |
| Built-in NLU (classic) | Simple, deterministic routing with trigger phrases |
| NLU+ (classic) | Large enterprise agents needing high accuracy; requires a Dynamics 365 Contact Center license |
| Conversational language understanding (CLU) | Classic orchestration plus more languages, industry vocabulary, or same-type entity extraction |

### Copilot Studio building blocks

| Need | Use |
| --- | --- |
| Agent acts on an external event with no user | Event trigger (requires generative orchestration; uses author credentials) |
| Answer from knowledge when no topic matches | Conversational boosting topic (generative answers node) |
| Last resort when nothing matches | Fallback topic, then Escalate |
| Topic must answer from one specific source | Generative answers node with its own source (overrides agent-level knowledge) |
| Fixed JSON output or tight format control | Prompt tool |
| Same steps in the same order every time | Agent flow |
| UI automation with no API | Computer use (hosted browser is for experimentation, not production) |
| External tools over a standard protocol | MCP server, Streamable transport (SSE is no longer supported) |

### Microsoft Foundry Tools for documents

| Tool | Fits |
| --- | --- |
| Azure Content Understanding | Varied or unstructured layouts, zero-shot from field descriptions, confidence scores and grounding |
| Azure Document Intelligence | Structured documents with common templates; prebuilt or custom models trained on labeled samples |

### Power Platform Well-Architected pillars

Reliability, Security, Operational Excellence, Performance Efficiency, and **Experience Optimization** (unique to Power
Platform; covers conversational UX design).

### Sales agent in Microsoft 365 Copilot

- Supports Dynamics 365 Sales and Salesforce.
- Microsoft 365 Copilot license plus CRM access: CRM data plus Microsoft Graph grounding (email, meetings, chats).
- Dynamics 365 Sales Enterprise or Premium without Microsoft 365 Copilot: CRM data only.

## Deploy (20-25%)

### Monitor and test

- Application Insights: connect from **Settings** > **Advanced**; query with KQL; filter test traffic with the
  `designMode` custom dimension.
- Agent evaluation test methods: text match (exact or partial), similarity (same meaning, different words), and
  quality (relevance, groundedness, completeness, abstention).
- Evaluations can run from REST APIs or connectors inside CI/CD pipelines.

### ALM for Copilot Studio agents

- Package agents in a custom solution; export managed for test and production; automate with pipelines.
- Code-first option: Copilot Studio extension for Visual Studio Code with Git reviews.
- **NOT** solution-aware (configure per environment): Application Insights settings, manual authentication, Direct
  Line and web channel security, deployed channels, sharing, and the connections behind connection references.
- Import custom connectors before the connection references and the agent solution.

### Security, governance, and compliance

| Need | Use |
| --- | --- |
| Detect indirect prompt injection in third-party content | Prompt Shields, content in the `documents` field (never send the system prompt) |
| Govern connectors, channels, knowledge sources, unauthenticated agents | Power Platform data policies (tenant, environment group, or environment; **NOT** per user) |
| See who used Copilot, when, and which resources it accessed | Microsoft Purview Audit (`CopilotInteraction`) |
| Read the text of prompts and responses | Microsoft Purview eDiscovery or DSPM for AI |

## Sources

- [AB-100 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ab-100)
- [CAF AI adoption: plan](https://learn.microsoft.com/azure/cloud-adoption-framework/ai/plan)
- [Establish an AI Center of Excellence](https://learn.microsoft.com/azure/cloud-adoption-framework/ai/center-of-excellence)
- [Compare declarative and custom engine agents](https://learn.microsoft.com/plugins/agents-overview)
- [Add other agents overview](https://learn.microsoft.com/microsoft-copilot-studio/authoring-add-other-agents)
- [Fine-tuning considerations](https://learn.microsoft.com/azure/ai-foundry/openai/concepts/fine-tuning-considerations)
- [What is Foundry Local?](https://learn.microsoft.com/azure/foundry-local/what-is-foundry-local)
- [Deploy and configure model router](https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-configure)
- [Design effective language understanding](https://learn.microsoft.com/microsoft-copilot-studio/guidance/language-understanding)
- [Event trigger overview](https://learn.microsoft.com/microsoft-copilot-studio/authoring-triggers-about)
- [Connect to an existing MCP server](https://learn.microsoft.com/microsoft-copilot-studio/mcp-add-existing-server-to-agent)
- [Computer use](https://learn.microsoft.com/microsoft-copilot-studio/computer-use)
- [Choose the right Foundry Tool for document processing](https://learn.microsoft.com/azure/ai-services/content-understanding/choosing-right-ai-tool)
- [Power Platform Well-Architected](https://learn.microsoft.com/power-platform/well-architected/what-is-power-well-architected)
- [Set up Sales agent in Microsoft 365 Copilot](https://learn.microsoft.com/microsoft-sales-copilot/set-up-sales-chat)
- [Agent-level telemetry with Application Insights](https://learn.microsoft.com/microsoft-copilot-studio/advanced-bot-framework-composer-capture-telemetry)
- [Establish an ALM strategy](https://learn.microsoft.com/microsoft-copilot-studio/guidance/alm)
- [Prompt Shields quickstart](https://learn.microsoft.com/azure/ai-services/content-safety/quickstart-jailbreak)
- [Configure data policies for agents](https://learn.microsoft.com/microsoft-copilot-studio/admin-data-loss-prevention)
- [Data protection and auditing for Microsoft Copilot](https://learn.microsoft.com/copilot/plan/architecture-data-protection-auditing)
