# Skills Mirage: Project Development & Operational Workflow

This document provides a step-by-step guide for examiners to understand how the "Skills Mirage" system was architected, developed, and how it operates during a live demo.

---

## 🛠 Phase 1: Data Architecture & Modeling

### 1. Database Schema Design
*   **Action**: Designed a relational SQLite schema using **SQLAlchemy**.
*   **Logic**: Created tables for `JobListing` (raw signals), `VulnerabilityScore` (analyzed metrics), and `Course` (reskilling resources).
*   **Why**: This ensures that data from the scrapers (Layer 1) can be indexed and queried efficiently by the intelligence engine (Layer 2).

### 2. Knowledge Base Seeding
*   **Action**: Pre-populated the system with 2,400+ course categories and real-world links from **NPTEL**, **SWAYAM**, and **PMKVY**.
*   **Logic**: Mapped specific skills (e.g., "Python", "Digital Marketing") to these courses to enable the reskilling generator.

---

## 📈 Phase 2: Layer 1 - Live Market Intelligence

### 1. The Scraper Simulation Engine (`backend/scraper.py`)
*   **Action**: Developed a background process that simulates high-frequency scraping.
*   **Step-by-Step**:
    1.  **Backfill**: On startup, the system generates 1,000+ historical job records to populate initial charts.
    2.  **Live Tick**: Every 10 seconds, it generates 5–15 new job listings for 20+ Indian cities.
    3.  **Analysis**: The engine recalculates the "AI Vulnerability Index" for each city-role pair based on the latest 30-day hiring trends and the frequency of AI tool mentions in new JDs.

### 2. Dashboard Visualization (`frontend/app.py`)
*   **Action**: Built a **FastAPI** to **Streamlit** pipeline.
*   **Logic**: The frontend fetches live JSON data from the backend and renders it using **Plotly**. This satisfies the "No Static CSVs" requirement.

---

## 🧠 Phase 3: Layer 2 - Worker Intelligence Engine

### 1. Hybrid NLP Skill Extraction (`backend/nlp_engine.py`)
*   **Action**: Implemented a rule-based extraction engine to process the 100–200 word worker write-up.
*   **Step-by-Step**:
    1.  **Normalization**: Text is converted to lowercase and cleaned.
    2.  **Keyword Matching**: Extracts "Hidden Skills" (e.g., leadership, reporting) and "Modern Tools" (e.g., ChatGPT, SQL).
    3.  **Aspiration Analysis**: Uses heuristic patterns (e.g., "I want to learn...") to identify the worker's career goal.

### 2. Dynamic Risk Scoring (`backend/main.py`)
*   **Action**: Developed an integration logic that combines personal and market data.
*   **The Math**:
    *   Takes the **Base Score** from Layer 1 for the user's city and role.
    *   Adds/Subtracts points based on the **NLP extraction** (e.g., knowing AI tools reduces risk).
    *   Adjusts for **Years of Experience**.

---

## 🎓 Phase 4: Reskilling & Chatbot Delivery

### 1. Reskilling Path Generator
*   **Action**: Created a matching algorithm that maps the "Skill Gap" to the seeded course database.
*   **Verification Step**: Before recommending a path, the system queries Layer 1 to ensure the **Target Role** is currently hiring in the user's city.

### 2. Context-Aware Bilingual Chatbot
*   **Action**: Integrated **Google Gemini 1.5 Flash** using a custom **RAG (Retrieval-Augmented Generation)** prompt.
*   **Step-by-Step Workflow**:
    1.  **Query Handling**: Checks if the user asked for a specific number (e.g., "Jobs in Indore"). If so, it queries the database directly.
    2.  **Context Injection**: For career questions, it feeds the user's Risk Score, Market Signals, and Profile into the LLM.
    3.  **Language Detection**: If the input is in Hindi, the prompt instructs the LLM to provide a native Hindi response.

---

## 🏁 Phase 5: Testing & Validation

### 1. Layer Propagation Test
*   **Step**: Wait for the scraper to run for 1 minute (observe terminal logs).
*   **Result**: Check the dashboard. Notice the "Hiring Trend" shifting. Re-run a worker's risk score and verify it has changed based on the new market data.

### 2. Multilingual Logic Test
*   **Step**: Input a write-up in English but ask a question in Hindi.
*   **Result**: Verify the chatbot understands the English context but respects the user's language choice.

---

### Summary for Examiners:
The system is built to be **self-correcting** and **real-time**. It does not rely on static assumptions about the Indian job market; it builds its own internal intelligence by constantly listening to "market signals" and translating them into "worker actions."
