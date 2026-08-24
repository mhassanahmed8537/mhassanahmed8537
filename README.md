### Hassan Ahmed

Software Engineer — Python, Node.js, AWS, Azure, Kubernetes · RAG & Agentic AI systems
Karachi, Pakistan

[LinkedIn](https://www.linkedin.com/in/hassan-ahmed-976903220) · [Portfolio](https://portfolio-two-liard-93.vercel.app/) · mhassanahmed8537@gmail.com

#### About

4+ years designing, operating, and scaling backend microservices and production AI platforms across AWS and Azure. Currently at **Blue Ocean Strategic Partners**, where I own **ConfServ** end to end — a FastAPI/Django platform on Azure Kubernetes Service that uses Claude and OpenAI for document extraction, with PydanticAI validating every extraction before it touches a live CRM record.

Before that: backend automation and RPA integrations for a UK accounting firm's HMRC/government clients at **10Pearls**; 8–10 production Node.js/NestJS microservices (ridesharing, real-time chat, VoIP, event management) on AWS ECS at **Binate Digital**, including two production RAG systems and a sub-second-latency voice AI platform; and full-stack ownership from schema to frontend at **V8 Digital Solutions**.

The part of this work I find most interesting isn't calling a model API — it's deciding how much to trust the output, and where a validation gate actually needs to sit so a bad extraction never silently corrupts real data.

#### Stack

**Languages & Frameworks** — Python (FastAPI, Django), TypeScript/Node.js (NestJS), SQL
**AI/LLM** — RAG, Agentic AI (CrewAI, LangChain, LangGraph), PydanticAI, Claude API, OpenAI API, vector search (Pinecone, pgvector)
**Cloud & Infra** — AWS (ECS, Lambda, SageMaker, SQS/SNS), Azure (AKS), Kubernetes, OpenShift, Docker, Terraform
**Data** — PostgreSQL, Redis, Elasticsearch

#### Featured projects

| Project | What it is |
| --- | --- |
| [**Docent**](https://github.com/mhassanahmed8537/docent) | Enterprise-grade multi-tenant RAG platform — FastAPI, LangGraph, hybrid pgvector + BM25 retrieval, Postgres row-level-security tenant isolation, K8s/Terraform IaC with CI security scanning |
| [**IntelPulse**](https://github.com/mhassanahmed8537/intelpulse) | AI news intelligence pipeline — PydanticAI-validated LLM analysis, a zero-setup demo mode, CI that actually runs the pipeline and checks the output |
| [**ConfServ on AKS**](https://github.com/mhassanahmed8537/confserv-on-aks-case-study) | Case study mapping Kubernetes fundamentals onto ConfServ, the multi-tenant SaaS I run in production |
| [**aws-pipelines**](https://github.com/aws-pipelines) | Four AWS deployment/orchestration patterns: one-click CloudFormation, OIDC-authenticated ECS blue/green CI/CD, Step Functions/Glue ETL, SageMaker training-to-deploy with an approval gate |

Each repo's README covers the architecture and the reasoning behind the non-obvious decisions, not just what the code does.
