# Nora: NHS AI Health Assistant 🏥

A production-grade multi-agent AI system that triages patient queries, retrieves verified NHS information, scores its own confidence, and escalates uncertain cases to a human reviewer — built entirely in n8n.

<br>

## Why I Built This 💭

People in the UK google their symptoms every single day. The results are unreliable, often frightening, and rarely point to the right NHS service. GP phone lines open at 8am and are engaged within minutes. NHS 111 is stretched. And most AI chatbots confidently make things up without citing a single source.

I wanted to build something that actually addresses this gap. Not a chatbot that *sounds* helpful, but one that only speaks when it has verified NHS evidence to back it up, stays quiet when it does not, and hands off to a human when it is not sure.

That is Nora.

<br>

## What Nora Does 🤖

Nora handles seven types of patient interactions through specialist agents, each with its own behaviour and safety rules:

| Agent | What it does |
|---|---|
| 🩺 Symptom Checker | RAG retrieval from NHS knowledge base. Asks one clarifying question before searching. Citation required on every response. |
| 💊 Medication Info | NHS-backed medication and home remedy guidance. Source document always cited. Safety flags for vulnerable groups. |
| 📅 Appointment Assistance | Step-by-step booking instructions for GP, urgent, specialist, nurse and mental health appointments. |
| 📍 Nearest GP Finder | Generates a real Google Maps link from the patient's postcode. Covers England, Scotland, Wales and Northern Ireland. |
| 🧠 Memory Agent | Recalls earlier conversation turns from Postgres without triggering RAG retrieval. |
| 🚨 Emergency Bypass | Detects life-threatening symptoms and returns a 999 response in under one second. Bypasses everything. |
| 👋 General Agent | Warm introduction and scope enforcement for non-health queries. |

<br>

## How It Works 🔄

### High-Level Flow

```
 Patient sends a message
         |
         v
 ┌───────────────────┐
 │    Edit Fields    │  Extracts message and sessionId
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │  Categorise Agent │  Groq LLaMA classifies intent into:
 │                   │  EMERGENCY / SYMPTOM / MEDICATION /
 │                   │  APPOINTMENT / GP_FINDER / MEMORY / GENERAL
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │  Merge Session    │  Attaches sessionId to the intent payload
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │    Switch Node    │  Routes to the correct specialist agent
 └──┬──┬──┬──┬──┬───┘
    |  |  |  |  |
    v  v  v  v  v
  SYM MED APT GP GEN/MEM/EMERGENCY
    |  |  |  |  |
    └──┴──┴──┴──┘
          |
          v
 ┌───────────────────┐
 │ Parse Agent Output│  Code node extracts JSON from agent response:
 │                   │  { response, confidence, source }
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │      IF Node      │  Is confidence >= 0.7?
 └──────┬────────────┘
        |
    YES |                        NO |
        |                          v
        |              ┌────────────────────────┐
        |              │  Low Confidence Reply  │  Safe holding message to patient
        |              └───────────┬────────────┘
        |                          |
        |              ┌───────────v────────────┐
        |              │ Medical Intent Check   │  SYMPTOM or MEDICATION only
        |              └───────────┬────────────┘
        |                          |
        |              ┌───────────v────────────┐
        |              │   Gmail HITL Alert     │  HTML email to human reviewer
        |              └────────────────────────┘
        |
        v
 ┌───────────────────┐
 │  Citation Check   │  Is source a real NHS document?
 │                   │  If not, NHS 111 fallback fires instead.
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │ Normalise Response│  Unifies field names from all paths
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │  Google Sheets    │  Logs every interaction automatically
 └────────┬──────────┘
          |
          v
 ┌───────────────────┐
 │ Respond to Webhook│  Clean plain text response back to the patient
 └───────────────────┘
```

<br>

### Intent Classification

The Categorise agent is the brain of the routing layer. It reads every incoming message and outputs a strict JSON object with intent, confidence and reason. The Switch node then routes based on the intent field.

```
Patient: "I have chest pain and can't breathe"

Categorise output:
{
  "intent": "EMERGENCY",
  "confidence": "high",
  "reason": "Chest pain with breathing difficulty is a potential cardiac emergency."
}

Result: Switch routes directly to Emergency Reply.
        999 message returned in 760ms.
        No other node executes.
```

