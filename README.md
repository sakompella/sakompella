# Aditya Kompella

Hi! I'm a third-year CS student at Northeastern University concentrating in AI. I build agents and LLM evals, and train small RL models to play games. I'm moving toward AI safety, interpretability in particular.

---

## Technical Skills

**Languages**: Rust / Python / Java / JavaScript / TypeScript / C / C++ / SQL / x86_64 Assembly / Bash / Racket / Bend2 / Nix

**Frameworks & Libraries**: Scikit-learn / Pandas / NumPy / PyTorch / React / Svelte / Effect / FoldKit / Spring Boot / FastAPI / Flask

**Technologies**: Git / Docker / PostgreSQL / SQLite / Linux / MCP / Cloudflare Workers / Durable Objects / Containers / R2

---

## Currently Working On

**Firmware & Application Engineer** | Northeastern Satellite Laboratory | Jan 2026 – Present

- Architecting astronautical simulation modeling software using Python to improve iteration speed of simulation creation and reduce friction for simulation team members with minimal Python / programming experience
- Improving star-tracking on a 2U small-satellite system using PyTorch and ML / computer vision techniques, in combination with NU RiVER Lab / NASA / JPL
- Built a self-hosted CI/CD runner using real satellite hardware, using Yocto to build images, with multi-board and multi-subsystem communication for concurrent test running

---

## Previously

**AI Operations Co-op** | Quince | Sep – Dec 2026

- Built new Python tooling for Customer Experience agents to reduce escalation and tool-call error rates
- Designed, configured, and evaluated production AI chatbots, increasing deflection rate by 11%
- Built out AI monitorability services to track and fix further errors, and brought software engineering practices to non-technicals

**Software Developer Intern** | CGI, New York City | Jun – Aug 2026

- Architected & built a permission-aware semantic document search agent utilizing RAG connected to Jira, Confluence and SharePoint, exposed over MCP, in TypeScript. Recently deployed to an internal team with 30 daily users
- Architected & built an AI-enabled project management tracker that is agile-oriented and contract-aware, with an extension API for future work
- Led non-technical Business Analyst interns in technical design, writing code & code review, and presented a minimum viable product
- Gathered requirements and interviewed stakeholders at all levels across two county-gov projects to propose 3 potential org-wide solutions in workflow efficiency

---

## Featured Projects

### Buckshot Arena: [repo](https://github.com/sakompella/buckshot) / [findings](https://buckshot.akompella.dev)

**Oct – Nov 2026**: Python, PyTorch, Bend2, Lean, Rust, TypeScript, MCP, Cloudflare

A recreation of Buckshot Roulette as an LLM benchmark and as a PPO environment

- Trained a single transformer on over 220,000 recorded LLM decisions. On held-out matches, it predicts the LLM's exact move on 80.3% of turns.
- Ran over 5,000 matches across Claude and GPT models and wrote a minimax engine in Rust to score every move.
- Trained small PPO models through self-play on a CPU. A two-layer MLP won 66.7% of matches against the minimax engine.
- Wrote the rules in Bend. Proved the state machine valid with a Lean-built proof kernel. Checked the Rust port against Bend with fuzzed tape replay and property tests.

### [hack-transfer](https://github.com/sakompella/hack-transfer)

**Dec 2026**: Python, PyTorch, Transformers, PEFT (LoRA), TRL, scikit-learn

A small experiment in getting a LoRA'd Qwen3-4B to catch reward hacking kinds it hasn't trained on.

### mc-agent

**Oct 2026 – Present**: TypeScript, Bun, Effect, Kotlin, Fabric, Paper

An evaluation environment for LLMs to interact with Minecraft in a realtime-ish environment without extending into questionably useful client mods (work in progress)

- Built an agent that writes and runs its own TypeScript programs to play Minecraft. The game keeps running while the model thinks.
- Evaluated 8 models over more than 300 scored runs.
- Had Sonnet 5.6 label 154 failed runs and team games, mostly with older agent versions. In 66%, the agent's program kept running without detecting the problem.

### [smash-rl](https://github.com/sakompella/smash-rl)

**Nov 2026 – Present**: Python, PyTorch, NumPy, Gymnasium, C

An RL agent learning to play Super Smash Bros. Ultimate as Donkey Kong (work in progress)

- Trained a small causal transformer to imitate CPU players in Donkey Kong mirror matches on Final Destination.
- Used PPO to train the agent against CPUs, itself and earlier versions of itself.

### [stumble](https://github.com/sakompella/cf-stumble)

**Aug – Sep 2026**: TypeScript, Cloudflare Workers, Dynamic Workers, Durable Objects, Containers, R2

- Built a self-modifying coding agent that edits its own code, rebuilds itself from a git commit, and hot-swaps the running version
- Designed an immutable versioned switch that prevents the agent from breaking, with Dynamic Workers & R2 for speedy self-rollbacks
- Split shell exec between a Dynamic Worker isolate for low latency, and CF Containers with filesystem snapshots for full control

### [rlm-anywhere](https://github.com/sakompella/nit-agent-rlm-anywhere)

**Jun 2026**: Rust

- Built an HTTP proxy to integrate existing coding agents to use [Recursive Language Models](https://arxiv.org/abs/2512.24601) (subagent context-optimization)

### [BrainViz](https://github.com/sakompella/brainstorm-hackathon)

**Precision BrainStorm 2026 Hackathon | Jan 2026**: Python, FastAPI, Scikit-learn, JavaScript, WebSocket

- Designed and built a real-time surgical visualization tool that processes input neural data to guide neurosurgeons, using a CNN-based signal processing pipeline
- Won 3rd place in its sub-competition, with the UI design called out by judges

---

## Contact

**Email:** kompella.sa [at] northeastern.edu

**LinkedIn:** [linkedin.com/in/sakompella](https://www.linkedin.com/in/sakompella)

**Substack:** [sakompella.substack.com](https://sakompella.substack.com)

**Location:** Boston, MA

**Availability:** May – December 2027 for summer/fall internships and co-ops

---

_BS in Computer Science, Concentration in Artificial Intelligence_

_Northeastern University, Class of 2028_

**Coursework:** Machine Learning, Distributed Systems, Graduate Algorithms, Database Design, Computer Systems, Object-Oriented Development, Foundations of Data Science, Foundations of Cybersecurity, Probability and Statistics
