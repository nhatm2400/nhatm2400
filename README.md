<h1 align="center">Nguyen Minh Nhat</h1>

<h3 align="center">AI Engineer</h3>

<p align="center">
  Building practical AI systems across machine learning, computer vision, retrieval-augmented generation, and agentic workflows.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/minh-nh%E1%BA%ADt-nguy%E1%BB%85n-7a8702369">LinkedIn</a> ·
  <a href="mailto:minhnhat178.ai@gmail.com">Email</a>
</p>

## About

- Build end-to-end AI applications, from data and model pipelines to APIs, interfaces, evaluation, and deployment.
- Work primarily with computer vision, multimodal learning, OCR, RAG, LLM agents, and AWS serverless infrastructure.
- Interested in reliable AI systems with measurable performance, explicit guardrails, and reproducible experiments.
- Currently developing deeper expertise in agentic workflows and multi-agent systems.

## Tech Stack

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)

### AI and Machine Learning

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-4B8BBE?style=flat-square)

### LLM and RAG

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

### Data and Infrastructure

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Selected Projects

### [Viet-Text2SQL Agent](https://github.com/nhatm2400/viet-text2sql-agent)

A bilingual analytics agent that maps Vietnamese questions to English database schemas and generates safe, executable SQL. The system uses a ReAct-style tool loop for schema inspection, glossary and example retrieval, SQL validation, execution, clarification, and chart proposals. Safety is enforced independently of the LLM through a read-only PostgreSQL role, AST-based SQL policy, execution limits, and trace logging.

The project is designed around measurable improvements rather than feature claims: it includes an offline test mode, strict and relaxed execution-accuracy scoring, security red-team cases, and an ablation plan for schema retrieval, example retrieval, model choice, and bounded error repair. It is currently at scaffold stage; the security core, evaluation functions, and offline agent loop are implemented, while retrieval and repair remain in development.

**Key areas:** Agentic AI · Text-to-SQL · LangGraph · RAG · PostgreSQL/pgvector · SQL safety · Evaluation · FastAPI · Streamlit

<hr size="3">

### [VN-AV-DF-Capstone](https://github.com/nhatm2400/VN-AV-DF-Capstone)

An audio-visual deepfake detection project built specifically for Vietnamese speech. It studies inconsistencies between speech, lip motion, facial movement, and prosody, including tonal information that is especially important in Vietnamese. Because no suitable public Vietnamese audio-visual deepfake dataset exists, the project builds a controlled pseudo-fake pipeline covering temporal desynchronization, reversed facial motion, pitch flattening, and visual anonymization.

The repository includes data collection and curation, active-speaker scoring, identity-disjoint dataset splitting, shortcut-detection gates, feature extraction, model training, and method-level evaluation. AVSP-Net V1 reached 0.809 ROC-AUC on a 2,700-clip pilot; the result also exposed weak generalization on specific manipulation types, leading to a documented no-go decision and a redesigned V2 data and model plan.

**Key areas:** Multimodal Deep Learning · Audio-Visual Alignment · Deepfake Detection · PyTorch · Wav2Vec2 · Computer Vision · Data Curation · Experimental Evaluation

<hr size="3">

### [AABW Full Architecture](https://github.com/AABW-SixPillars/AABW_Full_Architecture)

An adaptive AML/KYT workflow engine for transaction-risk detection and compliance review. The system combines an XGBoost triage model with rule-based alert gating, event-driven AWS processing, RAG-based policy evidence, agentic case analysis, and human-in-the-loop review. Transactions flow through Kinesis, Lambda, SageMaker, DynamoDB Streams, and Step Functions before reaching an analyst dashboard.

The repository covers the complete three-tier architecture: fast ML scoring, evidence-driven agentic triage, and an analyst-facing review layer. It also includes Terraform infrastructure, deployment scripts, idempotent review operations, feedback handling, and end-to-end test cases for clean transactions, sanctions rules, structuring, degraded AI services, and manual escalation.

**Key areas:** Agentic Workflows · AML/KYT · XGBoost · RAG · Human-in-the-Loop · AWS Step Functions · Event-Driven Architecture · Terraform

<hr size="3">

### [TEEJ — AGREEME](https://github.com/nhatm2400/TEEJ---AGREEME)

An AI contract-intelligence proof of concept developed for AWS FCJ 2025. It supports legal question answering over Vietnamese legal documents, contract drafting from structured templates, and uploaded-contract review with summaries, risk identification, and suggested revisions.

The application uses Amazon Bedrock as its generative AI layer and a serverless AWS architecture for authentication, APIs, storage, and conversation history. Its implementation spans a React/TypeScript frontend, Cognito authentication, Lambda and API Gateway services, DynamoDB, S3 document storage, and document generation and preview workflows.

**Key areas:** Legal RAG · Contract Intelligence · Amazon Bedrock · AWS Serverless · React · TypeScript · Cognito · DynamoDB · S3

<hr size="3">

### [muvi-search](https://github.com/nhatm2400/muvi-search)

A multimodal video-retrieval system for locating moments in video through visual content, spoken language, and on-screen text. Its indexing pipeline performs scene detection, extracts representative frames, detects and crops objects with YOLOv8, recognizes text with PaddleOCR and VietOCR, and creates searchable representations with FAISS.

Separate visual, OCR, and ASR searchers are combined by a fusion layer to return timestamped results through a lightweight web interface. The repository also includes scripts for ground-truth creation, retrieval metrics, indexing-speed benchmarks, and comparisons between individual and fused retrieval modes.

**Key areas:** Multimodal Search · Video Retrieval · Computer Vision · OCR · ASR · YOLOv8 · FAISS · Retrieval Evaluation

<hr size="3">

### SorcererXStreme

[Frontend](https://github.com/linanguyen05/SorcererXStreme-frontend) · [Backend](https://github.com/huynphgtr/SorcererXStreme-Backend)

A full-stack AI platform for personalized spiritual readings and expert services. It combines a Gemini-powered conversational assistant with tarot, astrology, horoscope, numerology, and compatibility readings, alongside user and partner profiles, expert service listings, appointment flows, reminders, VIP subscriptions, and payment processing.

The Next.js and TypeScript frontend provides responsive dashboards, persisted client state, real-time interactions, calendars, and 3D tarot experiences. The Express and TypeScript backend exposes validated REST APIs backed by PostgreSQL and Prisma, verifies JWTs through AWS Cognito, enforces feature usage limits, processes Sepay payment webhooks, sends email notifications, and supports expert verification and service moderation through an admin dashboard. The system can run as a standard Express service or on AWS Lambda and API Gateway through the Serverless Framework, with the frontend deployed through AWS Amplify.

**Key areas:** Full-Stack AI · Google Gemini · Next.js · Express · TypeScript · PostgreSQL · Prisma · AWS Cognito · AWS Lambda · API Gateway · Payments · Admin Workflows

## Current Focus

- Reliable RAG and tool-using agents with explicit evaluation and security boundaries.
- Multimodal learning for Vietnamese audio, video, and language.
- End-to-end AI systems that connect research prototypes to deployable products.

## Profile Views

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=nhatm2400&color=blueviolet&style=flat-square&label=PROFILE+VIEWS" alt="Profile views" />
</p>
