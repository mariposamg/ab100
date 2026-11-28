# AB-100 Practice Question Bank

> Built against the AB-100 skills measured as of **November 16, 2026**. Weights: Plan 35-40%, Design 30-35%,
> Deploy 20-25%. Canonical objectives: [`ab100-exam-objectives.md`](../ab100-exam-objectives.md).

These 30 original items follow the repository item rules: scenario-first stems, four choices, one correct answer, real
Microsoft services as distractors, and two sentences of rationale per choice. The mix follows the new weights (12
Plan, 11 Design, 7 Deploy). Every item cites the Microsoft Learn page that grounds it.

## How to use this file

1. Read the scenario and pick an answer before you open **Show answer**.
2. Track your misses by objective number, then review that objective in the cheat sheet.
3. Retake missed items after 48 hours. Spaced retakes beat rereading.
4. Finish with the official practice assessment on AI Skills Navigator: <http://aka.ms/AB100-PA>.

These items are original practice material. They are **NOT** real exam questions and do not reproduce exam content.

## Domain 1 -- Plan AI-powered business solutions (35-40%)

### Question 1

**Objective:** 1.1 -- Review data for grounding, including accuracy, relevance, timeliness, cleanliness, and
availability

Northwind Traders plans a Copilot Studio agent that answers employee travel questions from a SharePoint policy
library. A data review finds three published versions of the same travel policy across different sites, and two of the
versions are out of date.

**You need to ensure that the agent answers from the current policy. What should you do first?**

- **A.** add more SharePoint sites as knowledge sources for the agent
- **B.** archive the superseded policy versions and assign an owner to each source
- **C.** turn on general knowledge for the agent
- **D.** fine-tune a model on the travel policy documents

<details>
<summary>Show answer</summary>

Correct answer: **B**

- **A -- Incorrect.** Adding sources increases the amount of conflicting content that retrieval can return. It does
not fix the timeliness and cleanliness problem in the existing library.
- **B -- Correct.** Grounding data must be accurate, timely, and clean before an agent can answer reliably from it.
Removing stale duplicates and naming an owner keeps the source current over time.
- **C -- Incorrect.** General knowledge lets the model answer from its training data instead of the policy library.
That moves answers further away from the current company policy.
- **D -- Incorrect.** Fine-tuning suits stable behavior such as tone and format, not facts that change. Policy content
that changes is better served by retrieval from a clean source.

Reference: <https://learn.microsoft.com/azure/foundry/openai/concepts/fine-tuning-considerations>

</details>

### Question 2

**Objective:** 1.2 -- Implement the AI adoption process from the Cloud Adoption Framework for Azure

Woodgrove Bank leadership approved an AI strategy and a short list of AI use cases. The team now needs to assess
current AI skills, build proofs of concept, and turn the use cases into a plan for production.

**Which Cloud Adoption Framework AI adoption phase should the team work in next?**

- **A.** AI ready
- **B.** Govern AI
- **C.** Manage AI
- **D.** AI plan

<details>
<summary>Show answer</summary>

Correct answer: **D**

- **A -- Incorrect.** AI ready covers how AI workloads fit into the Azure landing zone. It comes after the plan
identifies what the organization will build.
- **B -- Incorrect.** Govern AI sets policies and risk management for AI workloads. It is a continuous process rather
than the step that turns use cases into a delivery plan.
- **C -- Incorrect.** Manage AI covers operations for AI workloads that already run in production. The team has not
yet planned or built those workloads.
- **D -- Correct.** AI planning turns approved use cases into a plan for production. Skills assessment and proofs of
concept are part of that phase.

Reference: <https://learn.microsoft.com/azure/cloud-adoption-framework/ai/plan>

</details>

### Question 3

**Objective:** 1.2 -- Determine when to build custom agents or extend Microsoft 365 Copilot

Fabrikam, Inc. wants an HR agent that employees use inside Microsoft 365 Copilot Chat and Teams. The agent answers
from an HR SharePoint site, must inherit Microsoft 365 compliance and responsible AI controls, and must be built by a
low-code team.

**What should you recommend?**

- **A.** a declarative agent for Microsoft 365 Copilot
- **B.** a custom engine agent that is hosted in Azure
- **C.** a Microsoft Foundry agent that uses a fine-tuned model
- **D.** a Power Apps canvas app that calls a prompt

<details>
<summary>Show answer</summary>

Correct answer: **A**

