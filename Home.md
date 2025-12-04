# Abstract Wiki Architect

**Abstract Wiki Architect** is an industrial-scale toolkit for **Abstract Wikipedia** and **Wikifunctions**.

Instead of writing one renderer per language (300 scripts for 300 languages), this project organises NLG as:

- ~15 shared **family engines** (per language family, in Python),
- hundreds of per-language **configuration cards** (JSON),
- a library of **cross-linguistic constructions** (sentence patterns),
- a **lexicon subsystem** (with room for Wikidata / Wikifunctions bridges),
- and a **QA factory** for large test suites.

The goal is to provide a **professional, testable architecture** for rule-based NLG across many languages, aligned with the ideas behind Abstract Wikipedia and Wikifunctions.

---

## 1. Abstract Wikipedia and Wikifunctions: motivation

Abstract Wikipedia and Wikifunctions aim to:

- represent knowledge in a language-independent way, and  
- render it into many natural languages via functions and language-specific resources.

To do that at scale, you need more than “one script per language”. You need:

- **shared logic per language family** (Romance, Slavic, Bantu, Japonic, …),
- **per-language configurations** (morphology rules, determiners, orthographic details),
- a small, well-defined inventory of **constructions** (“X is a Y”, “X has Y”, “There is a Y in X”, …),
- **lexica** with the right features for NLG (gender, animacy, noun class, etc.),
- and basic **discourse logic** (topics, pronouns, short multi-sentence descriptions).

This repository is my way to:

- make those layers concrete in code,
- explore how lexicon + morphology + constructions + semantics + discourse can be kept separate but interoperable,
- create a reference architecture that can talk to Abstract Wikipedia / Wikifunctions concepts.

It is not an official Wikimedia component, but it is designed with that ecosystem in mind.

---

## 2. Integration into Konnaxion

