# AI-Powered Recruitment Automation with n8n

## 📌 Overview
This project automates recruitment workflows using **n8n**, integrating Google Drive, Google Sheets, Pinecone, and OpenAI.  

It consists of three main workflows:  
1. **Job Description RAG** – Extracts and indexes job descriptions.  
2. **LinkedIn Profile Scraper** – Collects candidate data from LinkedIn.  
3. **Candidate Matching** – Matches candidates to roles and generates tailored job offer messages.  

The system enables recruiters to automate lead generation, candidate-job matching, and outreach preparation with minimal manual effort.

---

## ⚙️ Workflows

### 1. Job Description RAG
**Purpose:** Capture, process, and store job descriptions for semantic search.  

**Workflow Diagram:**  
![Job Description RAG](job_description_rag.png)

**Steps:**  
1. Trigger when a new/updated document is uploaded to Google Drive.  
2. Filter to allow only valid documents.  
3. Download the file.  
4. Append or update details in Google Sheets.  
5. Process text using OpenAI embeddings.  
6. Store vectorized data in Pinecone for retrieval-augmented generation (RAG).  

---

### 2. LinkedIn Profile Scraper
**Purpose:** Scrape LinkedIn profiles for potential candidates.  

**Workflow Diagram:**  
![LinkedIn Profile Scraper](linkedin_profile_scraper.png)

**Steps:**  
1. Read job names from Google Sheets.  
2. Manually trigger the AI Agent.  
3. Query LinkedIn data via Google Custom Search API.  
4. Extract details: title, link, snippet, profile ID.  
5. Store structured data back into Google Sheets.  

---

### 3. Candidate Matching
**Purpose:** Match candidates with relevant job descriptions and generate job offer drafts.  

**Workflow Diagram:**  
![Candidate Matching](candidate_matching.png)

**Steps:**  
1. Trigger workflow when candidate sheet updates.  
2. Retrieve job descriptions from the **RAG system (Pinecone + OpenAI)**.  
3. Retrieve candidate profile data.  
4. Use AI Agent with vector store for semantic matching.  
5. Generate structured job matching results.  
6. Append results and offer messages to Google Sheets.  

---

## 📂 Project Structure
```
/project-root
  ├── workflows/
  │   ├── job_description_rag.png
  │   ├── linkedin_profile_scraper.png
  │   └── candidate_matching.png
  ├── README.md  (this file)
```

---

## 🛠️ Requirements
- **n8n** (latest version)  
- **Google Drive API** (for JD uploads)  
- **Google Sheets API** (for storing data)  
- **Google Custom Search API** (for LinkedIn scraping)  
- **OpenAI API** (for embeddings & candidate matching)  
- **Pinecone API** (for vector storage and retrieval)  

---

## 🚀 Setup & Installation
1. Install and configure **n8n**.  
2. Connect required credentials in n8n:  
   - Google Drive  
   - Google Sheets  
   - Google Custom Search  
   - OpenAI  
   - Pinecone  
3. Import workflows into n8n.  
4. Update environment variables with your API keys.  
5. Run each workflow independently or chain them together.  

---

## 📖 Usage
- Upload job descriptions to Google Drive → automatically indexed.  
- Add job names to Google Sheets → scrape LinkedIn profiles.  
- Update candidate data in Google Sheets → trigger matching & job offer message generation.  

---

## ⚠️ Notes
- LinkedIn scraping relies on **Google Custom Search API**, not direct scraping.  
- Ensure API quotas and limits are considered for scaling.  
- Pinecone storage costs may apply depending on volume of job descriptions and candidates.  

---

✨ This project provides an **end-to-end recruitment automation pipeline** with AI-powered candidate-job matching.