- **A -- Correct.** Declarative agents use the Copilot orchestrator and models and inherit Microsoft 365 security,
compliance, and responsible AI standards. They can be built with low-code tools and run inside Microsoft 365 apps.
- **B -- Incorrect.** Custom engine agents fit custom orchestration, custom models, or proactive scenarios. The team
must then own hosting, compliance, and responsible AI practices itself.
- **C -- Incorrect.** A Foundry agent with a fine-tuned model is a pro-code, custom-model approach. Nothing in the
scenario needs a custom model or custom orchestration.
- **D -- Incorrect.** A canvas app does not run inside Microsoft 365 Copilot Chat. It also adds an app to maintain
without meeting the in-Copilot requirement.

Reference: <https://learn.microsoft.com/plugins/agents-overview>

</details>

### Question 4

**Objective:** 1.2 -- Design a multi-agent solution by using platforms such as Microsoft 365 Copilot, Copilot Studio,
and Microsoft Foundry

Litware, Inc. builds Copilot Studio agents for HR and Finance. The IT team owns a password-reset capability that must
be published to Teams on its own, reused by both agents, and deployed through its own ALM process.

**Which approach should you use for the password-reset capability?**

- **A.** a child agent inside the HR agent
- **B.** a copy of the topic in each agent
- **C.** a connected agent
- **D.** an agent flow that each agent calls

<details>
<summary>Show answer</summary>

Correct answer: **C**

- **A -- Incorrect.** Child agents fit capabilities that ship with one parent agent and are managed by the same team.
They are **NOT** published separately or reused across agents.
- **B -- Incorrect.** Copying a topic duplicates logic in two agents. Each copy then needs separate maintenance and
testing.
- **C -- Correct.** Connected agents support independent publishing on their own channels, reuse by more than one
agent, and independent ALM. Ownership by a different team is the key signal for a connected agent.
- **D -- Incorrect.** An agent flow runs a deterministic automation for an agent. It is not an agent that users reach
on its own channel.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/authoring-add-other-agents>

</details>

### Question 5

**Objective:** 1.3 -- Implement a model router to intelligently route requests to the most suitable model

Relecloud runs a high-volume, budget-sensitive workload that classifies support emails and answers simple questions.
The team wants one endpoint that picks the most cost-effective model for each request.

**Which configuration should you recommend?**

- **A.** a model router deployment that uses the Cost routing mode
- **B.** a model router deployment that uses the Quality routing mode
- **C.** a single large reasoning model deployment for every request
- **D.** a separate fine-tuned model for each request type

<details>
<summary>Show answer</summary>

Correct answer: **A**

- **A -- Correct.** The Cost routing mode considers a wider quality band and picks the most cost-effective model.
Microsoft positions it for high-volume work such as classification and simple Q&A.
- **B -- Incorrect.** The Quality routing mode picks the highest-quality model and ignores cost. It suits critical
tasks such as legal review, not budget-sensitive classification.
- **C -- Incorrect.** Sending every request to a large reasoning model raises cost for simple prompts. Model router
exists to avoid that by choosing smaller models when they are sufficient.
- **D -- Incorrect.** Separate fine-tuned models add training cost and routing logic in the application. It does not
provide one endpoint that chooses a model per request.

Reference: <https://learn.microsoft.com/azure/foundry/openai/how-to/model-router-configure>

</details>

### Question 6

**Objective:** 1.3 -- Analyze whether to build, buy, or extend AI components for business solutions

Contoso Suites uses Dynamics 365 Customer Service. The service team wants case summaries and drafted customer emails
within four weeks, and the IT team has limited development capacity.

**What should you recommend?**

- **A.** build a custom Microsoft Foundry agent for case summaries
- **B.** build a new Copilot Studio agent from scratch
- **C.** turn on the prebuilt Copilot features in Dynamics 365 Customer Service
- **D.** fine-tune a model on historical case data

<details>
<summary>Show answer</summary>

Correct answer: **C**

- **A -- Incorrect.** A custom Foundry agent is a build decision with the highest effort and ongoing maintenance. The
required capability already exists in the product.
- **B -- Incorrect.** A new Copilot Studio agent still requires design, grounding, and testing work. It duplicates
capabilities that the business application already provides.
- **C -- Correct.** Copilot in Dynamics 365 Customer Service provides case summaries and email drafting as prebuilt
features. Buying and configuring a prebuilt capability is the fastest, lowest-effort option.
- **D -- Incorrect.** Fine-tuning requires curated training data and a deployment to operate. It does not by itself
deliver a summary experience inside the agent workspace.

Reference: <https://learn.microsoft.com/dynamics365/customer-service/administer/configure-copilot-features>

</details>

### Question 7

**Objective:** 1.2 -- Develop the use cases for customized small language models for the solution

Consolidated Messenger couriers need delivery-note summaries on handheld devices. The devices often have no network
connection, and delivery data must stay on the device.