[Konnaxion](https://github.com/Rejean-McCormick/Konnaxion) is my broader **socio-technical platform** project, focused on:

- roles, responsibilities, and governance structures,
- processes and coordination flows,
- long-term questions around infrastructure, knowledge, and legitimacy.

Konnaxion **is not an AI product** and does not expose AI features to end users. AI is used on the **builder side**: to design, generate, and refactor entire files, modules, and documentation. The running system is conventional software.

The intended relationship between Abstract Wiki Architect and Konnaxion is:

1. **Shared semantic structures**

   - Use similar semantic frames to Abstract Wikipedia (entities, roles, events, biographical frames, membership frames, etc.) for Konnaxion’s knowledge objects.
   - Keep the semantic layer close to what Abstract Wikipedia / Wikifunctions adopt, so ideas – and possibly data – can move between them.

2. **Renderer for multi-lingual narratives**

   - Use Abstract Wiki Architect as a rendering layer for:
     - short descriptions of roles, mandates, and decisions,
     - summaries of processes and events,
     - biographies and contextual information about actors in a socio-technical system.
   - Reuse the same constructions that already express “X is a Polish physicist” to express things like “X is a mediator for Y” or “X coordinates process Z”.

3. **Clear separation of concerns**

   - Within Konnaxion, Abstract Wiki Architect is a **library/subsystem**, not the whole platform.
   - Konnaxion focuses on governance and coordination; Abstract Wiki Architect focuses on transforming structured data into multi-lingual text.

4. **Alignment with Wikimedia**

   - Where Abstract Wikipedia / Wikifunctions stabilise on certain semantic patterns or APIs, Konnaxion can reuse them instead of reinventing them.
   - This repo is a place where that alignment can be tested and iterated in code.

In short: **Abstract Wiki Architect is the NLG / language layer; Konnaxion is the larger socio-technical platform that may reuse it.**

---

## 3. What the tool does (architecture overview)

Very roughly, the architecture is:

> **Engines (families)** + **Configs (languages)** + **Constructions (sentence patterns)**  
> + **Lexica** + **Semantics** + **Discourse** + **Router**

### 3.1 Engines and morphology

- `engines/` – family-level engines (Romance, Slavic, Agglutinative, Germanic, Bantu, Semitic, Japonic, etc.).
  - Each engine knows how its family works (gender systems, cases, agreement, noun classes, etc.).
  - Engines do not hard-code language-specific endings; they consult configuration and lexicon.

- `morphology/` – family-specific morphology modules:
  - use grammar matrices in `data/morphology_configs/` (e.g. `romance_grammar_matrix.json`, `slavic_matrix.json`, …),
  - use per-language configs (e.g. `data/romance/it.json`, `data/slavic/ru.json`),
  - use lemma features from the lexicon,
  - expose a small, clear API to constructions (e.g. inflect NP, choose article, inflect verb).

### 3.2 Constructions (sentence patterns)

Under `constructions/`:

- `copula_equative_simple` – “X is a Y”
- `copula_equative_classification` – “X is a Polish physicist”
- `copula_attributive_np`, `copula_attributive_adj`
- `copula_existential` – “There is a Y in X”
- `copula_locative`
- `possession_have` – “X has Y”
- `intransitive_event`, `transitive_event`, `ditransitive_event`, `passive_event`
- `relative_clause_subject_gap`
- `coordination_clauses`
- `comparative_superlative`
- `causative_event`
- `topic_comment_copular`
- `apposition_np`
- …

Constructions are **family-agnostic**:

- they decide roles (SUBJ, PRED, LOC, OBJ, etc.),
- they call morphology + lexicon to realise noun phrases and verbs,
- they can take discourse information into account (topic vs focus) when available.

### 3.3 Semantics and discourse

- `semantics/` – meaning-level types and helpers:
  - `Entity`, `Location`, `TimeSpan`, `Event`, `BioFrame`, etc.
  - normalisation helpers to turn “loose” input (dicts, CSV rows, Z-objects) into typed semantic objects.
  - bridges for Abstract Wikipedia-style structures.

- `discourse/` – discourse state and information structure:
  - `DiscourseState` for tracking mentioned entities, topics, and salience.
  - information-structure helpers (topic vs focus).
  - referring expressions (full name vs shortened name vs pronoun vs zero subject).
  - simple planners to order several frames into short multi-sentence descriptions.

This is what allows you to go from:

> “Marie Curie is a Polish physicist. Marie Curie discovered radium.”

to:

> “Marie Curie is a Polish physicist. She discovered radium.”

and to topic-comment variants for languages where that matters.

### 3.4 Lexicon subsystem

Under `lexicon/`:

- types (`Lexeme`, forms, etc.),
- loaders and indices,
- normalisation helpers,
- bridges to Wikidata / Abstract Wikipedia-like lexeme data.

Lexicon data in `data/lexicon/` (e.g. `en_lexicon.json`, `fr_lexicon.json`, `it_lexicon.json`, `ru_lexicon.json`, `ja_lexicon.json`, …) typically contains:

- lemma and POS (`NOUN`, `ADJ`, `VERB`, …),
- features (gender, number, noun class, etc.),
- flags (`human`, `nationality`, etc.),
- cross-links (feminine/masculine, plural/singular),
- optional IDs (Wikidata Q-IDs, Lexeme IDs),
- language-specific details needed by morphology.

Supporting tools exist for:

- building / updating lexica from Wikidata,
- computing coverage reports relative to test suites,
- basic lexicon statistics.

### 3.5 Router and profiles

- `language_profiles/` – per-language profiles (family, default constructions, key settings).
- `router.py` – main entry point:

  - sees a **language code** and either:
    - higher-level arguments (like name, profession, nationality), or
    - explicit semantic frames and construction IDs,
  - loads the language profile and lexicon,
  - selects the appropriate family engine and constructions,
  - returns a surface string.

Examples include:

- `render_bio(...)` for biography-like sentences,
- `render_from_semantics(frame, lang_code=...)` for semantic-frame inputs.

---

## 4. How I build it (development approach)

This project is built with a strong emphasis on **architecture and file-level organisation**:

- I focus on decomposition into clear modules (engines, constructions, lexicon, semantics, discourse).
- I aim for **readable, idiomatic Python** in each file: explicit control flow, clear data structures, descriptive names, minimal “clever tricks”.
- The genuine complexity lives in the **overall architecture** and the cross-module interactions, not in dense or obscure local code.

AI is integrated into the process as a **primary development partner**:

- I use models to draft and reshape whole files and documentation, not single lines.
- I steer structure, boundaries, naming, and responsibilities; AI helps fill in and refactor the implementation.
- Automated tests (unit tests and CSV-driven QA suites) are used to stabilise behaviour as the architecture evolves.

The result is a codebase meant to be:

- detailed enough to be realistic,
- structured enough to be a reference,
- adaptable enough to connect with Abstract Wikipedia, Wikifunctions, and Konnaxion.

---

## 5. Links

- **Repository:**  
  [https://github.com/Rejean-McCormick/abstract-wiki-architect](https://github.com/Rejean-McCormick/abstract-wiki-architect)

- **Meta-Wiki (Abstract Wikipedia tools page):**  
  [https://meta.wikimedia.org/wiki/Abstract_Wikipedia/Tools/abstract-wiki-architect](https://meta.wikimedia.org/wiki/Abstract_Wikipedia/Tools/abstract-wiki-architect)

- **Konnaxion (platform reusing these ideas):**  
  [https://github.com/Rejean-McCormick/Konnaxion](https://github.com/Rejean-McCormick/Konnaxion)  
  [https://github.com/Rejean-McCormick/Konnaxion/wiki](https://github.com/Rejean-McCormick/Konnaxion/wiki)

