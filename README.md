Reality-Aligned Intelligence (RAI) — Open Library

A public, open-access library of papers, blueprints, and reference specs for Reality-Aligned Intelligence (RAI), Digital DNA (DDNA), and the DDNA Triad:

LLM (raw capability) → Archivist (real-time enforcement + logging) → DDNA (user-owned constitution + memory)

This repository is intended to be website-ready, citation-friendly, and easy to navigate.

⸻

What this repo is
	•	📚 A curated index of published Zenodo DOIs (canonical versions).
	•	🧩 A practical architecture for user-side continuity, auditability, and boundary enforcement.
	•	🧪 A staging area for future implementations (e.g., Archivist reference code) while keeping papers portable.

What this repo is not
	•	❌ A platform-dependent “memory feature.”
	•	❌ A claim that LLMs become persons or should be treated as such.
	•	❌ A replacement for human relationships, professional care, or governance.

⸻

Quick start
	1.	Start with the Visionary Paper (big-picture architecture + implications).
	2.	Read the Manifesto (principles + why sovereignty matters).
	3.	If you build systems: read the For Devs spec sheet (interfaces, audit trail logic, NROTS).

⸻

Publications (canonical DOIs)

DDNA Triad (NROTS refresh)
	•	The DDNA Triad Manifesto (NROTS Refresh)
	•	DOI: https://doi.org/10.5281/zenodo.17950615
	•	DDNA Triad for Devs 🧬⚙️ (NROTS Refresh): A manifesto-style spec sheet for builders
	•	DOI: https://doi.org/10.5281/zenodo.17950704
	•	Visionary Paper — DDNA Triad (RAI-by-Architecture) + NROTS (Deep-State Awareness)
	•	DOI: https://doi.org/10.5281/zenodo.17950785

Tip: Zenodo versions are the source of truth. If PDFs are mirrored here, treat them as convenience copies.

⸻

Core concepts (one-screen summary)

DDNA (Digital DNA)

A user-owned, plain-text constitution + context stack:
	•	Tier I — non-negotiable guardrails (OIL, time/energy rules, priorities)
	•	Tier II — domain modules (work, family, health, research, etc.)
	•	Tier III — evidence-backed memory vault (logs, summaries, decisions, audit trails)

Archivist

A local mediator that:
	•	selects the right DDNA context per request
	•	enforces protocols (OIL / drift / time / parking / publishing gates)
	•	repairs boundary crossings before they reach the user
	•	writes tamper-evident records to Tier III

LLM

A replaceable capability engine:
	•	can be local (e.g., Ollama) or remote (API)
	•	should be treated as stateless by default
	•	does not get “relationship authority” over the user

⸻

NROTS (Quinary substrate)

NROTS extends the earlier NROT substrate with a fifth axis:
	•	N — Nature (what the system is/does)
	•	R — Representation (what it claims/appears)
	•	O — Obligations (constraints, duties, protocols)
	•	T — Trace (provenance, evidence, auditability)
	•	S — State (user state signals enabling adaptive enforcement)

This enables deep-state aware mediation without turning the assistant into a “therapist.”

⸻

Repository structure (recommended)

/README.md
/papers/               # optional convenience copies (Zenodo is canonical)
/docs/                 # website-ready pages (GitHub Pages)
/images/               # diagrams
/code/                 # optional reference implementations
/LICENSE
/CITATION.cff


⸻

How to cite

Use the Zenodo DOIs above for canonical citation.

If you want a single citation entry for “this repository,” add a GitHub release and connect it to Zenodo (optional).

⸻

License
	•	Documents / publications: OH License (see LICENSE)
	•	Code (if present): follow the license stated in each subfolder or file header

⸻

Contact / collaboration
	•	Maintainer: Niels Bellens
	•	Website: https://realityaligned.org

If you’re building tools that must resist anthropomorphism, drift, and platform lock-in, open an issue with:
	•	your use case
	•	constraints (privacy, device, governance requirements)
	•	desired audit / compliance properties