**Which approach should you recommend?**

- **A.** an Azure OpenAI model deployment in Microsoft Foundry
- **B.** a Copilot Studio agent published to Teams
- **C.** a model router deployment in Microsoft Foundry
- **D.** a small language model that runs on the device through Foundry Local

<details>
<summary>Show answer</summary>

Correct answer: **D**

- **A -- Incorrect.** A cloud model deployment needs a network connection for every request. It also sends delivery
data off the device.
- **B -- Incorrect.** A Teams agent depends on cloud services and connectivity. It does not meet the offline
requirement.
- **C -- Incorrect.** Model router chooses among cloud models behind one endpoint. It still requires connectivity and
cloud processing.
- **D -- Correct.** Foundry Local runs optimized models such as Phi on the device, works offline, and keeps data
local. Small language models fit narrow tasks such as summarization.

Reference: <https://learn.microsoft.com/azure/foundry-local/what-is-foundry-local>

</details>

### Question 8

**Objective:** 1.2 -- Provide guidelines for creating a prompt library

Trey Research makers write similar prompts again and again in different agents and flows. The CoE wants tested prompts
to be reusable, shareable, and included in ALM.

**What should you recommend?**

- **A.** store approved prompt text in a shared spreadsheet
- **B.** create prompts in prompt builder and share them from the prompt library
- **C.** paste approved prompt text into the instructions of each agent
- **D.** create a topic in each agent that contains the prompt text

<details>
<summary>Show answer</summary>

Correct answer: **B**

- **A -- Incorrect.** A spreadsheet has no versioning, access control, or deployment path. Makers still copy text into
each solution by hand.
- **B -- Correct.** Prompts created in prompt builder are saved to a prompt library that supports ALM, role-based
access control, and sharing. The same prompt can then run as an agent tool or a flow step.
- **C -- Incorrect.** Copying text into each agent creates drift between versions. Agent instructions also do not give
the structured output control that a prompt tool provides.
- **D -- Incorrect.** A topic per agent duplicates the logic in every agent. It does not create a shared, governed
asset.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/guidance/agent-tools>

</details>

### Question 9

**Objective:** 1.3 -- Create an ROI analysis for the proposed AI solution for a business process

Tailspin Toys runs an autonomous Copilot Studio agent that processes return requests. Stakeholders want a monthly
estimate of time saved, and the team has no data engineering capacity.

**What should you use?**

- **A.** a KQL query in Application Insights
- **B.** a Power BI report on Dataverse tables
- **C.** the Savings calculator on the Analytics page of the agent
- **D.** an audit log search in Microsoft Purview

<details>
<summary>Show answer</summary>

Correct answer: **C**

- **A -- Incorrect.** Application Insights telemetry can support custom ROI analysis. It requires KQL skills and a
data model that the team does not have.
- **B -- Incorrect.** A Power BI report needs a data model and report development. That is data engineering work.
- **C -- Correct.** The Savings calculator takes the estimated time or money saved per run or per tool and totals it
against successful runs. It produces an ROI figure with no data engineering.
- **D -- Incorrect.** Purview audit records show who interacted with Copilot and which resources were accessed. They
do not calculate business value.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/guidance/agent-business-value-tell-value-story>

</details>

### Question 10

**Objective:** 1.2 -- Determine the use of generative AI and knowledge sources in agents built with Copilot Studio

Alpine Ski House has a Copilot Studio agent with its public website as agent-level knowledge. A topic about lift
ticket refunds must answer from the refund policy library in SharePoint.

**What should you do?**

- **A.** add a generative answers node to the topic and set the SharePoint library as its source
- **B.** add the SharePoint library as another agent-level knowledge source
- **C.** turn on general knowledge for the agent
- **D.** add Bing Custom Search as an agent-level knowledge source

<details>
<summary>Show answer</summary>

Correct answer: **A**

- **A -- Correct.** Sources defined in a generative answers node take precedence over agent-level knowledge. This
scopes the refund topic to the policy library.
- **B -- Incorrect.** Agent-level sources act as a fallback for the whole agent. The refund topic could still answer
from the public website.
- **C -- Incorrect.** General knowledge answers from the model and not from company content. It increases the risk of
an incorrect refund answer.
- **D -- Incorrect.** Bing Custom Search targets public web content. The refund policy lives in an internal SharePoint
library.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/nlu-boost-node>

</details>

### Question 11

**Objective:** 1.2 -- Include the elements of the Microsoft AI Center of Excellence

Humongous Insurance is establishing an AI Center of Excellence (CoE). The company already operates a Cloud Center of
Excellence (CCoE) and wants to avoid unnecessary organizational complexity.

**What should you recommend?**

