# 19. Repo Map

This map lists the **main repo areas you’ll touch most**, grouped by purpose (not exhaustive).

## Top-level (conceptual)

* **Backend API (server-side)**
  The backend has historically had multiple entrypoints; the docs list `app/main.py` and the canonical adapter app under `app/adapters/api/…` and recommend deprecating duplicate apps.  

* **Frontend UI (client-side)**
  The UI lives under `architect_frontend/` and the docs call out the “single client” expectation around `architect_frontend/src/lib/api.ts` with components like the language selector.  

* **Data (lexicon + configuration)**
  Lexicon files are stored per language under `data/lexicon/{ISO_2}/…` and the system enforces ISO-2 consistency (e.g., `data/lexicon/en/`).  
  Key mappings live in `data/config/iso_to_wiki.json`. 

* **Grammars (GF layer + compiled artifact)**
  The core grammar sources live under `gf/` (abstract syntax + per-language app grammars like `gf/Wiki{WikiCode}.gf`), with a compiled binary like `gf/AbstractWiki.pgf` typically generated. 

* **Generated sources (build outputs you should treat as canonical)**
  The repo uses `generated/src` as canonical and `gf/generated/src` as a legacy mirror; you should treat `generated/src` as the source of truth. 

* **Tools & utilities (operators + QA + data ops)**
  `tools/` contains operator-facing CLI apps (including QA suites), while `utils/` contains helper/data-operation scripts; the docs explicitly note the split is confusing and being refactored carefully to avoid breaking the Tools Registry.  
  The Tools Registry is served by the backend router (referenced as `app/adapters/api/routers/tools.py`). 

* **Deployment**
  Reverse proxy config is in `deploy/nginx.conf`, and container wiring is via `docker-compose.yml`.  

* **Project launcher / orchestrator**
  `manage.py` is treated as the canonical entrypoint for align/build/clean flows (and assumes Unix-like venv paths by default). 

## Suggested “tree view” (high-level)

* `app/` — Backend API (canonical entrypoint under `app/adapters/api/…`) 
* `architect_frontend/` — Frontend UI 
* `data/`

  * `data/lexicon/{ISO_2}/…` — Lexicon per language 
  * `data/config/iso_to_wiki.json` — ISO↔WikiCode mapping 
* `gf/` — Grammar sources + compiled grammar output 
* `generated/` — Canonical generated sources 
* `tools/` — Operator tools / QA 
* `utils/` — Data ops + helper scripts 
* `deploy/` — Reverse proxy configuration 
* `docker-compose.yml` — Services wiring 
* `manage.py` — Orchestration entrypoint 