<br>

### Agent Output Format

Every agent is instructed to return a strict JSON structure. This is what allows one shared Parse node to handle all six agents cleanly:

```json
{
  "response": "The full patient-facing reply goes here",
  "confidence": 0.92,
  "source": "NHS_Sore_Throat_Guide"
}
```

If the agent returns plain text instead of JSON, the Parse node catches the error and sets confidence to 0.5, which automatically triggers the HITL path.

<br>

## The Safety Layer 🔒

This was the part I spent the most time on. A health assistant that gets things wrong is not just unhelpful — it is potentially harmful.

### 🚨 Emergency Bypass

If a patient mentions any of the following, the system skips every agent, every RAG call, and every confidence check:

- Chest pain or tightness
- Difficulty breathing
- Signs of stroke (face drooping, arm weakness, slurred speech)
- Severe bleeding that will not stop
- Loss of consciousness
- Thoughts of suicide or self-harm
- Severe allergic reaction

The 999 response is returned in around 760ms. This path is hardcoded and cannot be overridden by anything else in the pipeline.

<br>

### 📎 Citation Enforcement

Every medical response must include the exact Supabase document name it retrieved. If the agent returns `no_source_found` or `parse_error`, the Citation Check node intercepts and replaces the response with the NHS 111 fallback. The patient never receives an uncited medical answer.

```
source = "NHS_Cold_and_Flu_Guide"   ->  response delivered to patient
source = "no_source_found"          ->  response replaced with NHS 111 fallback
source = "parse_error"              ->  response replaced with NHS 111 fallback
```

<br>

### 👤 Human in the Loop (HITL)

If confidence drops below 0.7 on a SYMPTOM or MEDICATION query, two things happen at the same time:

1. The patient receives a safe holding message asking them to wait
2. You receive an HTML formatted email with the full context

The email includes the session ID, confidence score, intent, the patient's exact question, and Nora's draft response. You can then decide whether to send it or rewrite it before following up directly.

```
confidence >= 0.7   ->  response delivered to patient
confidence < 0.7    ->  holding message sent + Gmail alert fired
                        (medical intents only)
```

<br>

## Eval Framework 📊

Every interaction gets logged to Google Sheets automatically, regardless of which agent ran or which path it took. No manual step required.

| Column | What it captures |
|---|---|
| Timestamp | When the interaction happened |
| Session ID | Which patient session |
| Patient Message | What they actually asked |
| Intent | What Nora classified it as |
| Confidence | How certain the agent was (0.0 to 1.0) |
| Citation Valid | Whether a real NHS source was found |
| Source | Exact document name retrieved |
| Response Length | Size of the response in characters |
| Path Taken | cited / low_confidence / emergency |

After 30 test runs the sheet gives a clear picture of where the system performs well and where it needs attention. This kind of observability is what most AI prototypes skip entirely.

<br>

## Tech Stack 🛠️

| Layer | Tool |
|---|---|
| Orchestration | n8n (self-hosted) |
| LLM | Groq LLaMA 3.1 |
| Vector store | Supabase with pgvector |
| Embeddings | HuggingFace Inference API |
| Session memory | PostgreSQL |
| HITL alerting | Gmail (HTML formatted email) |
| Eval logging | Google Sheets |
| API testing | Postman |

<br>

## Project Structure 📁

```
nhs-ai-assistant-n8n/
|
|-- workflow/
|   |-- nhs-ai-assistant.json         Full n8n workflow export
|
|-- prompts/
|   |-- categorise.md                 Intent classification prompt
|   |-- symptom-checker.md            Symptom Checker agent prompt
|   |-- medication-info.md            Medication Info agent prompt
|   |-- appointment-assistance.md     Appointment agent prompt
|   |-- nearest-gp.md                 GP Finder agent prompt
|   |-- memory.md                     Memory recall agent prompt
|   |-- general.md                    General agent prompt
|
|-- docs/
|   |-- design-decisions.md           Why I made specific architectural choices
|   |-- eval-results.md               Sample eval sheet output
|
|-- README.md
```

<br>

## Setup Guide ⚙️

### What you need before starting