- **A.** create a standalone AI team that reports to the CTO
- **B.** let each business unit set its own AI policies
- **C.** outsource AI governance to an implementation partner
- **D.** integrate AI practices and expertise into the existing CCoE

<details>
<summary>Show answer</summary>

Correct answer: **D**

- **A -- Incorrect.** Cloud Adoption Framework guidance recommends a standalone AI team only when existing teams
cannot support AI or when critical risks exist. Neither condition applies here.
- **B -- Incorrect.** Per-unit policies fragment governance. The CoE exists to centralize organization-wide AI
policies and standards.
- **C -- Incorrect.** A partner can advise, but the CoE needs internal executive sponsorship and accountability.
Outsourcing does not create organizational ownership.
- **D -- Correct.** When a CCoE already exists, guidance is to integrate AI practices into that team. This builds AI
on existing foundations instead of adding a parallel structure.

Reference: <https://learn.microsoft.com/azure/cloud-adoption-framework/ai/center-of-excellence>

</details>

### Question 12

**Objective:** 1.2 -- Determine when custom AI models should be created

Lucerne Publishing generates product descriptions in a fixed house style. The system message now contains 40 few-shot
examples, and token cost and latency keep rising. The style rarely changes.

**What should you recommend?**

- **A.** add more few-shot examples to the system message
- **B.** fine-tune a smaller model on approved descriptions
- **C.** add the product catalog as a retrieval knowledge source
- **D.** deploy model router with the Quality routing mode

<details>
<summary>Show answer</summary>

Correct answer: **B**

- **A -- Incorrect.** More examples make the prompt longer. Token cost and latency increase further.
- **B -- Correct.** Fine-tuning moves repeated examples into the model and reduces prompt size, cost, and latency. A
smaller fine-tuned model can match the quality of a larger base model on a stable, narrow task.
- **C -- Incorrect.** Retrieval supplies facts that change. It does not teach a consistent writing style.
- **D -- Incorrect.** The Quality routing mode picks the highest-quality model and ignores cost. It does not remove
the long few-shot prompt.

Reference: <https://learn.microsoft.com/azure/ai-foundry/openai/concepts/fine-tuning-considerations>

</details>

## Domain 2 -- Design AI-powered business solutions (30-35%)

### Question 13

**Objective:** 2.1 -- Design autonomous agents

Coho Winery wants a Copilot Studio agent that starts work when a supplier invoice email arrives in a shared mailbox.
No user starts a conversation.

**What should you add to the agent?**

- **A.** trigger phrases on a topic
- **B.** the Conversation Start system topic
- **C.** a child agent
- **D.** an event trigger

<details>
<summary>Show answer</summary>

Correct answer: **D**

- **A -- Incorrect.** Trigger phrases start a topic from a user message. The scenario has no user message.
- **B -- Incorrect.** The Conversation Start topic runs when a conversation begins. A new email does not begin a
conversation.
- **C -- Incorrect.** A child agent groups tools and instructions inside a parent agent. It does not react to external
events by itself.
- **D -- Correct.** Event triggers let an agent act autonomously when an event occurs in another system, such as a new
email. They require generative orchestration and use the agent author credentials for the connection.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/authoring-triggers-about>

</details>

### Question 14

**Objective:** 2.1 -- Determine when to use standard natural language processing, conversational language
understanding, or generative AI orchestration in Copilot Studio

Blue Yonder Airlines must use deterministic, classic orchestration for a booking agent. The agent must extract an
origin airport and a destination airport from one utterance and must support languages that the built-in model handles
poorly.

**Which language understanding option should you use?**

- **A.** conversational language understanding (CLU) integration
- **B.** the built-in NLU model
- **C.** generative orchestration
- **D.** the NLU+ option

<details>
<summary>Show answer</summary>

Correct answer: **A**

- **A -- Correct.** CLU integration supports native models for more languages and advanced extraction of entities of
the same type. It runs under classic orchestration, with CLU intents mapped to topics.
- **B -- Incorrect.** The built-in NLU model recognizes one intent per query and cannot be extended. Filling two
entities of the same type requires disambiguation.
- **C -- Incorrect.** Generative orchestration handles complex utterances well. The scenario requires deterministic,
classic orchestration.
- **D -- Incorrect.** NLU+ targets high accuracy for large agents. It requires a Dynamics 365 Contact Center license,
which the scenario does not include.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/guidance/language-understanding>

</details>

### Question 15

**Objective:** 2.1 -- Design topics for Copilot Studio, including fallback

Bellows College wants its Copilot Studio agent to answer unmatched questions from agent-level knowledge before the
agent escalates to staff.

**Which system topic contains the generative answers node that uses agent-level knowledge by default?**

