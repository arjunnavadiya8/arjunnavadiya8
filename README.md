# Arjun Navadiya

AI Engineer in Surat, India. I build LLM applications for business workflows: document processing, tool-using agents, retrieval and voice.

I work at Vyapar TaxOne on automation for financial documents, and I am completing my MCA at Uka Tarsadia University. I am open to AI engineering roles in Ahmedabad or remote.

[LinkedIn](https://www.linkedin.com/in/arjun-navadiya-6ba048303/) · [arjunnavadiya8@gmail.com](mailto:arjunnavadiya8@gmail.com)

## Selected projects

### [Textile Order Desk](https://github.com/arjunnavadiya8/textile-order-desk)

Turns fabric brokers' WhatsApp-style messages, in mixed Gujarati, Hindi and English, into orders that the owner approves. The AI can only look things up; saving an order runs on a separate MCP server it has no access to. On a test of 53 simulated messages, run three times each, it got 152 of 159 right with no wrong orders. A single-prompt baseline got 139 right and made 15 wrong orders.

Python, LangGraph, MCP, Gemini, PostgreSQL, FastAPI, React

### [Cafe Payout Checker](https://github.com/arjunnavadiya8/payout-checker)

Compares a cafe's orders, food delivery payouts and bank credits to find money that may have been wrongly withheld, then drafts the claim for the owner to approve. Plain code does the calculations. The AI reads complaint notes, and a LangGraph agent checks the platform's refusals against the records. Tested on simulated data, with more than 300 automated tests.

Python, LangGraph, Gemini, PostgreSQL, FastAPI, React, TypeScript

### [Support Voice Agent](https://github.com/arjunnavadiya8/Support-voice-agent)

A real-time, multilingual support agent that answers from a product knowledge base and stops speaking when the caller interrupts.

Python, FastAPI, WebSockets, Deepgram, Sarvam, LangGraph, FAISS, GPT-4o mini

### More

- [RAG Re-ranking Pipeline](https://github.com/arjunnavadiya8/Context-Filtering-Re-ranking): compares plain vector search with cross-encoder re-ranking. FAISS, LangChain, FastAPI.
- [Financial PDF Extraction](https://github.com/arjunnavadiya8/financial-pdf-extraction): extracts and categorises transactions from Indian bank statements. pdfplumber, spaCy, FastAPI, MySQL.
- [Employee Attrition Analysis](https://github.com/arjunnavadiya8/employee-attrition-analysis): a notebook comparing classification models on HR data. scikit-learn, XGBoost.

## Skills

| Area | Tools |
|---|---|
| Languages | Python, SQL, JavaScript, Bash |
| LLMs and agents | LangGraph, LangChain, MCP, OpenAI, Gemini, Hugging Face, n8n |
| Machine learning | scikit-learn, TensorFlow, pandas, NumPy |
| Backend | FastAPI, WebSockets, Streamlit, Docker |
| Data | PostgreSQL, MongoDB, Redis, BigQuery, FAISS, ChromaDB |
