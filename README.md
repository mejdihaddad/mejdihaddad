<h1 align="center">Mejdi Haddad</h1>
<h3 align="center">AI Engineer | LLM agents, RAG and evaluation</h3>

<p align="center">
  <a href="https://mejdihaddad.cv"><img src="https://img.shields.io/badge/Portfolio-mejdihaddad.cv-004080" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/mejdihaddad"><img src="https://img.shields.io/badge/LinkedIn-mejdihaddad-004080" alt="LinkedIn"></a>
  <a href="mailto:mejdihaddadpro@gmail.com"><img src="https://img.shields.io/badge/Email-mejdihaddadpro%40gmail.com-004080" alt="Email"></a>
</p>

I build AI assistants that answer from real data and cite their sources. I work across retrieval, agent logic, evaluation, FastAPI backends and React interfaces.

**Now:** Freelance AI Engineer at FullMetrix, a multi-tenant analytics platform. I built its AI assistant: a LangGraph agent that routes each question to SQL or document retrieval and answers with citations. I check answer quality with an evaluation harness based on representative merchant questions, and trace runs in LangSmith.

## Featured projects

### [AI Engineering Lab](https://github.com/mejdihaddad/ai-engineering-lab): agentic RAG assistant

Answers questions about a video game catalog using only retrieved items and player reviews.

```mermaid
flowchart LR
    Q["Question"] --> G{"Intent gate"}
    G -->|"off topic"| N["Reply without retrieval"]
    G -->|"on topic"| A["LangGraph agent"]
    A <--> S["Catalog search<br/>dense + BM25, fused with RRF"]
    A <--> R["Review search<br/>only for items already found"]
    A --> C["Answer with cited items"]
```

- Hybrid search in Qdrant: Gemini embeddings and BM25, merged with reciprocal-rank fusion
- Conversation state saved in PostgreSQL, so it survives a page reload
- Retrieval evaluated with RAGAS, runs traced in LangSmith

`LangGraph` `Gemini` `MCP` `Qdrant` `FastAPI` `PostgreSQL` `React` `Docker`

### [ResolveIQ](https://github.com/mejdihaddad/ResolveIQ): delay-risk triage for NYC 311 cases

Predicts which heat and hot-water complaints are likely to be resolved slowly.

- Logistic Regression risk model built on 235k+ public records
- Tested on a chronological split with leakage masked, so it is judged on cases newer than its training data
- Similar past cases retrieved with Gemini embeddings in Qdrant

`scikit-learn` `LangGraph` `FastAPI` `Qdrant` `React` `Docker`

### Conversational AI Platform: final-year project at VERMEG

- Matches messages to intents with Sentence Transformer embeddings, with a local Gemma 2 2B model as fallback
- Includes PDF question answering, speech features and replies streamed over WebSockets

`FastAPI` `MongoDB` `LangChain` `FAISS` `Ollama` `React`

**More:** [GenAI Code Reviewer](https://github.com/mejdihaddad/GenAI-App-AI-Code-Reviewer) · [Assistive App for Visually Impaired Users](https://github.com/mejdihaddad/AI-Powered-Solution-for-Assisting-Visually-Impaired-Individuals)

## Skills

| Area | Tools |
|---|---|
| LLMs and agents | LangGraph, LangChain, MCP, Gemini API, OpenAI API, Ollama |
| Retrieval | Qdrant, FAISS, hybrid search, Sentence Transformers |
| Evaluation | RAGAS, LangSmith |
| Data science | scikit-learn, TensorFlow, pandas, NumPy, OpenCV, MLflow |
| Backend and web | Python, FastAPI, Flask, Spring Boot, React, Streamlit |
| Data and infrastructure | PostgreSQL, MongoDB, Docker, Git |

## Education and certifications

- Engineering degree in Computer Engineering, Data Science option, ESPRIM (2024)
- LLM Agents MOOC, UC Berkeley (2024)
- 365 Data Science: Build Chat Applications with OpenAI and LangChain (2024), Deep Learning with TensorFlow 2 (2023)

Based in Monastir, Tunisia (UTC+1). Open to AI Engineer and Applied AI roles, remote or freelance: mejdihaddadpro@gmail.com
