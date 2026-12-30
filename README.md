# Hi, I'm Eugene Shin

<img width="1280" height="720" alt="FullSizeRender 크게" src="https://github.com/user-attachments/assets/7da828cd-8ee5-4a7d-a94e-7ddbbbac5247" />

Backend & AI Developer based in Seoul, South Korea.

Passionate about backend developments, and server systems with a strong interest in AI. 
Always eager to learn new technologies and ready to adapt, contribute, and communicate effectively in any environment.

🔗 [LinkedIn](https://www.linkedin.com/in/Eugene-Shin-Dev) | 🐈‍⬛ [GitHub](https://github.com/Eugene-Shin) | 📝 [Tistory](https://devzin.tistory.com/)

---

## 🎓 Education

**Dongguk University** · Seoul, Korea · Mar 2021 – Feb 2027 (Expected)

Bachelor of Engineering in Computer Science and Engineering

- **GPA:** 4.02 / 4.5
- **Academic Excellence Scholarship:** Spring 2021, Fall 2021, Spring 2022, Fall 2022, Fall 2025, Spring 2026

---

## 💼 Experience

**ALL4LAND Co., Ltd. — DX Lab** · Backend Developer Intern (IPP Internship) | *Sep. 2026 – Dec. 2026*

- Developed the backend of the Seoul InSAR land subsidence monitoring system on eGovFrame — satellite imagery upload and validation, geospatial data loading, and analysis module integration.
- Led the Seoul satellite imagery archive system from requirements analysis and proposal through design, implementation, and deployment.
- Documented the rationale behind every design proposal and turned progress-review feedback into product improvements.

---

## 📂 Projects

### 🧾 Tieout
<img width="1280" alt="Tieout verification result screen listing mismatched amounts for a fictional company" src="./assets/tieout.png" />

**Backend & AI Developer** | *Dec. 2026 – Present* · Personal Project <br>
*Service That Finds Mismatched Figures in Korean Corporate Filings and Shows the Evidence* · [tieout.kr](https://tieout.kr/) · [repository](https://github.com/Eugene-Shin/tieout)

- **Rule Engine:** Compares amounts across financial statements, notes, audit reports, and XBRL in code, with every rule tied to an official source; the LLM never decides a figure.
- **LLM Harness:** Uses the model only to match differently named accounts and suggest causes of mismatched totals, then verifies answers in code and retries up to twice.
- **Model Training:** Fine-tuning Gemma 4 26B A4B with QLoRA through SFT and GRPO on about 8,000 problems built from filings, using code-graded rewards (RLVR).
- **Service Architecture:** Split into Next.js, Spring Boot, and Python workers with a PostgreSQL job queue; under a 200-user load test on the 4 GB production server, 95% of result queries finished within 16 ms with no failures.
- **Security:** Opens unpublished filings in an isolated container with no internet or database access and deletes them after verification.

### 🛰️ Seoul InSAR Land Subsidence Monitoring System

**Backend Developer** | *Sep. 2026 – Dec. 2026* · ALL4LAND DX Lab <br>
*Public-Sector System Monitoring Land Subsidence in Seoul with SAR Satellite Imagery*

- **Satellite Imagery Upload:** Separated processing per source format (TSX·PAZ / Sentinel-1) behind an interface, validated integrity by checking MD5 against the manifest during extraction, and streamed upload progress via SSE (up to 10 GB).
- **Geospatial Data Loading:** Validated and reprojected SHP, GeoJSON, GeoTIFF, CSV and Excel files with GeoTools and GDAL, then loaded them into PostGIS; deferring the slow full EPSG database lookup to a last-resort fallback cut SHP uploads from 40.9 s to 3.1 s.
- **Search Performance:** Fixed Seoul-wide searches returning zero results and cut response time from over 2 s to about 30 ms by spatially joining region codes into the Meilisearch index and querying with filters instead of DB candidate lookups.
- **Analysis Pipeline:** Unified stage execution into a common loop with per-analysis adapters, and moved stage commands and parameters into config files and the DB — applying the module's v2.5.4 spec change took a 5-line change across 3 files.
- **Subsidence Point Query:** Narrowed points within an area of interest using a GeoPackage R-tree index, then sorted and served them with cursor-based pagination.
- **Common Standards & Security:** Unified responses and exceptions around a BaseCode system, distinguished expired from forged JWTs, and prevented account enumeration through login responses and timing.

### 🧁 Muffin

**Backend Developer** | *Jul. 2026 – Present* · UMC 10th <br>
*Economic Learning Service with AI News Explanations and Sector Mock Investing* · [muffin.ai.kr](https://muffin.ai.kr/)

- **Authentication:** Implemented stateless Spring Security with JWT; refresh tokens are hashed, rotated, and delivered via HttpOnly cookies.
- **Social Login:** Generalized Google login into a shared social login service and added Kakao and Apple, including Apple ES256 client secrets and token revocation on account deletion.
- **Account Deletion Policy:** Anonymized personal data on withdrawal, restricted re-registration with HMAC hashes, and purged investment and quiz records after six months via a scheduled batch.
- **Push Notifications:** Built device token registration and an HTTP/2 APNs sender, rejecting token registration from stale sessions.
- **Concurrency:** Closed an account-lockout bypass caused by parallel failed logins with pessimistic locking, and fixed lost notification-setting updates caused by detached entities after splitting transactions with REQUIRES_NEW.

### 🤟 Sonmal
<img width="1280" alt="Sonmal tablet screen with the signing avatar and officer screen with the conversation log" src="./assets/sonmal.png" />

**Backend & AI Agent Developer** | *Dec. 2026* · FARMing-thon 2026 <br>
*Two-Way Sign Language Interpretation Service for Welfare Counters* · [backend](https://github.com/farmsonmal2/backend) · [frontend](https://github.com/farmsonmal2/frontend)

- **Confirmation Rules:** Built a verifier that asks the Deaf visitor to confirm high-risk words, such as benefit names, by choosing among sign candidates before the sentence reaches the officer.
- **Swappable Skills:** Packaged vocabulary, guidance documents, risk rules and tool permissions per counter, so the same interpretation engine serves both a community center and a hospital.
- **Evaluation Gate:** Blocked deployment of any Skill scoring below 85% sentence accuracy or 100% high-risk word recall, with rollback to previously deployed versions.
- **Document Guidance:** Combined a public welfare API with pgvector document search to show only document names found in the sources; adding document titles to the embeddings fixed searches that confused two similar benefits.
- **Tool Access Control:** Exposed tools through an MCP server and routed every call through a gateway enforcing per-Skill permissions, per-session call limits, and audit logs with masked personal data.

### 🗂️ Seoul Satellite Imagery Archive System
<img width="1917" height="861" alt="image" src="https://github.com/user-attachments/assets/27f4a966-1254-4b7f-90d5-e6b0bcd5aa61" />

**Full-Stack Developer** | *Sep. 2026 – Dec. 2026* · ALL4LAND DX Lab <br>
*Archive That Automatically Collects Satellite Imagery Metadata and Searches It on a Map*

- **Metadata Collection:** Separated STAC and NASA CMR search clients from per-satellite mappers, so a new satellite (Sentinel-1/2, Landsat, HLS, land surface temperature) needs only a new mapper.
- **Job Queue:** Ran collection and archiving as DB-table job queues with `FOR UPDATE SKIP LOCKED`, partial unique indexes against duplicate runs, and heartbeats that let the scheduler fail stale runs automatically.
- **Cursor Pagination:** Replaced offset paging with keyset cursors supporting multi-column sorts, NULLS LAST and tie-breaking; added range conditions and a composite index matching the default sort so the cursor condition can use the index.
- **File Archiving:** Stored originals under a deterministic path rule and resumed interrupted downloads with `.part` files and Range / If-Range requests.
- **Map Frontend:** Built search, map and admin screens with Next.js, TanStack Query and OpenLayers — area-drawing search, two-way linking between results and footprints, and COG overlays.
- **Security & CI:** Applied CSP and security headers, and automated linting, Flyway migration checks, tests and builds with GitHub Actions.

### 🚆 Seoul Metro Corporation Complaint Dispatcher
<img width="1280" height="960" alt="IMG_7207 크게" src="https://github.com/user-attachments/assets/a32510f2-0a27-418a-8e1d-884cf2f28531" />

**Backend & ML Developer** | *Mar. 2026 – Jun. 2026* <br>
*Automated Complaint Classification & Department Dispatch System*

- **Distributed Processing:** Implemented asynchronous inter-service communication using Apache Kafka across three topics — embedding trigger, batch file classification request, and single-complaint classification request — with callback-based result propagation.
- **AI Pipeline:** Applied a two-stage RAG pipeline — KURE-v1 embeddings + pgvector cosine similarity for process code assignment, then top-N retrieval + Qwen3.6 27B for department dispatching.
- **Multi-Environment Configuration:** Separated deployment configs across two environments — on-premises (Docker Compose) and AWS ECS — using Spring profile-based YAML files, environment-specific Dockerfiles, and per-environment Nginx configurations.
- **LLM Integration:** Self-hosted Qwen3.6 27B on a dedicated server using Ollama and integrated it via the OpenAI-compatible REST API, enabling seamless replacement without SDK changes.
- **CI/CD:** Automated the full deployment pipeline with GitHub Actions — on push to main, builds a Gradle JAR, packages three Docker images (Spring Boot, FastAPI, Nginx), pushes them to AWS ECR with commit SHA tags, and force-deploys each service to AWS ECS by registering updated task definitions with injected GitHub Secrets.

### 🌤️ Bid Weather
<img width="1243" height="659" alt="스크린샷 2026-05-29 오후 5 52 19" src="https://github.com/user-attachments/assets/a17f8207-f102-425b-add2-4e9cbadb0ec0" />

**Backend & ML Developer** | *Mar. 2026 – Jun. 2026* <br>
*Procurement Demand Forecasting Service Based on Weather Data*

- **Modeling:** Trained two LightGBM regression models to predict the number of public procurement announcements based on weather, date, and autoregressive lag features.
- **Async Event Pipeline:** Designed a Kafka-based async pipeline — Spring Boot scheduler triggers daily data ingestion (G2B, KMA, Holiday APIs), publishes events to Kafka, and the ai-server consumes them to run classification and forecasting sequentially.
- **Backend System:** Built REST APIs with Spring Boot and FastAPI; real-time prediction results delivered to the frontend via Server-Sent Events (SSE). PostgreSQL with pgvector for vector similarity search, Flyway for schema migration, Nginx as reverse proxy.
- **Deployment:** Containerized the entire backend service with Docker Compose and visualized results through a dashboard interface.

### 🛡️ Fargate Smishing Analyzer

**Backend Developer** | *Jan. 2026 – Feb. 2026* <br>
*Remote Smishing Link Execution & AI-Based Threat Analysis Service*

- **Containerized Execution:** Built and optimized Docker images to safely execute suspicious links in isolated remote environments.
- **Threat Scoring:** Designed a malicious scoring system to quantify risk levels based on execution results and heuristics.
- **Cloud Architecture:** Leveraged AWS Fargate to dynamically spawn analysis containers, isolating potentially harmful workloads from the main system.
- **AI Explanation:** Integrated AI-based analysis to provide interpretable summaries of detected threats.

### 🗺️ Location-Based Discount Recommender

**Backend Developer (ETL & Data Pipeline)** | *Sep. 2025 – Dec. 2025* <br>
*Conversational Mobile App for Location-Based Discount Recommendations*

- **Data Pipeline:** Designed and implemented an ETL pipeline to collect and normalize promotional data from financial institutions and partner services.
- **Web Crawling:** Built a scheduled crawling system using Playwright, automating data extraction and ingestion into the database.
- **AI Integration:** Supported RAG (Retrieval-Augmented Generation) architecture by managing vector embeddings and data preprocessing for recommendation quality.
- **Data Reliability:** Ensured data freshness and consistency through periodic batch processing and validation logic.

---

## 🏆 Awards & Activities
<img width="1280" height="960" alt="IMG_6898 크게" src="https://github.com/user-attachments/assets/bf941909-b51d-443b-9cfa-19e78e036870" />

- **Dongguk University Computer Engineering Student Council** - Administrative Staff | *2021*
- **Dongguk University Computer Engineering Student Council** - Head of Administration | *2022*
- **GDG (Google Developer Groups)** - Study Participant | *Winter 2025*
- **ORACLE** - Seminar Participant | *Mar. 2026*
- **UMC (University MakeUs Challenge)** - Challenger (10th) & Server Part | *Mar. 2026 – Aug. 2026*
- 🏆 **UMC 10th Demo Day Grand Prize** - Muffin | *Aug. 22, 2026*
- 🏆 **FARMing-thon 2026 Grand Prize** (Dongguk University × Korea Social Security Information Service, President's Award) - Sonmal | *Dec. 19, 2026*

---

## 🌎 Global Experience
<img width="640" alt="Study tour team in front of the Great Dome at MIT" src="./assets/us-study-tour.jpg" />

**U.S. Tech Industry Interviews** · Dongguk University Overseas Exploration Scholarship | *Jun. 27 – Jul. 11, 2026* <br>
*New York, Boston, San Francisco & Silicon Valley, USA*

- Interviewed senior developers at MongoDB about their development process, the tools they use, and the future outlook for developers.
- Explored Silicon Valley, which broadened my perspective on working as a developer in a global environment.

---

## 🛠️ Technical Skills

<h4> Languages </h4>
<div align="left">
  <img src="https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" />&nbsp
  <img src="https://img.shields.io/badge/typescript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />&nbsp
</div>

<h4> Frameworks & Libraries </h4>
<div align="left">
  <img src="https://img.shields.io/badge/springboot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/eGovFrame-1A4B8C?style=for-the-badge" />&nbsp
  <img src="https://img.shields.io/badge/MyBatis-B22222?style=for-the-badge" />&nbsp
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" />&nbsp
  <img src="https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />&nbsp
</div>

<h4> AI </h4>
<div align="left">
  <img src="https://img.shields.io/badge/Spring%20AI-6DB33F?style=for-the-badge&logo=spring&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge&logo=vllm&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />&nbsp
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" />&nbsp
</div>

<h4> Database & Search </h4>
<div align="left">
  <img src="https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/postgresql-4169E1.svg?style=for-the-badge&logo=postgresql&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/PostGIS-336791?style=for-the-badge&logo=postgresql&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Meilisearch-FF5CAA?style=for-the-badge&logo=meilisearch&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white" />&nbsp
</div>

<h4> GIS </h4>
<div align="left">
  <img src="https://img.shields.io/badge/GDAL-5CAE58?style=for-the-badge" />&nbsp
  <img src="https://img.shields.io/badge/GeoTools-2C5F8A?style=for-the-badge" />&nbsp
  <img src="https://img.shields.io/badge/OpenLayers-1F6B75?style=for-the-badge&logo=openlayers&logoColor=white" />&nbsp
</div>

<h4> Infra & DevOps </h4>
<div align="left">
  <img src="https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Amazon%20EC2-FF9900?style=for-the-badge&logo=amazonEC2&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Apache%20Kafka-000?style=for-the-badge&logo=apachekafka&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Testcontainers-17A6B2?style=for-the-badge" />&nbsp
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" />&nbsp
</div>

---

## 📫 Contact

- 📧 tdw0312@gmail.com
