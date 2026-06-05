🛂 SwiftVisa — AI-Based Visa Eligibility Screening Agent

Intelligent, policy-grounded visa eligibility assessments powered by RAG and LLMs.


📌 Overview
SwiftVisa is an AI-driven platform that evaluates visa eligibility using official immigration policies. Unlike traditional rule-based systems, SwiftVisa leverages dynamic LLM-based reasoning to handle complex, nuanced cases while maintaining compliance with official guidelines — providing users with transparent, explainable, and reliable visa assessments.

🚩 Problem Statement
Current visa eligibility processes suffer from:
ChallengeDescription🧩 Complex Immigration PoliciesIntricate rules that are difficult for applicants to interpret⏳ Time-Consuming Manual ProcessesHeavy workload for officers; delays for applicants🔒 Inflexible Rule-Based SystemsUnable to handle edge cases or dynamic policy changes⚠️ Risk of MisinformationUnverified guidance leads to rejected applications and wasted resources

✨ Features

AI-Driven Eligibility Evaluation — Analyzes user profiles against official immigration policies using Llama
Policy-Grounded Responses — Every decision is backed by retrieved official policy documents
Structured Input Collection — Captures age, nationality, education, employment, income, and visa-specific details via an intuitive web form
Explainable Results — Clear eligibility decisions with relevant policy references and confidence scores
Semantic Policy Search — FAISS-powered similarity search for fast, accurate policy retrieval


🏗️ Architecture
User Input (Streamlit Form)
        │
        ▼
Sentence Transformer (all-MiniLM-L6-v2)
  → Embed user query
        │
        ▼
FAISS Vector Database
  → Retrieve relevant policy chunks (gov.uk documents)
        │
        ▼
RAG Prompt Construction
  → Combine user data + retrieved policy context
        │
        ▼
Llama via Hugging Face API
  → Generate policy-grounded eligibility assessment
        │
        ▼
Streamlit UI
  → Display result, explanation, policy references & confidence score

🧰 Tech Stack
ComponentTechnologyFrontend / UIStreamlitEmbedding ModelSentence Transformers (all-MiniLM-L6-v2)Vector DatabaseFAISSLanguage ModelLlama via Hugging Face APIPolicy Sourcegov.uk official immigration documents

⚙️ How It Works

Document Processing — Official UK immigration policy documents are cleaned and chunked at sentence boundaries for optimal embedding.
Vector Storage — Chunks are embedded with all-MiniLM-L6-v2 and indexed in FAISS for fast retrieval.
User Input — The applicant fills out a structured form (nationality, age, education, employment, income, visa type, etc.).
Policy Retrieval — User inputs are embedded and matched against the FAISS index to retrieve the most relevant policy sections.
LLM Assessment — Retrieved policy chunks + user profile are composed into a prompt for Llama, which generates a detailed, policy-grounded eligibility response.
Result Display — The Streamlit UI presents the eligibility verdict, explanation, and policy references.

Screenshots
<img width="1912" height="1022" alt="Screenshot 2026-01-14 110857" src="https://github.com/user-attachments/assets/0cbe9cb0-07e1-408d-b18b-7becbc747fe0" />
<img width="1917" height="1022" alt="Screenshot 2026-01-14 110914" src="https://github.com/user-attachments/assets/9e1a591e-4f74-4c0a-a510-66ada8f156ae" />
<img width="1917" height="1019" alt="Screenshot 2026-01-14 110931" src="https://github.com/user-attachments/assets/91d054d7-d8b8-49c3-a4b7-5a33ce8be785" />
<img width="1915" height="1000" alt="Screenshot 2026-01-14 111949" src="https://github.com/user-attachments/assets/c5448cc9-6092-451d-8f3c-fcb5129e718b" />


👩‍💻 Author
Elizabeth Reji — Built as part of an AI/ML project to simplify and democratize visa eligibility assessment.
