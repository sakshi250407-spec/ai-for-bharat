# Requirements – CarePath AI

## Project Overview
CarePath AI is an intelligent, non-diagnostic patient journey navigation system designed to guide patients step-by-step after diagnosis. It simplifies complex clinical guidelines into personalized, easy-to-understand care paths, improving adherence, reducing anxiety, and supporting better health outcomes while complementing healthcare professionals.

---

## Functional Requirements

### 1. Patient Journey Navigation
- Generate personalized, step-by-step care journeys based on diagnosis and clinical guidelines
- Clearly define stages: Diagnosis → Care → Follow-up → Recovery
- Explain *what to do*, *when to do it*, and *why it matters*

### 2. Plain-Language Medical Explanations
- Translate clinical terminology into simple, patient-friendly language
- Provide contextual explanations without offering medical diagnosis or prescriptions

### 3. Smart Reminders & Alerts
- Medication reminders
- Test and appointment reminders
- Follow-up alerts and next-step notifications

### 4. Personalization
- Use synthetic patient profiles (age, condition stage, general health context)
- Adapt guidance to patient progress and completed actions

### 5. Responsible & Safe AI
- Strictly non-diagnostic behavior
- Guideline-based responses only
- Clear disclaimers and explainability for all outputs

### 6. Doctor-Friendly Support (Optional View)
- Reduce repetitive patient queries
- Provide structured journey summaries for clinicians (view-only)

---

## Non-Functional Requirements

### 1. Usability
- Simple, intuitive interface
- Accessible to non-technical users
- Mobile and web-friendly design

### 2. Scalability
- Designed to scale from pilot to large populations
- Modular architecture for adding new conditions

### 3. Security & Privacy
- No real patient data required for prototype
- Use synthetic or anonymized data
- Compliance-ready architecture (HIPAA / DPDP aligned)

### 4. Performance
- Fast response time for user queries
- Reliable reminder delivery

---

## Technical Requirements

### AI & NLP
- Open-source LLMs
- NLP for guideline interpretation
- Rule-based safety layer to prevent diagnosis

### Backend
- Python / Node.js APIs
- Journey Builder Engine
- Reminder & Notification Engine

### Frontend
- Web app (React / Flutter)
- Patient dashboard
- Simple visual care timelines

### Data Sources
- Public clinical guidelines (WHO, government protocols)
- Synthetic patient data only

### Cloud & Infrastructure
- AWS (preferred for hackathon)
- Basic hosting, storage, and monitoring

---

## Constraints

- Must not replace doctors or provide diagnosis
- Hackathon-scale infrastructure only
- Limited budget and development time
- Compliance handled at architecture level

---

## Assumptions

- Patients have basic smartphone or web access
- Clinical guidelines are publicly available
- Prototype focuses on 1–2 conditions for demo

---

## Future Enhancements

- Multilingual support
- Voice-based guidance
- Integration with hospital systems
- Doctor feedback loop
- Wearable data integration

---

## Success Metrics

- Improved patient adherence
- Reduced patient confusion
- Positive usability feedback
- Clear, explainable AI outputs
