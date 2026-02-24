# API Overview

SemantiK Architect exposes a **single, versioned HTTP API** under **`/api/v1`**, and all client-facing endpoints live under that prefix. 

## Base path (deployment)

In the packaged deployment examples, the UI is served under a base path and the API sits under that base path + `/api/v1` (example shown: UI under `/abstract_wiki_architect`, API under `/abstract_wiki_architect/api/v1`). 

## Public vs admin endpoints (auth boundary)

* **Public read endpoints** can be accessible without admin credentials (configurable). 
* **Admin endpoints** require authentication (API key/token). 
* The **Tools API** is explicitly **admin-only**. 49-L54

## Core generation endpoint (meaning → text)

### `POST /api/v1/generate/{lang}`

Language is passed as a **path parameter**.  

**Two supported input shapes (conceptually):**

* **Strict / production path:** a flat “frame” JSON (example: `BioFrame`). 54-L66
* **Prototype / experimental path:** a recursive Ninai-style tree (`UniversalNode`). 

**Response shape (stable envelope):**

* `surface_text`: the generated text
* `meta`: lightweight provenance such as engine/adapter/strategy 

## Session/context support (multi-sentence coherence)

Requests can include a session identifier header to enable discourse behavior across sentences (example shown: `X-Session-ID`). 

## Discovery endpoints (used by the UI)

The target contract includes:

* `GET /api/v1/languages` returning `Language[]` objects (for the language selector). 
* `/api/v1/entities/` returning a defined schema (for entity browsing). 

## Tools API (GUI-driven operations; admin-only)

Tools are executed via an **allowlisted registry** (no arbitrary command execution). 

* `GET /api/v1/tools/registry`: lists tool metadata. 
* `POST /api/v1/tools/run`: runs a tool by `tool_id` and returns a stable execution envelope (trace/output/events/exit code). 

Security note from the spec: do not pass secrets in tool args because args may be echoed in responses/UI bundles. 
