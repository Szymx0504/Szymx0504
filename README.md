### Hi, I'm Szymon

I am an AI engineer focusing on backend systems, multimodal search, data pipelines, and cost-efficient AI deployment.
My work centers around solving performance bottlenecks, optimizing ML inference on limited or serverless hardware, and shipping end-to-end production systems rather than isolated notebooks.

### Technical Stack
* **Languages:** Python, JavaScript, SQL, Bash
* **AI & Computer Vision:** PyTorch, Computer Vision (YOLO, CLIP/SigLIP), ONNX Runtime, pgvector (HNSW), RAG pipelines, Google Gen AI (Gemini)
* **Backend, Data & Infra:** FastAPI, PostgreSQL / Supabase (RLS), Modal (Serverless GPU), Node.js (Express), Docker, GitHub Actions, Linux
* **Frontend:** React, Vite, Tailwind CSS

---

### Selected Projects

#### [VibeCart](https://vibecart-style.vercel.app) *(Live Production PWA · Private Repo)*
A multimodal AI fashion discovery engine, visual outfit scanner, and hybrid virtual wardrobe built on a cost-efficient serverless architecture.
* **Stack:** FastAPI, Supabase (PostgreSQL + pgvector HNSW + RLS), Modal (Serverless T4 GPU), PyTorch (YOLOv8 + Vision-Language embeddings), React, Vite, Vercel, Render, GitHub Actions.
* **Engineering Focus:** Designed a dual-vector crop-to-crop visual search pipeline with zero-shot category fallback and multi-cluster taste profiling with negative-signal repulsion, validated through randomized blind A/B evaluations (reducing catalog-gap failures from 41.7% to 0.0%). Built an automated 14-store XML/CSV ETL pipeline (2,500+ active SKUs, 460+ curated transparent WebP assets) with scheduled pruning, precomputed text anchors for zero-GPU outfit composition, and a 42 kB gzip code-split frontend.

#### [EdgeCine](https://github.com/Szymx0504/EdgeCine)
A high-performance semantic search engine optimized for local inference.
* **Stack:** FastAPI, PostgreSQL (pgvector), ONNX, Docker.
* **Engineering Focus:** Built a custom RAG pipeline that runs entirely locally. To keep hybrid search latency under 100ms on CPU, I converted the embedding models to ONNX and implemented dynamic INT8 quantization, reducing the memory footprint by ~75%.

#### [British Excellence](https://github.com/Szymx0504/British_excellence)
An AI-driven full-stack platform designed to accelerate vocabulary acquisition using Large Language Models.
* **Stack:** Node.js, React, MongoDB, Express, Google Gen AI SDK (Gemini 2.5 Flash), GitHub Actions.
* **Engineering Focus:** Integrated Google Gemini to generate context-aware content and power new, dynamic learning modes. Implemented a local in-memory caching mechanism to optimize AI API latency and significantly reduce token costs. Established CI/CD pipelines via GitHub Actions for automated testing and deployments.

---

### Contact
I am actively looking for opportunities in AI engineering, backend systems, or ML deployment.

* **LinkedIn:** [https://www.linkedin.com/in/szymon-jankowski-it/](https://www.linkedin.com/in/szymon-jankowski-it/)
* **Email:** [szymonjankovski480@gmail.com](mailto:szymonjankovski480@gmail.com)
