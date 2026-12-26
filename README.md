# Shubham Chaudhari

I put AI into software people can use and trust: agents that ask before they act, interfaces that show what the AI did, and the backend that keeps it reliable.

I'm finishing an M.S. in Computer Science at the University of Southern California. I've worked on conversational and document workflows at eSystems, tools for engineers at HERE Technologies, and three years of AI and computer vision for retail at Tata Consultancy Services.

[Website](https://esoteriikos.github.io) · [LinkedIn](https://www.linkedin.com/in/shubham-ch)

## AI in products

| Project | What a person can do with it | How it behaves |
|---|---|---|
| [**Web assistant for blind users**](https://github.com/Esoteriikos/screen-reader-agent-for-blind-users) | Say what you want from a web page, and have it found and done for you | Completes all 20 test tasks, and asks twice before it sends, pays or deletes |
| [**Agent run review console**](https://github.com/Esoteriikos/agent-run-review-console) | Open a failed AI agent run and jump to the step that went wrong | Names the exact step in 31.7% of 161 failed runs, against 20.5% for the best fixed guess |
| [**Parallel coding agents**](https://github.com/Esoteriikos/parallel-agent-merge-coordinator) | Give several coding agents work in one repository and merge it safely | Stops 10 of 12 breaking conflicts in its test set, where Git alone stops 3 |
| [**DevOps Command Center**](https://github.com/Esoteriikos/LLM-MCP-Command-Center) | Run Git and Docker tasks by asking in plain English | Gemini picks the tool, and MCP runs it |
| [**Financial research platform**](https://github.com/Esoteriikos/Financial-Research-Platform) | Enter a stock ticker and get a research report to read or download | Combines live market data, news and Gemini analysis |
| [**Real-time voice and robot serving**](https://github.com/Esoteriikos/deadline-aware-realtime-model-serving) | Talk to an assistant and interrupt it mid-sentence | Stops the reply when you speak, and drops work nobody needs |

## The engineering behind it

An AI feature is only as good as the software around it. These are the parts I've built to keep it safe, repeatable, fast and affordable.

| Project | What it does | Result |
|---|---|---|
| [**Safe agent runtime**](https://github.com/Esoteriikos/safe-agent-execution-runtime)<br>Python, Firecracker | Lets an AI agent work inside a microVM, then undoes its file and database changes | Forks a running sandbox in 0.07 s, against 0.77 s for a fresh one |
| [**ML artifact ledger**](https://github.com/Esoteriikos/ml-artifact-ledger)<br>Python | Versions data, models, config and code together, and rebuilds a model from its record | A 1% change to a 1 GiB file adds 13.6 MiB, against 1,024 MiB with DVC or Git LFS |
| [**Log engine**](https://github.com/Esoteriikos/partitioned-log-engine-with-query-planner)<br>Go | Uses small indexes to decide which data a query can skip before reading it | Exact-value queries run 19 to 125 times faster than its own full scan |
| [**GPU cluster scheduler**](https://github.com/Esoteriikos/gpu-cluster-fair-share-scheduler)<br>Go | Shares a GPU cluster fairly between teams, tested on public traces | Cut p95 wait from 35 hours to 29 minutes on Microsoft's Philly trace at 80% load |

Also: [how far an AI judge can be trusted](https://github.com/Esoteriikos/calibrated-agent-judge-evaluation), measured on 3,430 public agent runs, and [LLM batch inference](https://github.com/Esoteriikos/preemption-safe-llm-inference-platform) that keeps going when a GPU is taken away.

## Experience

- **T-Mobile**, 2026: enterprise data systems, as an intern.
- **eSystems Inc**, 2026: conversational systems and document workflows that take over repetitive work and leave the judgment with people.
- **University of Southern California**, 2025 to 2026: applications and data integration in daily use at the university.
- **HERE Technologies**, 2024: tools that help engineers find their way through complex systems.
- **Tata Consultancy Services**, 2021 to 2024: AI, computer vision and real-time systems for retail.

## Tools I use most

- **AI:** LLM APIs, agents, MCP, LangGraph, evaluation, PyTorch, vLLM
- **Product:** Python, FastAPI, TypeScript, React
- **Systems:** Go, C++, CUDA, Docker, Kubernetes, Linux
