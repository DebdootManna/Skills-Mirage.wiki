# Skills Mirage: Comprehensive Project Wiki

This wiki contains the deep-dive technical details and setup guides for the Skills Mirage system.

---

## 1. How to Add Your Gemini API Key (Step-by-Step)

To enable the advanced context-aware chatbot and full Hindi support, you need to provide a Google Gemini API Key.

### Step 1: Get Your API Key
1.  Go to the [Google AI Studio (Gemini API)](https://aistudio.google.com/).
2.  Sign in with your Google account.
3.  Click on **"Get API Key"** on the left sidebar.
4.  Click **"Create API Key in new project"** and copy the resulting string (e.g., `AIzaSy...`).

### Step 2: Configure the Environment
1.  In the root directory of this project, create a new file named `.env`.
2.  Add the following line to the file, replacing `YOUR_KEY` with the key you just copied:
    ```env
    GEMINI_API_KEY=YOUR_KEY
    ```
3.  Save the file. The backend will automatically detect this key on the next restart.

---

## 2. Risk Scoring Methodology

The **AI Risk Score (0–100)** is not a static number. It is calculated dynamically using three primary signals:

### A. Layer 1 Market Signals (Base)
*   **Hiring Volume Decline**: Roles showing a >20% decline in postings over 30 days are flagged.
*   **AI Tool Mentions**: We track the increase of tools like "ChatGPT", "Midjourney", or "Copilot" in Job Descriptions for that role.
*   **Role Replacement Ratio**: High-volume, low-complexity roles (like Data Entry or BPO Voice) are assigned a higher base vulnerability multiplier.

### B. Worker-Specific Personalization (Adjustment)
*   **Extracted Skills**: If the worker’s write-up shows they already use modern tools (e.g., Python, SQL, ChatGPT), their risk score is lowered by 5-15 points.
*   **Experience Weight**: Very junior (<2 years) or very senior (>15 years) roles in at-risk sectors are given a slight risk premium due to training needs or higher cost-to-company.

### C. The Formula (Simplified)
`Personal Score = [Base Job Vulnerability] + (Exp Adjustment) - (Skill/Tool Bonus)`

---

## 3. Reskilling Path Generator

Our system generates a week-by-week plan that is:
1.  **Time-bound**: Usually 8–12 weeks.
2.  **Verified**: Every target role is checked against live Layer 1 data to ensure that role is actually hiring in the worker's city.
3.  **Cost-free**: Primarily uses NPTEL (IIT-run), SWAYAM, and PMKVY resources.

### Example Path Logic
If a BPO Voice worker in Pune is at high risk, the system:
1.  Identifies "AI Content Reviewer" or "Data Analyst" as a safer, hiring-rich role in Pune.
2.  Queries the course database for "Data Basics" and "AI Fundamentals".
3.  Constructs a 10-week schedule starting from the basics.

---

## 4. Chatbot Question Types

The chatbot is specifically designed to handle these 5 types:
1.  **Risk Explanation**: "Why is my risk score high?" (Uses market hiring trends).
2.  **Job Search**: "What jobs are safer for someone like me?" (Queries low-vulnerability index).
3.  **Time Constraints**: "Show me paths under 3 months." (Filters courses by duration).
4.  **Live Stats**: "How many BPO jobs in Indore?" (Direct SQL query of live scraped data).
5.  **Multilingual Support**: "मुझे क्या करना चाहिए?" (Native Hindi context-awareness).

---

## 5. Troubleshooting

*   **Scraper not starting**: Check if the database `skills_mirage.db` is being created.
*   **FastAPI Error**: Ensure no other service is running on Port 8000.
*   **Chatbot fallback**: If you don't have an API key, the chatbot will use a rule-based engine to provide answers. It is still functional for the demo!
