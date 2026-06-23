# LinkedIn Post Generator: Personalized GenAI Content Creator

A generative AI-powered tool designed to analyze a LinkedIn influencer's writing history and generate brand-new, customized posts that mimic their signature style, tone, emoji patterns, and formatting. 

<div align="center">
  <img src="resources/tool.jpg" alt="Application Screenshot" width="800"/>
</div>

---

## 🚀 Key Features

*   **Few-Shot In-Context Learning:** Matches user-specific writing styles (e.g., tone, sentence structure, emoji density) by dynamically inserting historical post examples into the prompt.
*   **Automated Metadata Extraction:** Offline pipeline automatically parses raw posts to extract line count, target language, and topics.
*   **Dynamic Tag Unification:** Leverages LLM reasoning to merge similar tags (e.g., "Job Hunting" & "Jobseekers" $\rightarrow$ "Job Search") to maintain a clean topic list.
*   **Dual Language Support:** Generates posts in either **English** or **Hinglish** (Hindi written in the English alphabet).
*   **Intuitive Web Interface:** User-friendly dropdown filters for Topic, Length, and Language built entirely in Streamlit.

---

## 🛠️ Technical Architecture

The application operates in two distinct stages:

<div align="center">
  <img src="resources/architecture.jpg" alt="Technical Architecture Diagram" width="800"/>
</div>

### Stage 1: Data Preprocessing
1. **Ingest Raw Data:** Load the influencer's historical posts ([data/raw_posts.json](file:///c:/Users/visha/OneDrive/Desktop/project-genai-post-generator-main/data/raw_posts.json)).
2. **Feature Extraction:** Run an LLM metadata extractor to derive `line_count`, `language`, and `tags` for each post.
3. **Consolidation:** Run tag unification to group similar tags into standard categories.
4. **Persistence:** Write the enriched dataset to [data/processed_posts.json](file:///c:/Users/visha/OneDrive/Desktop/project-genai-post-generator-main/data/processed_posts.json).

### Stage 2: In-Context Generation (Few-Shot)
1. **User Input:** Select a Topic, Length (Short, Medium, Long), and Language from the Streamlit UI.
2. **Context Assembly:** Retrieve up to two past posts from the database that match the criteria.
3. **Prompt Construction:** Append the historical posts to the system prompt to guide the LLM.
4. **Inference:** The LLM (`llama-3.3-70b-versatile` hosted on Groq) generates the final post using the provided style reference.

---

## 💻 Tech Stack

*   **Language:** Python 3.12+
*   **LLM Orchestrator:** [LangChain](https://github.com/langchain-ai/langchain)
*   **Inference Engine:** [Groq Cloud](https://groq.com/) (using `llama-3.3-70b-versatile` for ultra-fast, high-quality responses)
*   **User Interface:** [Streamlit](https://streamlit.io/)
*   **Data Wrangling:** [Pandas](https://pandas.pydata.org/)

---

## ⚙️ Set-up & Installation

### 1. Prerequisites
Ensure you have Python installed and a Groq API Key. You can generate a free key from the [Groq Console](https://console.groq.com/keys).

### 2. Clone and Setup Environment Variables
Create a file named `.env` in the root directory and add your API key:
```env
GROQ_API_KEY=your_groq_api_key_here
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Pipeline (Optional)
If you have updated `raw_posts.json` and want to re-run the preprocessing pipeline:
```bash
python preprocess.py
```

### 5. Start the Web App
```bash
streamlit run main.py
```

---

## 📄 License & Attribution
Copyright (C) Codebasics Inc. All rights reserved.
Licensed under the MIT License. Commercial use of this software is strictly prohibited without prior written permission from the author.
