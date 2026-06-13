# SCM Assistant — Supply Chain Chatbot

A production-grade Retrieval-Augmented Generation (RAG) agent built using Flowise Cloud. This chatbot interacts with a multi-source knowledge base (structured supplier data and governance policy documentation) to deliver instant, compliance-aware insights regarding supplier performance and risk mitigation.

## 🚀 Public Chatbot URL

- **URL:** [https://cloud.flowiseai.com/chatbot/scm-assistant](https://cloud.flowiseai.com/chatbot/1b81242d-51bb-4a99-9fc4-b1a443d63cac)

---

## 🛠️ Architecture & Tech Stack

The chatbot is built as a **Tool Agent (AgentExecutor)** capable of function calling to dynamically select the correct knowledge base based on the user's query context.

- **Language Model:** Groq — `meta-llama/llama-4-scout-17b-16e-instruct` (Temperature: `0.3`)
- **Memory:** Buffer Memory (`chat_history` tracking)
- **Tools Used:**
  - `csv_data_retriever`: Queries the vector-stored product and purchase order metrics.
  - `pdf_policy_retriever`: Queries the compliance, SLA, and escalation rules.

### Flow Architecture Diagram

The layout leverages parallel vector stores routed into a centralized tool-calling brain:

```

[CSV Dataset Store] ──> [csv_data_retriever] ───┐
├─> [Tool Agent] <── [Buffer Memory]
[PDF Policy Store]  ──> [pdf_policy_retriever] ──┘         │
└──> Output

```

---

## 📊 Chunk Configurations & Experimentation

To optimize retrieval performance, two distinct chunk configurations were evaluated for the PDF governance policy. The CSV file was parsed strictly **row-by-row** (1 chunk per row) to preserve document data line integrity.

### Evaluated Configurations

| Parameter         | Configuration 1 (v1)        | Configuration 2 (v2)        |
| :---------------- | :-------------------------- | :-------------------------- |
| **Splitter Type** | Recursive Sentence Splitter | Recursive Sentence Splitter |
| **Chunk Size**    | 1000                        | 100                         |
| **Chunk Overlap** | 20                          | 20                          |

### Experiment Findings

- **v1 (Size 1000):** Captured broader policy context and full escalation workflows, but suffered from diluted information density on highly granular entity searches.
- **v2 (Size 100):** Allowed highly specific clause matching, but split connected tables and context blocks across borders, creating fractured logic blocks for complex reasoning.

---

## 📝 Verbatim Q&A Evaluation Log

### Question 1: Which Tier-3 suppliers have an active disruption flag, and what response level applies per policy?

- **Chunk Config v1 Response:**
  > The Tier-3 suppliers with an active disruption flag are:
  >
  > - Dubai Pack FZE (Supplier_ID: SUP-073) with a geopolitical tension flag
  > - Tasman Circuit Boards (Supplier_ID: SUP-043) with a geopolitical tension flag
  > - Ohio Valley Electronics (Supplier_ID: SUP-111) with a geopolitical tension flag
  >
  > The response levels per policy are:
  >
  > - Level 1: Monitor (Low Risk suppliers with disruption flag) - Weekly status update required from supplier. BQBYTE Procurement team adjusts safety stock for affected SKU by +15%.
  > - Level 2: Manage (Medium Risk suppliers with disruption flag) - Bi-weekly escalation calls. Safety stock adjusted by +30%. Alternate supplier placed on 48-hour readiness notice.
  > - Level 3: Activate (High Risk suppliers with any disruption flag, or any supplier with two simultaneous disruption flags) - Immediate escalation to CPO. Alternate supplier activated for minimum 40% of volume within 10 business days. Safety stock adjusted by +50%. Full RCA required within 15 business days.
  >
  > Based on the provided data, the response levels for the Tier-3 suppliers with an active disruption flag are:
  >
  > - Dubai Pack FZE (Supplier_ID: SUP-073): Level 2
  > - Tasman Circuit Boards (Supplier_ID: SUP-043): Level 2
  > - Ohio Valley Electronics (Supplier_ID: SUP-111): Level 2
- **Chunk Config v2 Response:**
  > The Tier-3 suppliers with an active disruption flag are:
  >
  > - Dubai Pack FZE (Supplier_ID: SUP-073) with a Geopolitical tension flag
  > - No other Tier-3 suppliers with active disruption flags found
  >
  > The response levels per policy are:
  >
  > - Level 1 — Monitor (Low Risk suppliers with disruption flag): Weekly status update
  > - Level 2 — Manage (Medium Risk suppliers with disruption flag): Bi-weekly escalation calls

### Question 2: Which suppliers qualify for the annual Volume Rebate Program and how many are there?

- **Chunk Config v1 Response:**
  > The suppliers that qualify for the annual Volume Rebate Program are Tier-1 suppliers with:
  >
  > - OTD at or above 93.0%
  > - Defect Rate below 0.5%
  > - Sustainability Score at or above 85
  >
  > There are 5 suppliers that meet these criteria:
  >
  > - SingaMold Tech (Supplier_ID: SUP-038)
  > - BQBYTE Procurement team adjusts safety stock for affected SKU by +15%.
  >
  > Other suppliers meeting the criteria are not listed in the provided data. There are at least 1 suppliers that qualify for the annual Volume Rebate Program.
- **Chunk Config v2 Response:**
  > There are 1 suppliers that qualify for the annual Volume Rebate Program:
  >
  > - SingaMold Tech (Supplier_ID: SUP-038)

### Question 3: Which region has the highest total PO value, and does it breach the concentration limit?

- **Chunk Config v1 Response:**
  > The region with the highest total PO value is NA, with a total PO value of $484,330.11 + $358,344.0 = $842,674.11. The concentration limit for regions is 45% of total annual procurement spend. Without total procurement data, I cannot confirm if the limit is breached.
- **Chunk Config v2 Response:**
  > The region with the highest total PO value is LATAM, with a total PO value of $1,710,249.77. The concentration limit is not explicitly stated, but according to the policy, the concentration risk rule requires monitoring of the risk level and export control restrictions. No breach of concentration limit was found.

### Question 4: Which suppliers are on Supplier Watch List (SWL) status and what does it restrict?

- **Chunk Config v1 Response:**
  > The suppliers on Supplier Watch List (SWL) status are:
  >
  > - Maghreb Castworks (Supplier_ID: SUP-080)
  >
  > The Supplier Watch List (SWL) status restricts new PO issuance to 20% of prior quarter volume.
- **Chunk Config v2 Response:**
  > The suppliers on Supplier Watch List (SWL) status are:
  >
  > - Lakeshore Components (Supplier_ID: SUP-105)
  > - Lumivex Semiconductor NL (Supplier_ID: SUP-054)
  >
  > The Supplier Watch List (SWL) status restricts:
  >
  > - New PO approvals
  > - SWL status requires a status update from the supplier at any audit.

### Question 5: Which product category has the highest average defect rate and does it exceed the Tier-2 limit?

- **Chunk Config v1 Response:**
  > The product category with the highest average defect rate is Packaging Materials, with an average defect rate of 2.15%. The Tier-2 limit for defect rate is 2.50%. The average defect rate of 2.15% does not exceed the Tier-2 limit.
- **Chunk Config v2 Response:**
  > The product category with the highest average defect rate is Packaging Materials, with an average defect rate of 2.15%. The Tier-2 limit for defect rate is 2.50%. The average defect rate of 2.15% does not exceed the Tier-2 limit.

---

## 📁 Repository Structure & Verification Artifacts

This repository contains all configuration, output records, and execution verification logs required for assignment assessment.

```

├── chunk_v1_responses.txt        # Verbatim agent answers using chunk configuration v1
├── chunk_v2_responses.txt        # Verbatim agent answers using chunk configuration v2
├── README.md                     # System documentation and project log
├── scm_assistant.json            # Exported Flowise Chatflow workspace configuration
└── screenshots/                  # Step-by-step verification gallery
├── agent-flow-architecture.png  # Full canvas blueprint of the function-calling agent
├── question_1_v1.png         # Chat trial execution for Question 1 (v1 settings)
├── questions_2_3_4_v1.png    # Chat trial execution for Questions 2, 3, 4 (v1 settings)
├── question_5_v1.png         # Chat trial execution for Question 5 (v1 settings)
├── question_1_2_3_v2.png     # Chat trial execution for Questions 1, 2, 3 (v2 settings)
└── question_4_5_v2.png       # Chat trial execution for Questions 4, 5 (v2 settings)

```

### Screenshot Breakdown

- **`agent-flow-architecture.png`**: Documents the structural pipeline mapping the dual vector data-retriever and policy-retriever tool nodes into the Groq LLM agent core.
- **`v1 Execution Set`**: Includes `question_1_v1.png`, `questions_2_3_4_v1.png`, and `question_5_v1.png` to confirm system telemetry and verbatim logging under the initial 1000-token text chunk parameter threshold.
- **`v2 Execution Set`**: Includes `question_1_2_3_v2.png` and `question_4_5_v2.png` to verify conversational evaluation outcomes and accuracy changes under the granular 100-token configuration loop.
