# Glossary (SemantiK Architect)

> **Naming note:** *SemantiK Architect* is the current name of the project (formerly **Abstract Wiki Architect**). The terms below keep the original vocabulary where it’s still useful.

---

## Project + ecosystem terms

* **SemantiK Architect**: A hybrid natural-language generation (NLG) engine that turns structured meaning into multilingual text, with strong emphasis on scalable language coverage (including long-tail languages).
* **Abstract Wiki Architect (legacy name)**: Former name used throughout the v2 docs and code comments.
* **GF (Grammatical Framework)**: The grammar formalism/toolchain used to define abstract + concrete grammars and compile them into a runtime binary.
* **RGL (Resource Grammar Library)**: GF’s standard library implementing morphology and syntax for ~40 languages; used as the “High Road” source. 
* **UD (Universal Dependencies)**: A dependency-grammar standard used here primarily as an evaluation/export target (via CoNLL-U). 
* **Ninai Protocol**: An external meaning-representation format (“abstract notation used … to represent meaning”) that SemantiK Architect can accept as input. 

---

## Meaning representations (inputs)

* **Semantic Frame**: A language-agnostic JSON object representing intent (e.g., `BioFrame`, `EventFrame`) and used as a stable API input. 
* **BioFrame / EventFrame**: Concrete frame “shapes” (types) of semantic frames used by the strict/production input path. 
* **UniversalNode**: A recursive input form (prototype/experimental path) associated with Ninai-style JSON trees. 
* **NinaiAdapter**: The bridge that walks a Ninai recursive JSON object tree and converts it into the engine’s internal representation. 

---

## Core GF / linguistics concepts

* **Abstract Syntax**: The language-independent “skeleton” defining *what* can be expressed. 
* **Concrete Syntax**: A language-specific implementation defining *how* to express it in a given language. 
* **Linearization**: Turning a tree (abstract syntax) into a flat text string (concrete output) at runtime. 
* **Morphology**: Word-internal structure/inflection (e.g., plurals, tense); handled richly by RGL (Tier 1) and more simply in Tier 3. 

---

## Language coverage strategy

* **Tier 1 (“High Road”)**: Mature languages backed by RGL; highest quality. 
* **Tier 3 (“Factory”)**: Auto-generated “pidgin” grammars that prioritize availability over linguistic completeness. 
* **Hybrid Factory**: The overall strategy combining Tier 1 (expert/RGL) and Tier 3 (auto-generated) to reach full language coverage. 
* **Weighted Topology**: The Tier 3 mechanism that uses configurable weights (rather than hardcoded templates) to decide word order (e.g., SVO/SOV). 

---

## Build + runtime artifacts

* **Everything Matrix**: A dynamic registry (`everything_matrix.json`) tracking maturity/build status per language; replaces static configuration by scanning the filesystem. 
* **Two-Phase Build**: Build strategy that (1) verifies languages into temporary objects, then (2) links them into one final binary—avoiding the “Last Man Standing” overwrite bug. 
* **PGF (Portable Grammar Format)**: The compiled GF binary format loaded by the API (e.g., `gf/AbstractWiki.pgf`). 

---

## Outputs + evaluation

* **Text output**: The default output port (surface string). 
* **CoNLL-U output**: Optional output format for UD-style dependency representation. 
* **Construction-Time Tagging**: Idea that because the system constructs the sentence, it can map internal constructors to UD tags reliably for evaluation/export. 
* **Gold Standard**: A curated set of verified intent/text pairs used to validate quality across languages. 
* **Judge (Agent)**: QA agent that compares engine output against Gold Standard data and can auto-file GitHub issues when quality drops. 

---

## Data organization

* **Domain Sharding**: Splitting vocabulary into smaller topic files (e.g., `science.json`, `people.json`) to load only what’s needed. 
* **Wikidata QID mapping**: Lexicon alignment approach that maps entries to Wikidata identifiers for semantic grounding. 

---

## Software architecture + orchestration terms

* **Hexagonal Architecture (Ports & Adapters)**: Pattern used to isolate core domain logic from infrastructure (APIs, storage, etc.). 
* **Saga Pattern**: A way to coordinate long-running, multi-step processes (used implicitly for async/hot-reload flows). 

---

## Context + discourse

* **Context (Session State)**: The “memory” layer that stores session state (via Redis) to support multi-sentence discourse behavior. 
* **Discourse Planner**: Component that consults session state to make discourse decisions. 
* **Pronominalization**: Replacing repeated entity mentions with pronouns when context indicates it’s appropriate. 

---

## AI automation terms (project-specific)

* **Architect (Agent)**: Agent that generates/repairs GF code when builds fail or languages are missing/invalid. 
* **Surgeon (Agent)**: Auxiliary agent category referenced in configuration alongside Architect. 
* **Frozen System Prompt**: A fixed prompt source used to keep agent output deterministic and “non-chatty.” 
