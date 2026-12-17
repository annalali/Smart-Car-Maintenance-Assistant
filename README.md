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

![Uploading diagram.svg…]<svg class="dark " xmlns="http://www.w3.org/2000/svg" viewBox="0 0 759 820" width="759" height="820" id="m2c9da8__root" data-diagram-type="ascii"><style>.mercat text{font-family:'Google Sans',Roboto,Arial,sans-serif;fill:var(--m-text);dominant-baseline:central}.mercat .m-node .m-shape{fill:var(--m-node-fill);stroke:var(--m-node-stroke);stroke-width:1.5px}.mercat .m-edge .m-path{fill:none;stroke:var(--m-line);stroke-width:1.5px}.mercat .m-note .m-shape{fill:var(--m-note-fill);stroke:var(--m-note-stroke);stroke-width:1px}.mercat .m-note .m-label{fill:var(--m-note-text)}.mercat .t-heading{font-size:14px;font-weight:600}.mercat .t-label{font-size:13px;font-weight:500}#m2c9da8__root{--m-bg:#ffffff;--m-text:#1f1f1f;--m-line:#80868b;--m-node-fill:#f8f9fa;--m-node-stroke:#747775;--m-note-fill:#fef9e7;--m-note-stroke:#f39c12;--m-note-text:#1f1f1f}#m2c9da8__root.dark{--m-bg:#1f1f1f;--m-text:#e3e3e3;--m-line:#ababab;--m-node-fill:#2d2e30;--m-node-stroke:#8e918f;--m-note-fill:#69550d;--m-note-stroke:#f39c12;--m-note-text:#e3e3e3}#m2c9da8__root .outer-box{fill:var(--m-text);stroke:var(--m-node-stroke);stroke-width:1.75px;fill-opacity:0.06}#m2c9da8__root .rect-pill{fill:var(--m-bg);stroke:var(--m-node-stroke);stroke-width:1.5px}#m2c9da8__root .header-text{fill:var(--m-text);font-size:14px;font-weight:600;white-space:pre}#m2c9da8__root .label-text{fill:var(--m-text);font-size:13px;font-weight:500;white-space:pre}#m2c9da8__root .arrow-line,#m2c9da8__root .bus-line{fill:none;stroke:var(--m-line);stroke-width:1.5px;stroke-linecap:round;stroke-linejoin:round}#m2c9da8__root .annotation-text{fill:var(--m-text);font-size:12px;font-weight:500;white-space:pre}#m2c9da8__root text{font-family:Google Sans Mono, Roboto Mono, monospace}</style><g class="mercat mercat-ascii"><defs><marker id="m2c9da8__mk-arrow" refX="9.45" refY="3.4" markerWidth="10.8" markerHeight="6.8" markerUnits="userSpaceOnUse" orient="auto-start-reverse"><path d="M 0 0 L 10.8 3.4 L 0 6.8 Z" class="m-marker" fill="var(--m-line)" stroke="none"/></marker></defs><g class="m-node shape outer cluster" id="m2c9da8__node__n0" data-role="step"><rect x="100" y="80" width="297.5" height="88" class="m-shape outer-box"/><text x="244.5" y="113" class="m-label t-heading header-text" text-anchor="middle">1. Input &amp; Privacy Guardrail</text><text x="244.5" y="135" class="m-label t-heading header-text" text-anchor="middle">(PII Masking + Threat Detection)</text></g><g class="m-node shape outer cluster" id="m2c9da8__node__n1" data-role="step"><rect x="100" y="212" width="297.5" height="88" class="m-shape outer-box"/><text x="244.5" y="245" class="m-label t-heading header-text" text-anchor="middle">2. Cross-Lingual RAG &amp; Search</text><text x="244.5" y="267" class="m-label t-heading header-text" text-anchor="middle">(Query Translation + History)</text></g><g class="m-node shape outer cluster" id="m2c9da8__node__n2" data-role="step"><rect x="100" y="344" width="297.5" height="88" class="m-shape outer-box"/><text x="244.5" y="377" class="m-label t-heading header-text" text-anchor="middle">3. Safety &amp; Triage Agent</text><text x="244.5" y="399" class="m-label t-heading header-text" text-anchor="middle">(Mechanical Risk Decision)</text></g><g class="m-node shape outer cluster" id="m2c9da8__node__n3" data-role="step"><rect x="15" y="520" width="238" height="88" class="m-shape outer-box"/><text x="129.75" y="553" class="m-label t-heading header-text" text-anchor="middle">4A. DIY Repair Agent</text><text x="129.75" y="575" class="m-label t-heading header-text" text-anchor="middle">(Step-by-Step Fix &amp; Cost)</text></g><g class="m-node shape outer cluster" id="m2c9da8__node__n4" data-role="step"><rect x="270" y="520" width="238" height="88" class="m-shape outer-box"/><text x="384.75" y="553" class="m-label t-heading header-text" text-anchor="middle">4B. Workshop Referral</text><text x="384.75" y="575" class="m-label t-heading header-text" text-anchor="middle">(Safety Alert + Tech Card</text></g><g class="m-node shape outer cluster" id="m2c9da8__node__n5" data-role="step"><rect x="100" y="652" width="297.5" height="88" class="m-shape outer-box"/><text x="244.5" y="685" class="m-label t-heading header-text" text-anchor="middle">5. Output Sanitization Agent</text><text x="244.5" y="707" class="m-label t-heading header-text" text-anchor="middle">(Final PII Check + Audit Logger)</text></g><g class="m-node shape inner" id="m2c9da8__node__n6" data-role="step"><rect x="102" y="15" width="302" height="20" rx="3" ry="3" class="m-shape rect-pill"/><text x="253" y="25" class="m-label t-label label-text" text-anchor="middle">👤 User Query (Arabic / English)</text></g><g class="m-node shape inner" id="m2c9da8__node__n7" data-role="step"><rect x="510" y="125" width="200" height="20" rx="3" ry="3" class="m-shape rect-pill"/><text x="610" y="135" class="m-label t-label label-text" text-anchor="middle">🚫 Block &amp; Audit Log</text></g><g class="m-node shape inner" id="m2c9da8__node__n8" data-role="step"><rect x="450.5" y="235" width="293.5" height="20" rx="3" ry="3" class="m-shape rect-pill"/><text x="597.25" y="245" class="m-label t-label label-text" text-anchor="middle">📚 ChromaDB (Manual + Schedule)</text></g><g class="m-node shape inner" id="m2c9da8__node__n9" data-role="step"><rect x="450.5" y="257" width="293.5" height="20" rx="3" ry="3" class="m-shape rect-pill"/><text x="597.25" y="267" class="m-label t-label label-text" text-anchor="middle">🧾 Real Service Invoices (JSON)</text></g><g class="m-node shape inner" id="m2c9da8__node__n10" data-role="step"><rect x="450.5" y="279" width="242.5" height="20" rx="3" ry="3" class="m-shape rect-pill"/><text x="571.75" y="289" class="m-label t-label label-text" text-anchor="middle">🌐 Tavily Live Web Search</text></g><g class="m-node shape inner" id="m2c9da8__node__n11" data-role="step"><rect x="102" y="785" width="378.5" height="20" rx="3" ry="3" class="m-shape rect-pill"/><text x="291.25" y="795" class="m-label t-label label-text" text-anchor="middle">💬 Bilingual Response + Execution Metrics</text></g><g class="m-edge" id="m2c9da8__edge__n2__n3__0" data-role="connector"><line x1="197.75" y1="432" x2="172.63" y2="518.7" class="m-path arrow-line" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n2__a3__0" data-role="connector"><line x1="308.25" y1="432" x2="315.67" y2="457.6" class="m-path arrow-line"/></g><g class="m-edge" id="m2c9da8__edge__a3__n4__0" data-role="connector"><line x1="319.96" y1="472.4" x2="333.37" y2="518.7" class="m-path arrow-line" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n3__n5__0" data-role="connector"><line x1="180.75" y1="608" x2="188.99" y2="650.67" class="m-path arrow-line" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n4__n5__0" data-role="connector"><line x1="325.25" y1="608" x2="317.01" y2="650.67" class="m-path arrow-line" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n0__a0__0" data-role="connector"><line x1="397.5" y1="113" x2="418.75" y2="113" class="m-path bus-line"/></g><g class="m-edge" id="m2c9da8__edge__n0__n7__0" data-role="connector"><line x1="397.5" y1="135" x2="508.65" y2="135" class="m-path arrow-line" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n1__n8__0" data-role="connector"><line x1="398.85" y1="245" x2="449.15" y2="245" class="m-path arrow-line" marker-start="url(#m2c9da8__mk-arrow)" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n1__n9__0" data-role="connector"><line x1="398.85" y1="267" x2="449.15" y2="267" class="m-path arrow-line" marker-start="url(#m2c9da8__mk-arrow)" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n1__n10__0" data-role="connector"><line x1="398.85" y1="289" x2="449.15" y2="289" class="m-path arrow-line" marker-start="url(#m2c9da8__mk-arrow)" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n6__n0__0" data-role="connector"><line x1="248.75" y1="35" x2="248.75" y2="78.65" class="m-path arrow-line" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n0__n1__0" data-role="connector"><line x1="248.75" y1="168" x2="248.75" y2="210.65" class="m-path arrow-line" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n1__n2__0" data-role="connector"><line x1="248.75" y1="300" x2="248.75" y2="342.65" class="m-path arrow-line" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-edge" id="m2c9da8__edge__n5__n11__0" data-role="connector"><line x1="248.75" y1="740" x2="248.75" y2="783.65" class="m-path arrow-line" marker-end="url(#m2c9da8__mk-arrow)"/></g><g class="m-node m-note" id="m2c9da8__note__a0" data-role="annotation"><text x="423" y="113" class="m-label t-label annotation-text" text-anchor="start">❌ (Prompt Injection / Out-of-Scope)</text></g><g class="m-node m-note" id="m2c9da8__note__a1" data-role="annotation"><text x="261.5" y="179" class="m-label t-label annotation-text" text-anchor="start">✅ Valid Automotive Query</text></g><g class="m-node m-note" id="m2c9da8__note__a2" data-role="annotation"><text x="57.5" y="465" class="m-label t-label annotation-text" text-anchor="start">✅ Low-Risk (DIY)</text></g><g class="m-node m-note" id="m2c9da8__note__a3" data-role="annotation"><text x="295.5" y="465" class="m-label t-label annotation-text" text-anchor="start">⚠️ High-Risk / Recurring (WORKSHOP)</text></g></g></svg>()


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