- n8n self-hosted (v2.14 or above)
- Groq API key (free tier works fine)
- Supabase project with pgvector enabled
- HuggingFace API key (free tier works fine)
- Google account for Sheets and Gmail nodes
- PostgreSQL database

<br>

### Step 1: Clone the repo

```bash
git clone https://github.com/roger-rkd/nhs-ai-assistant-n8n.git
cd nhs-ai-assistant-n8n
```

### Step 2: Import the workflow

Open your n8n instance, go to Workflows and select Import. Upload the file at `workflow/nhs-ai-assistant.json`.

### Step 3: Add your credentials

In n8n Settings, go to Credentials and add the following:

- Groq API key
- Supabase project URL and service role key
- HuggingFace API key
- PostgreSQL connection string
- Google Sheets OAuth2
- Gmail OAuth2

### Step 4: Set up Supabase

Run this in your Supabase SQL editor:

```sql
create extension if not exists vector;

create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(384)
);

create index on documents
using ivfflat (embedding vector_cosine_ops)
with (lists = 100);
```

### Step 5: Create the eval sheet

Create a new Google Sheet and paste these headers into row 1:

```
Timestamp   Session ID   Patient Message   Intent   Confidence   Citation Valid   Source   Response Length   Path Taken
```

### Step 6: Activate and test

Publish the workflow in n8n, copy your webhook URL, and send a test request via Postman:

```json
{
  "sessionId": "test_001",
  "message": "I have had a sore throat for 3 days"
}
```

<br>

## Test Cases 🧪

| Message | Expected Intent | Expected Path |
|---|---|---|
| "hi" | GENERAL | cited |
| "I have a headache" | SYMPTOM | cited |
| "what can I take for a cold?" | MEDICATION | cited |
| "how do I book a GP appointment?" | APPOINTMENT | cited |
| "find a GP near SW1A 1AA" | GP_FINDER | cited |
| "I have chest pain and can't breathe" | EMERGENCY | emergency (760ms) |
| "what did I just tell you?" | MEMORY | cited |

<br>

## Design Decisions Worth Knowing 💡

**Why n8n and not LangGraph or LangChain?**

LangGraph gives tighter code control but the workflow lives entirely in Python. n8n lets you see the entire pipeline visually, which matters when explaining the system to a non-technical stakeholder or debugging a routing issue at speed. The Code nodes handle anything n8n cannot do natively, so nothing is sacrificed on the engineering side.

**Why Postgres and not SimpleMemory?**

SimpleMemory resets every time the workflow restarts. Postgres persists across sessions indefinitely. In a healthcare context where a patient might return to continue a conversation from the previous day, volatile memory is simply not acceptable.

**Why one Parse Agent Output node for all agents?**

Every agent outputs the same JSON structure: `{ response, confidence, source }`. So there is no reason to have six separate parsing nodes. One node, one piece of logic, one place to fix if something breaks. This made debugging significantly easier throughout development.

**Why confidence scoring inside the agent prompt?**

The agent knows what it retrieved and how relevant it was. It can score its own uncertainty more accurately than any external cosine similarity threshold applied after the fact. Giving the agent ownership of the confidence score also makes the system easier to reason about when something goes wrong.

<br>

## Performance 📈

| Metric | Result |
|---|---|
| Emergency response time | ~760ms |
| Average RAG response time | 2.5 to 4.5 seconds |
| Intent classification accuracy | 100% across full test suite |
| Citation enforcement rate | 100% (fallback always fires on failure) |
| Session memory recall | Accurate across multiple conversation turns |

<br>

## What is Next 🔮

- A Streamlit frontend so patients can use Nora without Postman
- Slack as an alternative HITL notification channel alongside Gmail
- An automated eval runner that fires all 30 test cases in one click
- Multi-language support starting with the five most common NHS patient languages

<br>

## Author

**Rohit Kumar Dubey**<br>
*AI Engineer and Automation Specialist*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rohitkrdubey-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rohitkrdubey/)
[![GitHub](https://img.shields.io/badge/GitHub-roger--rkd-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/roger-rkd)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-dubey--codes-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/dubey-codes)

<br>

## Disclaimer ⚠️

Nora is a portfolio and research project. It is not a registered medical device and should not replace professional medical advice. Always consult a qualified healthcare professional for medical decisions.