- **A.** Escalate
- **B.** Fallback
- **C.** Conversational boosting
- **D.** Conversation Start

<details>
<summary>Show answer</summary>

Correct answer: **C**

- **A -- Incorrect.** Escalate hands the conversation to a human. It runs after the agent cannot answer.
- **B -- Incorrect.** Fallback runs when neither a topic nor generative answers match the query. It is the last
resort, not the knowledge search step.
- **C -- Correct.** Copilot Studio creates the Conversational boosting topic with a generative answers node for every
new agent. Agent-level knowledge sources are added to that node.
- **D -- Incorrect.** Conversation Start greets the user when a conversation begins. It does not search knowledge.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/knowledge-copilot-studio>

</details>

### Question 16

**Objective:** 2.1 -- Design prompt actions in Copilot Studio

Proseware, Inc. needs its agent to extract the product, severity, and requested remedy from complaint text. A
downstream flow expects the result as JSON with a fixed schema.

**What should you use?**

- **A.** a generative answers node
- **B.** a prompt tool that returns JSON output
- **C.** additional agent instructions
- **D.** a topic with trigger phrases

<details>
<summary>Show answer</summary>

Correct answer: **B**

- **A -- Incorrect.** Generative answers search knowledge sources and return conversational text. They do not return a
fixed JSON schema.
- **B -- Correct.** Prompts give makers control over the model, constraints, and output format, including JSON. They
suit scenarios that need tightly structured output.
- **C -- Incorrect.** Agent instructions influence the orchestrator but cannot edit its fixed system prompt. They do
not guarantee a schema.
- **D -- Incorrect.** Trigger phrases decide when a topic runs. They do not extract fields into JSON.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/guidance/agent-tools>

</details>

### Question 17

**Objective:** 2.2 -- Design agent extensibility with Model Context Protocol in Copilot Studio

Northwind Electric Cars developers built an MCP server that exposes inventory tools. They plan to connect it to a
Copilot Studio agent by using the MCP onboarding wizard.

**Which transport should the MCP server support?**

- **A.** Streamable HTTP
- **B.** Server-Sent Events (SSE)
- **C.** standard input and output (stdio)
- **D.** Agent2Agent (A2A)

<details>
<summary>Show answer</summary>

Correct answer: **A**

- **A -- Correct.** Copilot Studio supports the Streamable transport type for MCP servers. The onboarding wizard
connects to the server URL over that transport.
- **B -- Incorrect.** SSE transport is deprecated in the MCP specification. Copilot Studio no longer supports SSE for
MCP after August 2025.
- **C -- Incorrect.** The stdio transport runs a local server process next to the client. A cloud agent cannot reach
it through a server URL.
- **D -- Incorrect.** A2A is a protocol for agent-to-agent communication. It is not an MCP transport.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/mcp-add-existing-server-to-agent>

</details>

### Question 18

**Objective:** 2.2 -- Design agents to automate tasks in apps and websites by using Computer Use in Copilot Studio

Wide World Importers needs an autonomous agent to enter shipment data into a legacy Windows desktop application. The
application has no API.

**Which tool should you add to the agent?**

- **A.** a custom connector
- **B.** an MCP server
- **C.** a REST API tool
- **D.** computer use

<details>
<summary>Show answer</summary>

Correct answer: **D**

- **A -- Incorrect.** A custom connector wraps a REST or SOAP API. The application has no API to wrap.
- **B -- Incorrect.** An MCP server exposes tools through a protocol endpoint. Someone still needs to build an
integration with the application.
- **C -- Incorrect.** A REST API tool requires an OpenAPI description of an existing service. The application exposes
no service.
- **D -- Correct.** Computer use operates websites and desktop apps through a virtual mouse and keyboard when no API
exists. It works best for autonomous agents and requires generative orchestration.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/computer-use>

</details>

### Question 19

**Objective:** 2.1 -- Propose Microsoft Foundry Tools for a given requirement

Best For You Organics Company receives invoices from hundreds of vendors with inconsistent layouts. The team has no
labeled samples and wants confidence scores to send low-confidence fields to a human reviewer.

**Which Microsoft Foundry Tool should you recommend?**

- **A.** Azure Document Intelligence with a custom template model
- **B.** Azure Language with conversational language understanding
- **C.** Azure Content Understanding with a custom analyzer
- **D.** Azure Vision with image analysis

<details>
<summary>Show answer</summary>

Correct answer: **C**

