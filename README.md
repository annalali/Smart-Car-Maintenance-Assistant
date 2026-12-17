<img width="759" height="820" alt="diagram" src="https://github.com/user-attachments/assets/7dec3a6e-bfcf-45bb-bd78-5cac00fe2b0d" /># Smart-Car-Maintenance-Assistant
Multi-Agent AI Car Maintenance Assistant with Cross-Lingual RAG &amp; Security Guardrails

<div align="right">

🌐 **Language / اللغة:** **English** | [العربية (Arabic)](./README_AR.md)

</div>

# 🚗 Haval Jolion 2023 Smart Maintenance Assistant
### Multi-Agent AI System with Cross-Lingual RAG & End-to-End Security Guardrails

[![Live Demo](https://shields.io🤗%20Hugging%20Face-Live%20Demo-blue)](https://huggingface.co)
[![Framework](https://shields.io)](https://github.com)
[![Vector DB](https://shields.io)](https://trychroma.com)
[![LLM](https://shields.io)](https://groq.com)

---

## 📌 1. Project Overview

**Haval Jolion 2023 Smart Maintenance Assistant** is an agentic AI system built to help vehicle owners diagnose mechanical and electrical faults, estimate periodic maintenance costs in Saudi Arabia, and make safe repair decisions.

* **Target Users:** Everyday vehicle owners (specifically Haval Jolion 2023 drivers) and automotive service center technicians.
* **Problem Definition:** Drivers often struggle to know whether a sudden fault is a safe Do-It-Yourself (**DIY**) fix (e.g., blown fuse, low tire pressure) or a critical safety hazard requiring immediate workshop intervention (e.g., brake or fuel pump failure). Furthermore, official owner's manuals are written in dense English technical jargon and are disconnected from the vehicle's actual repair history.
* **Why AI Agents?** Unlike a single-prompt chatbot, a multi-agent architecture enforces deterministic safety routing, performs **Cross-Lingual RAG** (translating colloquial Arabic queries to search English technical manuals), correlates faults with real historical service invoices, and applies multi-layer privacy and security guardrails.

---

## 📂 2. Project Structure

```text
haval-jolion-ai-assistant/
├── app.py                  # Main application: LangGraph multi-agent workflow, RAG, Security & Gradio UI
├── requirements.txt        # Python dependencies
├── jolion_manual.pdf       # Official Haval Jolion Owner's Manual (ingested via PyPDF)
├── security_flow.png       # Visual diagram of the AI Agent security pipeline
├── README.md               # Project documentation (English)
└── README_AR.md            # Project documentation (Arabic / العربية)



🏗️ 3. Architecture Diagram

The system is orchestrated as a stateful directed graph (LangGraph StateGraph) with two conditional decision points (route_after_guardrail and route_after_triage):

                         [ 👤 User Query (Arabic / English) ]
                                         │
                                         ▼
                        ┌─────────────────────────────────┐
                        │  1. Input & Privacy Guardrail   │ ──❌ (Prompt Injection / Out-of-Scope)
                        │ (PII Masking + Threat Detection)│ ──────────► [ 🚫 Block & Audit Log ]
                        └─────────────────────────────────┘
                                         │ ✅ Valid Automotive Query
                                         ▼
                        ┌─────────────────────────────────┐
                        │  2. Cross-Lingual RAG & Search  │ ◄──► [ 📚 ChromaDB (Manual + Schedule) ]
                        │ (Query Translation + History)   │ ◄──► [ 🧾 Real Service Invoices (JSON) ]
                        └─────────────────────────────────┘ ◄──► [ 🌐 Tavily Live Web Search ]
                                         │
                                         ▼
                        ┌─────────────────────────────────┐
                        │   3. Safety & Triage Agent      │
                        │    (Mechanical Risk Decision)   │
                        └─────────────────────────────────┘
                                   ╱            ╲
                   ✅ Low-Risk (DIY)            ⚠️ High-Risk / Recurring (WORKSHOP)
                                 ╱                ╲
                                ▼                  ▼
              ┌──────────────────────────┐  ┌──────────────────────────┐
              │    4A. DIY Repair Agent  │  │  4B. Workshop Referral   │
              │ (Step-by-Step Fix & Cost)│  │ (Safety Alert + Tech Card│
              └──────────────────────────┘  └──────────────────────────┘
                                 ╲                ╱
                                  ▼              ▼
                        ┌─────────────────────────────────┐
                        │   5. Output Sanitization Agent  │
                        │ (Final PII Check + Audit Logger)│
                        └─────────────────────────────────┘
                                         │
                                         ▼
                        [ 💬 Bilingual Response + Execution Metrics ]


🔄 4. Workflow Explanation

1. Input Validation & PII Masking: When a user submits a query, the Input Guardrail masks sensitive identifiers (VIN, Plate Number, National ID, Phone, IBAN) via regex rules and blocks prompt injection attacks or non-automotive requests.
2. Cross-Lingual Retrieval & History Correlation: The RAG & History Agent translates user symptoms into English technical keywords (Query Translation), retrieves top-k chunks from ChromaDB (Owner's Manual + Saudi periodic maintenance schedule & SAR prices), fetches live web context via Tavily, and loads the vehicle's 9 real maintenance invoices.
3. Conditional Risk Routing: The Safety Triage Agent evaluates mechanical risk—routing minor checks and cost inquiries to DIY, while routing safety-critical or recurring issues (e.g., fuel pump, vacuum brake booster, overheating) to WORKSHOP.
4. Action Generation & Output Sanitization: The designated worker agent generates a structured response in the user's language (including a bilingual mechanic report card with part numbers for workshop cases). Finally, the Output Sanitization Agent verifies zero PII leakage and records execution time and RAG focus scores to the Live Audit Log.


🤖 5. Agents and Their Roles


Agent	Role & Responsibility
1. Input & Privacy Guardrail Agent
	Sanitizes incoming prompts using regex-based PII Masking, detects Prompt Injection / Jailbreak patterns, and filters out-of-scope queries.
2. Cross-Lingual RAG & History Agent
	Performs Query Translation, queries ChromaDB with semantic focus scoring, queries Tavily Web Search, and correlates findings with real service invoices.
3. Safety & Triage Agent
	Acts as a mechanical safety officer. Decides whether the fault is safe for DIY intervention or requires mandatory WORKSHOP escalation.
4A. DIY Repair Agent
	Generates clear, numbered self-repair steps, required tools, official maintenance cost comparisons (Dealership vs. Mobil), and safety stop-conditions.
4B. Workshop Referral Agent
	Issues immediate safety warnings, analyzes recurring repairs from past invoices (with exact part codes), and generates a bilingual technical report card for the mechanic.
5. Output Sanitization & Audit Agent
	Scans the final AI output to guarantee zero PII leakage, records execution latency & RAG similarity scores, and updates the live security audit table.


🛠️ 6. Technologies & AI Tools Used

• Agent Orchestration: LangGraph (StateGraph, conditional routing, recursion_limit) & LangChain Core
• LLM Inference: Groq API (openai/gpt-oss-120b)
• Vector Database & Embeddings: ChromaDB + Sentence-Transformers (all-MiniLM-L6-v2)
• Document Ingestion & Web Search: PyPDF (Owner's Manual PDF parser) & Tavily Search API
• Security & Observability: Custom Regex PII Masking, Prompt Injection Guardrails, Latency & Focus Telemetry, Pandas Audit Dataframe
• Frontend & Cloud Deployment: Gradio (Bilingual RTL/LTR dynamic UI) hosted on Hugging Face Spaces


⚙️ 7. Installation and Setup Instructions


Prerequisites

• Python 3.10+
• A valid Groq API Key (GROQ_API_KEY)
• (Optional) A Tavily API Key (TAVILY_API_KEY) for live web search

Local Setup

1. Clone the repository:
bash
git clone https://github.com
cd haval-jolion-ai-assistant

2. Install dependencies:
bash
pip install -r requirements.txt

3. Set environment variables:
bash
export GROQ_API_KEY="your_groq_api_key_here"
export TAVILY_API_KEY="your_tavily_api_key_here"


🚀 8. How to Run the Project


Option A: Live Cloud Demo (Recommended)

Access the deployed application directly on Hugging Face Spaces:
👉 huggingface.co

Option B: Run Locally
python app.py

Open http://127.0.0.1:7860 in your browser. Use the top language toggle to switch seamlessly between العربية (RTL) and English (LTR), test the built-in scenarios, and inspect individual agent outputs in the Agents & Security Audit tab.


🔮 9. Future Improvements

• OBD-II Bluetooth Integration: Connect directly to a vehicle's OBD-II scanner to read live diagnostic trouble codes (DTCs) and sensor telemetry automatically.
• Automated Invoice OCR Pipeline: Allow users to upload photos of new maintenance receipts directly in the UI to extract and append service records automatically using Vision-Language Models.
• Voice-First Hands-Free Mode: Integrate Whisper speech-to-text and TTS so drivers can interact safely while parked during roadside emergencies.
• Multi-Vehicle Support: Expand the vector knowledge base to support additional vehicle makes and models with user-specific profiles.

