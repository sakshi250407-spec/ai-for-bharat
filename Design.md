# CarePath AI – Design Document

## Team Information
- **Team Name:** Duo Coders  
- **Team Leader:** Sakshi Rajdeep Tiwari  
- **Hackathon:** AWS AI for Bharat Hackathon  

---

## Problem Statement
Patients lack clear, continuous guidance through complex healthcare journeys, leading to poor treatment adherence, anxiety, and suboptimal health outcomes. There is a need for a personalized, AI-driven patient navigation solution that supports patients after diagnosis without replacing healthcare professionals.

---

## Proposed Solution: CarePath AI
CarePath AI is an intelligent **patient journey navigation system** that transforms complex clinical guidelines into **clear, personalized, step-by-step care pathways**.  
It guides patients on:
- **What to do**
- **When to do it**
- **Why it matters**

CarePath AI is strictly **non-diagnostic**, designed to complement doctors by improving understanding, adherence, and continuity of care.

---

## Key Differentiators
- Focuses on **journey navigation**, not diagnosis
- Converts standardized clinical guidelines into **personalized care paths**
- Context-aware guidance instead of static information
- Maintains **responsible AI boundaries**
- Reduces cognitive burden on both patients and doctors

---

## Unique Selling Proposition (USP)
- **Journey-first approach**
- **Responsible & safe AI**
- **Doctor-friendly workflow**
- **Scalable and inclusive design**
- **Simple, patient-friendly explanations**

---

## Core Features
- Personalized care journey (step-by-step guidance)
- Plain-language medical explanations
- Smart reminders and alerts (appointments, tests, medications)
- Patient-friendly interface (web/mobile)
- Doctor-friendly support layer (content view only)
- Responsible, explainable, non-diagnostic AI

---

## End-to-End Process Flow
1. Patient diagnosis data (non-clinical input)
2. Public clinical guidelines ingestion
3. AI interpretation & rules engine
4. Personalized care journey generation
5. Plain-language explanation layer
6. Reminders & next-step alerts
7. Patient actions (tests, follow-ups, medication adherence)
8. Improved adherence and outcomes

---

## Use Case Overview
- Patients receive:
  - Next-step guidance
  - Test explanations
  - Follow-up reminders
  - Recovery-stage clarity
- Doctors benefit from:
  - Better-informed patients
  - Reduced repetition
  - Improved continuity of care

---

## High-Level System Architecture
**Inputs**
- Public clinical guidelines (WHO, Govt. protocols)
- Synthetic patient profiles (age, condition stage)

**AI Processing Layer**
- NLP + Rules Engine
- Journey Builder
- Explainability & safety guardrails

**Outputs**
- Patient Interface (Web/Mobile)
- Reminder & Notification Engine
- Doctor Support Layer (view-only)

---

## Technology Stack
### AI & Data
- Open-source LLMs & NLP libraries
- Rule-based safety engine
- Synthetic patient data generation

### Application Layer
- Frontend: React / Flutter
- Backend: Node.js / Python (FastAPI)
- APIs for reminders and workflows

### Cloud & Infrastructure
- AWS (Hackathon credits)
- Storage & basic monitoring

### Security & Responsible AI
- Non-diagnostic safety controls
- Explainability layer
- Compliance-ready architecture (HIPAA/GDPR-aware)

---

## Estimated Cost (Prototype / Pilot)
- **AI & Data:** ₹0 – ₹10,000  
- **Security & Responsible AI:** ₹15,000 – ₹30,000  
- **Cloud & Infrastructure:** ₹8,000 – ₹20,000  
- **Development & Engineering:** ₹85,000 – ₹1,40,000  

**Total Estimated Cost:** ₹1.1 – ₹2.0 lakh (approx.)

---

## Impact & Future Scope
- Improved patient adherence & confidence
- Reduced healthcare confusion
- Scalable across conditions and regions
- Expandable to multilingual support
- Integratable with future digital health ecosystems

---

## Conclusion
CarePath AI acts as a **trusted navigation companion** in the healthcare ecosystem—bridging the gap between diagnosis and recovery with clarity, responsibility, and human-centered AI design.