- **A -- Incorrect.** Document Intelligence custom models need labeled samples for each layout variant. It fits
structured documents with common templates.
- **B -- Incorrect.** CLU predicts intents and entities in conversational text. It does not extract fields from
invoice layouts.
- **C -- Correct.** Content Understanding custom analyzers start zero-shot from plain-language field descriptions and
generalize across template variation. They return confidence scores and grounding for human review routing.
- **D -- Incorrect.** Image analysis describes visual content in images. It does not return a structured invoice
schema.

Reference: <https://learn.microsoft.com/azure/ai-services/content-understanding/choosing-right-ai-tool>

</details>

### Question 20

**Objective:** 2.3 -- Orchestrate the configuration of Microsoft 365 Copilot for Sales and Microsoft 365 Copilot for
Service

Adventure Works Cycles sellers use Salesforce as their CRM. They want the Sales agent in Microsoft 365 Copilot to
combine CRM records with Outlook email and Teams meeting context.

**Which licensing should you recommend?**

- **A.** Dynamics 365 Sales Enterprise licenses
- **B.** Microsoft 365 Copilot licenses plus access to Salesforce
- **C.** Copilot Studio licenses
- **D.** Power Apps per user licenses

<details>
<summary>Show answer</summary>

Correct answer: **B**

- **A -- Incorrect.** Dynamics 365 Sales Enterprise access without Microsoft 365 Copilot gives the Sales agent CRM
data only. Sellers lose the email and meeting context.
- **B -- Correct.** A Microsoft 365 Copilot license with access to a supported CRM gives the Sales agent CRM data plus
Microsoft Graph grounding. Salesforce is a supported CRM.
- **C -- Incorrect.** Copilot Studio licenses cover building and running custom agents. They do not license the Sales
agent.
- **D -- Incorrect.** Power Apps licenses cover apps built on Power Platform. They do not grant Microsoft Graph
grounding.

Reference: <https://learn.microsoft.com/microsoft-sales-copilot/set-up-sales-chat>

</details>

### Question 21

**Objective:** 2.2 -- Design agent extensibility in Copilot Studio

Margie's Travel has a Copilot Studio agent. A partner hosts a booking agent on another platform and exposes it over
the Agent2Agent (A2A) protocol.

**What should you do to let the Margie's Travel agent delegate bookings to the partner agent?**

- **A.** connect the partner agent over the A2A protocol
- **B.** add the partner agent endpoint as an MCP server
- **C.** rebuild the partner agent as a child agent
- **D.** create a custom connector for the partner booking database

<details>
<summary>Show answer</summary>

Correct answer: **A**

- **A -- Correct.** Copilot Studio can connect to external agents that are available over the A2A protocol. The maker
stays responsible for reviewing data flows, permissions, and observability for that agent.
- **B -- Incorrect.** MCP exposes tools and resources, not whole agents. The partner exposes an A2A agent endpoint.
- **C -- Incorrect.** A child agent lives inside the parent agent and is owned by the same team. The partner owns and
hosts its agent.
- **D -- Incorrect.** A direct database connector bypasses the partner agent and its business logic. It also needs
access that the partner has not offered.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/add-agent-agent-to-agent>

</details>

### Question 22

**Objective:** 2.1 -- Apply the Microsoft Power Platform Well-Architected Framework to intelligent application
workloads

City Power & Light reviews an intelligent application workload against Power Platform Well-Architected. The review
team asks which pillar is unique to Power Platform and covers conversational user experience design.

**Which pillar should you identify?**

- **A.** Reliability
- **B.** Operational Excellence
- **C.** Experience Optimization
- **D.** Performance Efficiency

<details>
<summary>Show answer</summary>

Correct answer: **C**

- **A -- Incorrect.** Reliability covers resiliency, availability, and recovery. It is shared with the Azure
Well-Architected Framework.
- **B -- Incorrect.** Operational Excellence covers observability and safe deployment practices. It is also based on
Azure Well-Architected.
- **C -- Correct.** Experience Optimization is the fifth pillar and is unique to Power Platform Well-Architected. It
includes the recommendation for designing conversational user experiences.
- **D -- Incorrect.** Performance Efficiency covers scalability and meeting usage demand. It is based on Azure
Well-Architected.

Reference: <https://learn.microsoft.com/power-platform/well-architected/what-is-power-well-architected>

</details>

### Question 23

**Objective:** 2.1 -- Design agents and agent flows with Copilot Studio

Fabrikam Residences needs its maintenance agent to run the same steps in the same order every time a user confirms a
request: create a Dataverse row, start an approval, post a Teams message, and return a ticket number.

**What should you add to the agent?**

- **A.** a generative answers node
- **B.** a connected agent
- **C.** computer use
- **D.** an agent flow

<details>
<summary>Show answer</summary>

Correct answer: **D**

