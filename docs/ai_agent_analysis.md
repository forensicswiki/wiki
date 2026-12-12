---
tags:
  - Analysis Techniques
---
**AI Agent Analysis (or Forensics)** investigates security incidents, unauthorized actions, and
anomalies inside autonomous AI systems. Unlike traditional software that executes fixed machine
code, an AI agent relies on natural language reasoning, dynamic tool selection, and probabilistic
inference.

Following the [Pillars of Forensics](pillars_of_forensics.md), a defensible investigation separates
three foundational layers:

* Concepts
* Methodologies
* Tools

## Concepts and Fundamentals: The "Why" and "What"

**Concepts and fundamentals** explain how an AI agent works and how digital evidence behaves inside
an inference runtime.

The agentic stack comprises three layers:

* **The Harness (Deterministic Wrapper):** Orchestration code (runtime loops, state machines, and
  permission gates) that parses model outputs and runs external tools. It behaves like standard
  software and leaves traditional system artifacts.
* **The Model (Probabilistic Engine):** The Large Language Model (LLM) acting as a
  non-deterministic processor. Because outputs depend on weights, temperature settings, and
  floating-point hardware states, identical inputs rarely produce identical outputs.
* **The Context (Volatile Agent Memory):** The active token window serving as working RAM. It
  stores system instructions, chat history, retrieved documents, and tool outputs. Sliding windows,
  summarization, and pruning constantly overwrite older state.

Generative systems also introduce two distinct causal models:

* **Semantic Hijacking (Prompt Injection):** Attackers hide instructions inside untrusted data such
  as emails, web pages, or code repositories. When ingested, the model fails to separate untrusted
  data from system rules and acts as a confused deputy.
* **Multi-Parent Causality:** Conventional systems follow single-parent process trees where Process
  A spawns Process B. AI agents trigger a single action from multiple simultaneous inputs in the
  context window, forming a directed acyclic graph (DAG) of influence.

## Methodologies and Techniques: The "How"

**Methodologies and techniques** adapt standard forensic phases to handle probabilistic outputs and
volatile token states:

* **Identification:** Mapping all components of the agent environment, including orchestration
  harnesses, Model Context Protocol (MCP) servers, external APIs, vector databases, and data
  ingestion sources.
* **Preservation and Acquisition:** Capturing volatile inference states before pruning occurs.
  Examiners must collect raw input/output token streams, exact model versions, hyperparameters,
  system prompts, and vector memory snapshots alongside disk and network captures.
* **Examination and Analysis:** Reconstructing intent and execution using specialized techniques:
  * *Prompt Injection Forensics:* Tracing data provenance across ingested files to find malicious
    payloads, decoding hidden text (invisible Unicode, white-on-white fonts, or fake system tags),
    and checking long-term memory for persistent poisoning.
  * *Multi-Parent Forensics:* Building causal DAGs to see how multiple inputs, such as a user
    prompt, a policy document, an external webhook, and a sub-agent response, combined to trigger
    an action. In multi-agent systems, this tracks cross-agent contagion from low-privilege workers
    to high-privilege orchestrators.
  * *Tool-Call and Blast-Radius Auditing:* Matching tool-selection tokens from the model against
    deterministic harness logs to verify which actions actually ran versus what the model only
    planned.
  * *Semantic Timeline Reconstruction:* Aligning inference events with network and filesystem
    timestamps while documenting visibility gaps caused by context truncation.
* **Reporting:** Documenting findings objectively while separating deterministic harness execution
  from probabilistic model reasoning, noting any limits on exact replayability.

## Trajectory, Conversation, and Telemetry Log Analysis

Reconstructing an incident requires correlating semantic records (what the model saw and reasoned)
with system telemetry (what the infrastructure executed):

* **Agent Trajectories (Execution Traces):** Step-by-step decision loops recorded as `Thought ->
  Action -> Observation` spans. Trajectories show the exact reasoning step where an agent's goal
  shifted and help separate benign hallucinations from external injections.
* **Conversation and Message Histories:** Raw multi-turn message arrays (`system`, `user`,
  `assistant`, and `tool` roles) preserve the exact prompt state sent at each turn. Unlike
  user-facing chat logs, raw API payloads expose hidden system prompts and unrendered tool outputs
  containing obfuscated directives.
* **Tool Execution and MCP Logs:** Deterministic logs from the harness, MCP servers, and sandboxes
  capture exact arguments, exit codes, and standard output. Comparing model tool requests against
  harness execution logs reveals whether commands were blocked, altered, or run.
* **Infrastructure and Egress Logs:** Host, API gateway, and network records (DNS queries, HTTP
  proxy logs, cloud audit trails, and container filesystem diffs) act as objective ground truth. When
  context pruning truncates semantic logs or an agent alters its own workspace, infrastructure
  telemetry confirms the real blast radius.

### Telemetry Correlation Reference

* **Agent Trajectories:** Reveals intermediate reasoning and goal drift; blind to silent context
  truncation and unlogged model weights.
* **Raw API Message Logs:** Reveals exact token inputs, system prompts, and hidden injection
  strings; blind to whether requested tool calls actually executed.
* **Harness and MCP Logs:** Reveals concrete command parameters, permission checks, and exit codes;
  blind to upstream semantic manipulation inside the LLM.
* **Network and Host Logs:** Reveals actual external connections, file writes, and data
  exfiltration; blind to the natural language intent behind the traffic.

## Memory and RAG Forensics

When agents use Retrieval-Augmented Generation (RAG) or persistent memory stores, compromise can
survive across sessions:

* **Vector Database Auditing:** Inspecting embedding collections, chunk metadata, and ingestion
  timestamps to identify poisoned documents injected into knowledge bases.
* **Similarity Score Reconstruction:** Re-running query embeddings against historical database
  snapshots to verify why a malicious chunk ranked high enough to enter the context window.
* **Persistent Profile Inspection:** Auditing user preference files, episodic memory summaries, and
  dynamic system prompt extensions for unauthorized rules added by prior injections.

## Tools: The Intermediaries

**Tools** capture and parse agentic telemetry across the runtime stack:

* **Harness Observability Frameworks:** OpenTelemetry collectors and tracing suites inside the
  orchestration layer that record spans, latencies, and token payloads.
* **API and MCP Proxy Loggers:** Middleware interceptors that capture raw JSON traffic between the
  model, harness, and external tool servers.
* **Immutable Audit Vaults:** Append-only log storage isolated from the agent's write permissions
  to maintain tamper-evident records.
* **Token and Embedding Inspectors:** Utilities that inspect raw tokenization boundaries, detect
  hidden character encodings, and query vector stores at specific timestamps.

## See Also

* [Chain of Custody](chain_of_custody.md)
* [Cloud Forensics](cloud_forensics.md)
* [Memory Analysis](memory_analysis.md)
* [Pillars of Forensics](pillars_of_forensics.md)
* [Timeline Analysis](timeline_analysis.md)
