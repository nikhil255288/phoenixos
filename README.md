PhoenixOS
An Operating-System-Inspired Runtime for Confidence- and Risk-Calibrated Agent Routing
PhoenixOS is a research platform for studying how multi-agent LLM systems should route tasks across a heterogeneous pool of models under real constraints — cost, latency, privacy, and (most importantly) calibrated risk. The core contribution, CAMR (Confidence- and Risk-Calibrated Model Router), combines a contextual bandit that learns routing utility online with a conformal risk control layer that gives the escalation threshold a distribution-free statistical guarantee — not just a tuned hyperparameter.
This is not another agent framework wrapper. It's an infrastructure platform built to support one rigorous, falsifiable research contribution (see `docs/research_statement.md`), with a clearly scoped future-work agenda for follow-on projects (hierarchical memory, distributed scheduling, security-aware routing at scale, multimodal runtimes).
---
Why "Operating System"?
PhoenixOS borrows OS design vocabulary because the mapping is genuinely useful, not just a metaphor:
PhoenixOS component	OS analogy
Multi-agent kernel (`packages/os/agents`)	Process scheduler
Memory system (`packages/os/memory`)	Virtual memory / paging
Tool registry (`packages/os/tools`)	Filesystem / device drivers
CAMR router (`packages/router`)	Kernel scheduling policy
Observability (`packages/os/observability`)	`/proc`, system monitoring
---
Repository Structure
```
phoenixos/
├── packages/
│   ├── router/          # CAMR: contextual bandit + conformal risk control + utility function
│   ├── bench/           # PhoenixBench-mini: datasets, evaluation protocol, baselines
│   └── os/              # Runtime: agent kernel, memory, tools, observability
│       ├── runtime/     # Core execution loop, job scheduling
│       ├── agents/      # Planner/research/reasoning/coding/critic/verifier agents
│       ├── memory/      # Episodic/semantic memory + Digital Twin agent-state schema
│       ├── tools/       # Tool registry, sandboxed execution, permission system
│       └── observability/  # OpenTelemetry/Prometheus integration, explainability trace
├── docs/
│   ├── roadmap.md               # Full phased build plan
│   └── research_statement.md    # What this project is, for academic/RA-GA outreach
├── paper/
│   └── draft.md          # Working paper draft (formalization, hypotheses, results)
├── experiments/
│   └── TEMPLATE.md       # One file per experiment — goal, dataset, models, outcome, decision
├── config/
│   └── models.yaml       # Locked model pool + baseline routing strategies
├── k8s/                  # Kubernetes manifests (k3s for dev, EKS for scaling runs)
├── docker-compose.yml    # Local dev environment (Postgres, Redis, API service)
└── requirements.txt
```
This is currently a monorepo by design — `packages/router`, `packages/bench`, and `packages/os` have clean internal boundaries so any of them can be split into a standalone repo later (e.g., if `phoenix-bench` becomes independently useful to other researchers) without a rewrite. See `docs/roadmap.md` §13 for the split criteria.
---
Core Research Contribution
Problem: Existing agent-routing systems (RouteLLM, static thresholds in AutoGen/LangGraph/CrewAI) optimize cost/latency/quality but treat the escalation threshold as a tuned hyperparameter, with no guarantee on how often a low-confidence answer slips through unescalated.
Approach: CAMR separates routing into two parts —
A contextual bandit (LinUCB/Thompson Sampling — intentionally standard, not the contribution) that learns per-context utility weights across accuracy, cost, latency, and privacy.
A conformal risk control layer (Angelopoulos et al.) that calibrates the escalation threshold on a held-out set so the empirical risk rate is provably bounded below a target level, with Mondrian conformal prediction for subgroup-specific thresholds (by task type, privacy tier, or trust level).
Full mathematical formalization, hypotheses (H1-H6), experiment design, and statistical analysis plan are in `paper/draft.md` and `docs/roadmap.md`.
---
Status
🚧 Early development. Core runtime and agent kernel scaffolding in progress. See `docs/roadmap.md` for the full phase plan and current phase.
---
Getting Started (local dev)
```bash
# Clone and enter
git clone https://github.com/<your-username>/phoenixos.git
cd phoenixos

# Set up Python environment
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Start local infrastructure (Postgres, Redis)
docker compose up -d

# Run the API (once implemented)
uvicorn packages.os.runtime.main:app --reload
```
---
Locked Model Pool & Baselines
See `config/models.yaml`. This list is frozen once experiments begin — see `docs/roadmap.md` §2 for the rationale and change-control process.
---
Experiment Registry
Every evaluation run that could inform a design decision or appear in the paper gets a file in `experiments/`, following `experiments/TEMPLATE.md`. This is not for debugging/smoke-test runs — only for results that matter.
---
Roadmap
Full phased plan (infrastructure phases, the CAMR contribution, benchmark design, and explicit future-work agenda for follow-on papers) is in `docs/roadmap.md`.
Research Statement
For academic outreach / RA-GA context, see `docs/research_statement.md`.
---
License
[Choose and add: MIT / Apache 2.0 recommended for research code you want others to build on]
Citation
```bibtex
@misc{phoenixos2026,
  title  = {PhoenixOS: Confidence- and Risk-Calibrated Routing for Multi-Agent Systems},
  author = {[Your Name]},
  year   = {2026},
  note   = {Work in progress},
  url    = {https://github.com/<your-username>/phoenixos}
}
```