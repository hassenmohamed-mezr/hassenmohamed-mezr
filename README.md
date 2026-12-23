![Hassen Mohamed: AI systems that work end to end. LLMs, RAG, AI agents, Arabic NLP.](banner.svg)

# Hassen Mohamed

**AI Engineer · LLMs, RAG & AI Agents · Arabic NLP**

I build AI systems end to end: models, retrieval, backend and guardrails. I'm a fourth-year AI student at Assiut National University, finishing the Microsoft Machine Learning track at the Digital Egypt Pioneers Initiative (DEPI).

Open to AI engineering internships, junior roles and freelance projects.

**[Portfolio](https://hassenmohamed-mezr.github.io)** · [Email](mailto:marwanmezr@gmail.com) · [LinkedIn](https://www.linkedin.com/in/hassen-mohamed-91539835b)

---

## Featured projects

### [Heimdall: breast cancer decision support](https://github.com/hassenmohamed-mezr/heimdall_it_all)

A research prototype that shows a doctor which screening patients need review first. I led the team of 7 and connected two models, an LLM assistant and the interface into one Arabic and English system.

| Part | Approach | Result on unseen data |
|---|---|---|
| Clinical risk | Calibrated logistic regression and gradient boosting | ROC-AUC 0.645 on 597,859 exams |
| Mammography | YOLOX crop, ConvNeXt-Tiny, Grad-CAM | Weighted ROC-AUC 0.774 on 3,523 images |
| Assistant | LLM tool calling, safety rules enforced in code | Held against 16 of 16 red-team attacks |

`Python` `FastAPI` `PyTorch` `scikit-learn` `Groq` · [Documentation and presentation](https://github.com/hassenmohamed-mezr/HEIMDALL-DEPI-GradProject)

<sub>Research use only. Not a medical device and not clinically validated. The YOLOX detector is by <a href="https://github.com/dangnh0611/kaggle_rsna_breast_cancer">dangnh0611</a>.</sub>

### [Lex AI: Egyptian Labor Law assistant](https://github.com/hassenmohamed-mezr/Egyptian_legal_ai_agent/tree/v0-legacy)

A RAG system that answers Arabic questions over 295 law articles, with citations, on a local LLM.

- **Understands stories, not only questions:** it rewrites a user's situation into 2–4 legal questions before searching.
- **Hybrid search:** FAISS and BM25, with weights that adapt to query length, then cross-encoder reranking.
- **Full context:** it rebuilds the whole article from its chunks, so the LLM never reads half a clause.

`Python` `FastAPI` `FAISS` `BM25` `BGE-M3` `Qwen 2.5` `Ollama` `Streamlit`

### [Hospital Information System with AI assistant](https://github.com/hassenmohamed-mezr/HospitalInformationSystem)

Role-based workflows for admins, doctors and reception, with appointment overlap checks. A separate FastAPI service answers staff questions about using the system.

`C#` `ASP.NET Core MVC` `Entity Framework Core` `SQLite` `FastAPI` `FAISS` `Gemini`

---

## Tech stack

| Area | Tools |
|---|---|
| **LLMs and agents** | RAG, tool calling, guardrails, prompting, LangChain, Ollama, Groq, Gemini |
| **Retrieval and NLP** | FAISS, BM25, Sentence Transformers, cross-encoder reranking, query rewriting, Arabic text normalization |
| **Machine learning** | PyTorch, TensorFlow, scikit-learn, Hugging Face, pandas, NumPy |
| **Computer vision** | ConvNeXt, Grad-CAM, image augmentation, DICOM |
| **Backend** | FastAPI, REST APIs, ASP.NET Core MVC, Entity Framework Core, SQLite |
| **Languages** | Python, SQL, C#, C++, Java |

**Learning now:** MCP, multi-step agents and production deployment.

## More work

- [ClusterFS](https://github.com/hassenmohamed-mezr/Virtual-File-System-Emulator): a FAT-style virtual file system with its own shell, in Python.
- [Linear Programming Solver](https://github.com/hassenmohamed-mezr/Linear-Programming-Solver): a command-line tool that plots 2-variable problems and uses SciPy for larger ones.

---

> If a wrong answer could hurt someone, the rule belongs in code, not in the prompt.