- **A -- Incorrect.** Generative answers return text from knowledge sources. They do not run a sequence of actions.
- **B -- Incorrect.** A connected agent runs its own orchestration and can rephrase the task. It does not guarantee a
fixed order of steps.
- **C -- Incorrect.** Computer use automates user interfaces when no API exists. Dataverse, approvals, and Teams all
have connectors.
- **D -- Correct.** Agent flows automate deterministic business processes and return a response to the agent. They
suit work that must run in an exact order.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/library-add-actions>

</details>

## Domain 3 -- Deploy AI-powered business solutions (20-25%)

### Question 24

**Objective:** 3.1 -- Monitor agent performance and metrics

Fourth Coffee wants to correlate Copilot Studio agent telemetry with telemetry from its other Azure apps and query it
with KQL. Reports must exclude conversations from the test canvas.

**What should you do?**

- **A.** use the Analytics page of the agent
- **B.** connect the agent to Application Insights and filter on the designMode custom dimension
- **C.** search the Microsoft Purview audit log for CopilotInteraction records
- **D.** export conversation transcripts from Dataverse to Excel

<details>
<summary>Show answer</summary>

Correct answer: **B**

- **A -- Incorrect.** The Analytics page shows built-in agent metrics. It does not support KQL or correlation with
other Azure telemetry.
- **B -- Correct.** Application Insights captures messages, topic triggers, and custom events that you query with KQL.
The designMode custom dimension identifies test canvas traffic.
- **C -- Incorrect.** Purview audit records support compliance investigations. They are not a performance telemetry
store.
- **D -- Incorrect.** Transcript exports require manual analysis. They do not correlate with Azure application
telemetry.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/advanced-bot-framework-composer-capture-telemetry>

</details>

### Question 25

**Objective:** 3.2 -- Recommend the process and metrics to test agents

Graphic Design Institute runs a regression test set after each change to its agent. Correct answers can be phrased in
different ways but must keep the same meaning as the expected response.

**Which test method should you use?**

- **A.** text match with an exact match
- **B.** text match with a partial match
- **C.** similarity
- **D.** manual tests in the test panel

<details>
<summary>Show answer</summary>

Correct answer: **C**

- **A -- Incorrect.** An exact match fails any correct answer that uses different wording. It is too rigid for
generated text.
- **B -- Incorrect.** A partial match checks for specific words or phrases. A correct paraphrase can still fail.
- **C -- Correct.** The similarity method compares the meaning of the response with the expected response. It fits
answers that can be phrased in more than one correct way.
- **D -- Incorrect.** The test panel handles one question at a time and is hard to repeat. It does not provide
repeatable regression testing.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/guidance/sec-gov-phase4>

</details>

### Question 26

**Objective:** 3.3 -- Design the ALM process for Copilot Studio agents, connectors, and actions

VanArsdel, Ltd. imports a managed solution that contains a Copilot Studio agent into production. After import, the
agent sends no telemetry.

**Which setting should you configure in the production environment?**

- **A.** the agent topics
- **B.** the agent flows
- **C.** the environment variable definitions
- **D.** the Application Insights settings

<details>
<summary>Show answer</summary>

Correct answer: **D**

- **A -- Incorrect.** Topics are solution components that move with the agent. They import with the solution.
- **B -- Incorrect.** Agent flows are solution-aware and import with the solution. They do not control telemetry.
- **C -- Incorrect.** Environment variable definitions are solution components. They travel with the solution.
- **D -- Correct.** Application Insights settings are **NOT** solution-aware. You configure them in each downstream
environment as part of the deployment checklist.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/guidance/alm>

</details>

### Question 27

**Objective:** 3.3 -- Design the ALM process for Copilot Studio agents, connectors, and actions

Wingtip Toys has a pro-code team that wants pull requests and code reviews for every change to its Copilot Studio
agent definitions before deployment.

**Which approach should you recommend?**

- **A.** clone the agent to local files with the Copilot Studio extension for Visual Studio Code and manage them in
Git
- **B.** export an unmanaged solution by hand at the end of each month
- **C.** create a copy of the agent in each environment
- **D.** edit the agent directly in the production environment

<details>
<summary>Show answer</summary>

Correct answer: **A**

- **A -- Correct.** The code-first approach clones agent definitions to local files so changes go through Git reviews.
Approved source then deploys to named targets.
- **B -- Incorrect.** Monthly manual exports have no review gate. Unmanaged solutions also do not belong in downstream
environments.
- **C -- Incorrect.** Copies in each environment drift apart. There is no single reviewed source.
- **D -- Incorrect.** Editing in production skips review and testing. It breaks the ALM process.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/guidance/alm>

</details>

### Question 28

