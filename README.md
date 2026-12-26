# Shubham Chaudhari

I build systems that sit underneath AI: LLM inference, GPU performance, agent infrastructure, and the storage and scheduling around them.

I'm finishing an M.S. in Computer Science at the University of Southern California. Before that I spent three years at Tata Consultancy Services building real-time computer vision and retail systems.

[Website](https://esoteriikos.github.io) · [LinkedIn](https://www.linkedin.com/in/shubham-ch)

## Selected work

Each result was measured by a script in its repository, which also lists the hardware and the command to repeat it.

| Project | What it does | Result |
|---|---|---|
| [**Order book engine**](https://github.com/Esoteriikos/order-book-replay-and-risk-engine)<br>C++20 | Rebuilds a limit order book from a market feed and recomputes risk after every message | 927,932 messages a second on one thread, with a p99 of 287 ns |
| [**Log engine**](https://github.com/Esoteriikos/partitioned-log-engine-with-query-planner)<br>Go | Uses small indexes to decide which data a query can skip before reading it | Exact-value queries run 19 to 125 times faster than its own full scan |
| [**Safe agent runtime**](https://github.com/Esoteriikos/safe-agent-execution-runtime)<br>Python, Firecracker | Lets an AI agent work inside a microVM, then undoes its file and database changes | Forks a running sandbox in 0.07 s, against 0.77 s for a fresh one |
| [**ML artifact ledger**](https://github.com/Esoteriikos/ml-artifact-ledger)<br>Python | Versions data, models, config and code together, and rebuilds a model from its record | A 1% change to a 1 GiB file adds 13.6 MiB, against 1,024 MiB with DVC or Git LFS |
| [**eBPF probes**](https://github.com/Esoteriikos/ebpf-process-network-probes)<br>Go, C | Records Linux process and network events, and protects the important ones in a flood | Kept every program start in a UDP flood, where a plain ring buffer kept 14% to 51% |
| [**GPU cluster scheduler**](https://github.com/Esoteriikos/gpu-cluster-fair-share-scheduler)<br>Go | Shares a GPU cluster fairly between teams, tested on public traces | Cut p95 wait from 35 hours to 29 minutes on Microsoft's Philly trace at 80% load |

## GPU and inference systems

- [**Preemption-safe LLM inference**](https://github.com/Esoteriikos/preemption-safe-llm-inference-platform): batch inference on vLLM that keeps going when GPUs are taken away.
- [**Deadline-aware model serving**](https://github.com/Esoteriikos/deadline-aware-realtime-model-serving): one scheduler for voice assistants you can interrupt and robots that never wait.
- [**PyTorch to Triton compiler**](https://github.com/Esoteriikos/fx-mlir-triton-kernel-compiler): fuses a model's operations and generates GPU kernels through MLIR.
- [**Power-aware inference scheduler**](https://github.com/Esoteriikos/power-aware-inference-scheduler): tunes batch size and GPU clocks to stay under a power cap.
- [**Fast CUDA filters**](https://github.com/Esoteriikos/Fast-CUDA-Filters): image filters written in CUDA C++, 2.1 to 3.3 times faster than OpenCV on the CPU for Gaussian blur.

## Agents and evaluation

- [**Agent run review console**](https://github.com/Esoteriikos/agent-run-review-console): finds the step where an agent run went wrong.
- [**Parallel agent merge coordinator**](https://github.com/Esoteriikos/parallel-agent-merge-coordinator): lets several coding agents work on one repository and catches conflicts that Git misses.
- [**Agent judge evaluation**](https://github.com/Esoteriikos/calibrated-agent-judge-evaluation): measures how well a judge ranks coding-agent runs, using 3,430 public runs.
- [**Screen reader agent**](https://github.com/Esoteriikos/screen-reader-agent-for-blind-users): describes a web page, finds what you ask for, and acts only after you say yes.

## Experience

- **T-Mobile**, 2026: enterprise data systems, as an intern.
- **eSystems Inc**, 2026: conversational systems and document workflows.
- **University of Southern California**, 2025 to 2026: applications and data integration for the university.
- **HERE Technologies**, 2024: tools that help engineers work with complex systems.
- **Tata Consultancy Services**, 2021 to 2024: computer vision and real-time retail systems.

## Tools I use most

Python, Go, C++, CUDA and TypeScript. PyTorch, vLLM, Triton and TensorRT. Linux, Docker, Kubernetes, Firecracker and eBPF.
