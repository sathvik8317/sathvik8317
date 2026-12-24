# Hi, I'm Sathvik Konda 👋

Software Engineer at a full-time job using .NET and Angular. Outside of that I build with GenAI, LLMs, RAG, agentic systems, and MCP, usually on my own laptop's GPU instead of cloud compute.

I write about AI/ML infrastructure and local inference on Medium and dev.to as I build things.

## ⭐ Featured Projects

| Project | What it is |
| --- | --- |
| **[mini-vllm](https://github.com/sathvik8317/mini-vllm)** | LLM inference engine from scratch: paged KV cache, continuous batching, prefix caching, CUDA-graph decode. 9x HF `generate()` throughput on a 4 GB laptop GPU |
| **[kv-compress](https://github.com/sathvik8317/kv-compress)** | H2O, SnapKV, StreamingLLM and KIVI (INT8/4/2) KV-cache compression, measured on needle-in-a-haystack and LongBench |
| **[X-ray pneumonia (live demo)](https://huggingface.co/spaces/sathvik8317/xray-pneumonia-wasm)** | Chest X-ray classifier running fully in the browser with Rust + WASM. [Code](https://github.com/sathvik8317/X-ray-Image-Classification) |
| **[ChatPDF](https://github.com/sathvik8317/ChatPDF-AI-Powered-Document-Q-A-System)** | Local PDF Q&A with citations, hybrid search and reranking. Table-aware chunking took the eval from 96% to 100% |
| **[graph-notes](https://github.com/sathvik8317/graph-notes)** | Notes app inside a physics simulation: recency gravity, drag-to-link, time-travel replay. Barnes-Hut engine in a Web Worker |
| **[lossless-check](https://sathvik8317.github.io/lossless-check/)** | Finds fake FLACs in your browser (MP3 transcodes, upsampled Hi-Res). Nothing is uploaded. [Code](https://github.com/sathvik8317/lossless-check) |

## 🚀 What I'm Working On

- **Kaggle**: bronze medal in [Enveda CASMI 2026](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra) (513th of 7,275, identifying molecules from mass spectra, built on a public notebook). Now competing in Google's [quantum circuit compilation](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation) and [Santa 2026](https://www.kaggle.com/competitions/santa-2026)
- **ForkPref**: a [forked-attention preference model](https://www.kaggle.com/models/sathvikkonda/forkpref) for Chatbot Arena battles (0.893 log loss on the Kaggle leaderboard, competition data only)
- **Android apps**: offline Kotlin + Jetpack Compose apps, a spending tracker and a coin and note diary
- **Agent harness**: a Claude Code-style agent loop built from raw tool use, with an offline eval suite
- **Local music player**: bit-exact FLAC playback, true-peak leveling and Auto EQ

## 🤝 Open Source

- **[stacklok/toolhive](https://github.com/stacklok/toolhive)** (Go): added an opt-in read-only root filesystem for MCP servers running on Docker and Podman. [PR #7128](https://github.com/stacklok/toolhive/pull/7128), merged and shipped in v0.66.0
- **[gvisor/gvisor](https://github.com/gvisor/gvisor)** (Go): made `waitid(P_PIDFD)` return `ECHILD` instead of `ESRCH` for an already-reaped child, matching Linux (found by Rust std tests). [PR #18008](https://github.com/gvisor/gvisor/pull/18008), merged
- **[uber/causalml](https://github.com/uber/causalml)** (Python): fixed a crash in the sensitivity analysis summary when a custom `alpha_range` has no 0. [PR #1153](https://github.com/uber/causalml/pull/1153), merged
- **[rclone/rclone](https://github.com/rclone/rclone)** (Go): fixed `--ftp-force-list-hidden` listing the root folder instead of the requested one on FRITZ!Box FTP servers. [PR #10380](https://github.com/rclone/rclone/pull/10380), confirmed by the reporter, in review
- **[m1k1o/neko](https://github.com/m1k1o/neko)** (Go, C, TypeScript): pointer lock with relative mouse moves, so mouse-look in games works in the remote browser. [PR #760](https://github.com/m1k1o/neko/pull/760), in review
- **[amzn/pecos](https://github.com/amzn/pecos)** (Python): replaced the deprecated `transformers.AdamW` with `torch.optim.AdamW` in XR-Transformer, keeping the old zero weight-decay default. [PR #319](https://github.com/amzn/pecos/pull/319), in review

## 🧠 Interests

`GenAI` `LLMs` `LLM Inference` `RAG` `Agentic AI` `MCP` `Computer Vision` `Fine-tuning`

## 🛠️ Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-000000?style=flat&logo=python&logoColor=white) ![C#](https://img.shields.io/badge/C%23-000000?style=flat&logo=c-sharp&logoColor=white) ![Go](https://img.shields.io/badge/Go-000000?style=flat&logo=go&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-000000?style=flat&logo=kotlin&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-000000?style=flat&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=flat&logo=javascript&logoColor=white) ![C++](https://img.shields.io/badge/C++-000000?style=flat&logo=cplusplus&logoColor=white) ![Java](https://img.shields.io/badge/Java-000000?style=flat&logo=openjdk&logoColor=white)

**AI / ML**
![PyTorch](https://img.shields.io/badge/PyTorch-000000?style=flat&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-000000?style=flat&logo=tensorflow&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-000000?style=flat&logo=huggingface&logoColor=white) ![scikit--learn](https://img.shields.io/badge/scikit--learn-000000?style=flat&logo=scikitlearn&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-000000?style=flat&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-000000?style=flat&logo=fastapi&logoColor=white)

**Web, Mobile & Backend**
![.NET](https://img.shields.io/badge/.NET-000000?style=flat&logo=dotnet&logoColor=white) ![Angular](https://img.shields.io/badge/Angular-000000?style=flat&logo=angular&logoColor=white) ![React](https://img.shields.io/badge/React-000000?style=flat&logo=react&logoColor=white) ![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-000000?style=flat&logo=jetpackcompose&logoColor=white) ![WebAssembly](https://img.shields.io/badge/WebAssembly-000000?style=flat&logo=webassembly&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)

**Data & Infra**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-000000?style=flat&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-000000?style=flat&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-000000?style=flat&logo=sqlite&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-000000?style=flat&logo=docker&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-000000?style=flat&logo=supabase&logoColor=white)

## 🌐 Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=netlify&logoColor=white)](https://sathvik-konda-portfolio.netlify.app/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-000000?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sathvik-konda-b890121a1) [![Medium](https://img.shields.io/badge/Medium-000000?style=flat&logo=medium&logoColor=white)](https://medium.com/@sathvik8317) [![dev.to](https://img.shields.io/badge/dev.to-000000?style=flat&logo=devdotto&logoColor=white)](https://dev.to/builtbysathvik) [![Kaggle](https://img.shields.io/badge/Kaggle-000000?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/sathvikkonda) [![Hugging Face](https://img.shields.io/badge/Hugging_Face-000000?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/sathvik8317) [![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://x.com/sathvik8317) [![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-000000?style=flat&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/15470810/sathvik-k) [![Email](https://img.shields.io/badge/Email-000000?style=flat&logo=gmail&logoColor=white)](mailto:sathvik8317@gmail.com)