**Objective:** 3.4 -- Analyze solution and AI vulnerabilities and mitigations, including prompt manipulation

Lamna Healthcare Company builds an agent in Microsoft Foundry that reads referral documents uploaded by external
clinics. Security reviewers worry about instructions hidden in those documents.

**What should you do?**

- **A.** analyze the documents with the harm category filters of Azure AI Content Safety
- **B.** send the documents in the documents field of a Prompt Shields request
- **C.** send the system prompt and the documents in the userPrompt field of a Prompt Shields request
- **D.** lower the temperature setting of the model

<details>
<summary>Show answer</summary>

Correct answer: **B**

- **A -- Incorrect.** Harm category filters detect hateful, sexual, violent, or self-harm content. Hidden instructions
are an injection attack, not harmful content.
- **B -- Correct.** Prompt Shields analyzes third-party content in the documents field for document attacks. This
detects indirect prompt injection before the model acts on the content.
- **C -- Incorrect.** Sending the system prompt to Prompt Shields causes false positives. Third-party content belongs
in the documents field, not the userPrompt field.
- **D -- Incorrect.** Temperature controls randomness. It does not detect or block injected instructions.

Reference: <https://learn.microsoft.com/azure/ai-services/content-safety/quickstart-jailbreak>

</details>

### Question 29

**Objective:** 3.4 -- Design governance for agents

Munson's Pickles and Preserves Farm wants to stop makers in a development environment from publishing unauthenticated
agents and from using selected knowledge sources.

**What should you configure?**

- **A.** a data policy in the Power Platform admin center that is scoped to the environment
- **B.** a Microsoft Entra Conditional Access policy for each maker
- **C.** sensitivity labels on the knowledge source files
- **D.** an Azure Policy assignment on the subscription

<details>
<summary>Show answer</summary>

Correct answer: **A**

- **A -- Correct.** Data policies govern Copilot Studio authoring abilities such as unauthenticated use, channels,
knowledge sources, and connectors. You apply them to an environment, an environment group, or the tenant.
- **B -- Incorrect.** Conditional Access controls sign-in conditions. It does not govern Copilot Studio authoring
abilities.
- **C -- Incorrect.** Sensitivity labels classify and protect content. They do not stop makers from publishing
unauthenticated agents.
- **D -- Incorrect.** Azure Policy governs Azure resources. Copilot Studio agents live in Power Platform environments.

Reference: <https://learn.microsoft.com/microsoft-copilot-studio/guidance/sec-gov-phase3>

</details>

### Question 30

**Objective:** 3.4 -- Design audit trails for changes to models and data

Southridge Video compliance officers investigate a Microsoft 365 Copilot interaction. They need the full text of the
user prompts and the Copilot responses.

**What should you use?**

- **A.** an audit log search for CopilotInteraction records
- **B.** Application Insights logs
- **C.** Microsoft Purview eDiscovery
- **D.** Power Platform admin center analytics

<details>
<summary>Show answer</summary>

Correct answer: **C**

- **A -- Incorrect.** Audit records show who interacted, when, where, and which resources Copilot accessed. They do
not contain the text of prompts or responses.
- **B -- Incorrect.** Application Insights stores telemetry for apps and agents that you connect to it. It is not the
store for Microsoft 365 Copilot interactions.
- **C -- Correct.** Prompts and responses are stored in a hidden mailbox folder that eDiscovery can search. Data
Security Posture Management for AI is the other supported way to view the text.
- **D -- Incorrect.** Admin center analytics report usage and capacity. They do not expose interaction content.

Reference: <https://learn.microsoft.com/copilot/plan/architecture-data-protection-auditing>

</details>

## Answer key

| Question | Domain | Answer |
| --- | --- | --- |
| 1 | Plan | B |
| 2 | Plan | D |
| 3 | Plan | A |
| 4 | Plan | C |
| 5 | Plan | A |
| 6 | Plan | C |
| 7 | Plan | D |
| 8 | Plan | B |
| 9 | Plan | C |
| 10 | Plan | A |
| 11 | Plan | D |
| 12 | Plan | B |
| 13 | Design | D |
| 14 | Design | A |
| 15 | Design | C |
| 16 | Design | B |
| 17 | Design | A |
| 18 | Design | D |
| 19 | Design | C |
| 20 | Design | B |
| 21 | Design | A |
| 22 | Design | C |
| 23 | Design | D |
| 24 | Deploy | B |
| 25 | Deploy | C |
| 26 | Deploy | D |
| 27 | Deploy | A |
| 28 | Deploy | B |
| 29 | Deploy | A |
| 30 | Deploy | C |

Answer distribution: A = 8, B = 7, C = 8, D = 7.
