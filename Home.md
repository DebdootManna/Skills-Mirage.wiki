# Skills Mirage: Comprehensive Project Wiki

This wiki explains the "What" and "Why" behind the Skills Mirage system for HACKaMINeD 2026.

---

## 🏗 What we built and WHY we built it

### 1. Dual-Layer Integrated Architecture
*   **What**: We built a Layer 1 (Job Market Dashboard) that feeds data into a Layer 2 (Worker Intelligence Engine) in real-time.
*   **Why**: Most job portals are static. By building an integrated system, a sudden market shift (like a 20% drop in BPO hiring) immediately updates the worker’s risk score. This demonstrates a "living system" that reacts to economic signals.

### 2. Live Scraper Simulation Engine
*   **What**: A background loop (`backend/scraper.py`) that backfills 1,000+ records and then injects new jobs every 10 seconds.
*   **Why**: Real scraping from LinkedIn/Naukri is slow and prone to CAPTCHAs during a live demo. Our simulation ensures the judges see a "live-updating" dashboard and reactive scores without technical hiccups, while maintaining high-fidelity market signals.

### 3. Hybrid NLP Pipeline (Heuristics + LLM)
*   **What**: We used a rule-based engine for high-speed skill extraction from worker write-ups and Google Gemini 1.5 Flash for complex chatbot reasoning.
*   **Why**: Local LLMs or heavy NLP libraries (like Spacy) can be slow and hard to install across different machines. Our hybrid approach ensures the "core" logic works instantly on any laptop, while the "intelligent" logic (the chatbot) provides top-tier reasoning via the Cloud.

### 4. Bilingual "Context-Aware" Chatbot
*   **What**: A chatbot that doesn't just "chat"—it queries the live database for real numbers (e.g., "How many BPO jobs in Indore?").
*   **Why**: Most chatbots hallucinate. Ours uses a "Retrieval Augmented Generation" (RAG) style logic, where the database results and the worker’s specific risk score are fed into the prompt, ensuring the chatbot gives data-backed career advice.

---

## 📊 Methodology: The AI Risk Score Logic

The score is computed using the following weights:
1.  **Market Factor (60%)**: Based on hiring volume trends and AI tool mentions for that specific job in that specific city.
2.  **Worker Factor (40%)**: Calculated by extracting "protective skills" from the worker's write-up. If a worker knows "ChatGPT" or "Python", their risk score is automatically lowered, regardless of their job title.

---

## 🎓 Reskilling Path Logic

Unlike generic "Take a Python course" advice, our paths are:
*   **City-Specific**: If a user is in Pune, it checks if the target role is actually hiring in Pune.
*   **Time-Bound**: Courses are filtered from NPTEL/SWAYAM to fit an 8–12 week "intensive upskilling" window.
*   **Targeted**: It suggests a specific "Target Role" (e.g., AI Content Reviewer) that has a low AI-vulnerability score in the current market.

---

## 🛠 Stability & Portability (Python 3.12 Switch)

We specifically optimized this project for **Python 3.12**.
*   **Why**: Python 3.14 (the latest experimental version) has breaking changes in its C-API that cause libraries like `protobuf` and `streamlit` to crash. By locking the project to 3.12, we ensure it runs perfectly on any judge's machine during the final demo.

---

## 📈 Future Scalability
*   **Employer View**: Future updates can allow companies to see the "supply gap"—where the talent pipeline is missing specific rising skills in a city.
*   **Early Warning**: Adding a notification system to alert workers *before* hiring declines reach a critical threshold.
