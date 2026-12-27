# Shubham Chaudhari

I put AI into software people can use and trust: agents that ask before they act, interfaces that show what the AI did, and the backend that keeps it reliable.

I'm finishing an M.S. in Computer Science at the University of Southern California. I've worked on conversational and document workflows at eSystems, tools for engineers at HERE Technologies, and three years of AI and computer vision for retail at Tata Consultancy Services.

[Website](https://esoteriikos.github.io) · [LinkedIn](https://www.linkedin.com/in/shubham-ch)

## Accessible AI

[**Screen reader agent**](https://github.com/Esoteriikos/screen-reader-agent-for-blind-users) is a browser assistant designed for blind users. Instead of listening to a whole page, you say what you want and it finds it.

- **It reads what a screen reader reads.** It works from the page's accessibility tree, not from a screenshot.
- **You stay in control.** Nothing happens until you say yes, and sending, paying or deleting needs a second yes.
- **It gets things done.** It completes all 20 of its test tasks, from filling in a form to deleting one message out of many.

## Agents and evaluation

- [**Agent run review console**](https://github.com/Esoteriikos/agent-run-review-console): finds the step where an agent run went wrong.
- [**Parallel agent merge coordinator**](https://github.com/Esoteriikos/parallel-agent-merge-coordinator): lets several coding agents work on one repository and catches conflicts that Git misses.
- [**Agent judge evaluation**](https://github.com/Esoteriikos/calibrated-agent-judge-evaluation): measures how well a judge ranks coding-agent runs, using 3,430 public runs.

## The engineering behind it

An AI feature is only as good as the software around it. These are the parts I've built to keep it safe, repeatable, fast and affordable.

| Project | What it does | Result |
|---|---|---|
| [**Safe agent runtime**](https://github.com/Esoteriikos/safe-agent-execution-runtime)<br>Python, Firecracker | Lets an AI agent work inside a microVM, then undoes its file and database changes | Forks a running sandbox in 0.07 s, against 0.77 s for a fresh one |
| [**ML artifact ledger**](https://github.com/Esoteriikos/ml-artifact-ledger)<br>Python | Versions data, models, config and code together, and rebuilds a model from its record | A 1% change to a 1 GiB file adds 13.6 MiB, against 1,024 MiB with DVC or Git LFS |
| [**Log engine**](https://github.com/Esoteriikos/partitioned-log-engine-with-query-planner)<br>Go | Uses small indexes to decide which data a query can skip before reading it | Looking up one path, request ID or service error runs 21 to 284 times faster than its own full scan |
| [**GPU cluster scheduler**](https://github.com/Esoteriikos/gpu-cluster-fair-share-scheduler)<br>Go | Shares a GPU cluster fairly between teams, tested on public traces | Cut p95 wait from 35 hours to 29 minutes on Microsoft's Philly trace at 80% load |

Also: [LLM batch inference](https://github.com/Esoteriikos/preemption-safe-llm-inference-platform) that keeps going when a GPU is taken away.

## AI in products

- [**DevOps Command Center**](https://github.com/Esoteriikos/LLM-MCP-Command-Center): run Git and Docker tasks by asking in plain English. Gemini picks the tool and MCP runs it.
- [**Financial research platform**](https://github.com/Esoteriikos/Financial-Research-Platform): enter a stock ticker and get a report built from market data, news and Gemini analysis.
- [**Real-time voice and robot serving**](https://github.com/Esoteriikos/deadline-aware-realtime-model-serving): talk to an assistant and interrupt it mid-sentence, and it stops to listen.
- [**Real-time anomaly detection**](https://github.com/Esoteriikos/Real-Time-Anomaly-Detection): scores transactions for fraud as they stream in, with an API and live dashboards.

## Vision and video

- [**Streaming video understanding**](https://github.com/Esoteriikos/streaming-video-understanding): answers questions about a live video and shows the moments that support each answer.
- [**Aerial tracking**](https://github.com/Esoteriikos/aerial-tracking-runtime-tensorrt): follows small objects in drone video within a fixed time per frame.
- [**Emotion recognizer**](https://github.com/Esoteriikos/emotion-recognizer): finds faces in photos, video or a webcam and labels the expression.

## Open source

I contribute to open-source AI projects. Recent pull requests:

- **vLLM**: [Explain streaming errors and aborts in the OpenAI-compatible server](https://github.com/vllm-project/vllm/pull/78152)
- **LlamaIndex**: [Support llama-index-program-guidance 0.7.x](https://github.com/run-llama/llama_index/pull/25170)
- **Sentence Transformers**: [Clarify how Matryoshka2dLoss differs from Espresso](https://github.com/huggingface/sentence-transformers/pull/4772)
- **Railtracks**: [Flag decision nodes in the session graph](https://github.com/RailtownAI/railtracks/pull/1969)
- **Railtracks**: [Fix circular links in the MCP tools guide](https://github.com/RailtownAI/railtracks/pull/1968)
- **Advanced Hybrid RAG**: [Test stable ordering of tied FlashRank scores](https://github.com/ShashankS1011/advanced-hybrid-rag/pull/276)
- **Advanced Hybrid RAG**: [Explain reciprocal rank fusion with an example](https://github.com/ShashankS1011/advanced-hybrid-rag/pull/277)

## Experience

- **T-Mobile**, 2026: enterprise data systems, as an intern.
- **eSystems Inc**, 2026: conversational systems and document workflows that take over repetitive work and leave the judgment with people.
- **University of Southern California**, 2025 to 2026: applications and data integration in daily use at the university.
- **HERE Technologies**, 2024: tools that help engineers find their way through complex systems.
- **Tata Consultancy Services**, 2021 to 2024: AI, computer vision and real-time systems for retail.
