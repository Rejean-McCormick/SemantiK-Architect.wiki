# 4. Conceptual Flow: Meaning → Text

SemantiK Architect is **generation-first**: it does not “interpret” text; it takes an **unambiguous meaning payload** and renders it into surface language. 

## Flow (at a glance)

**Meaning (Frame or Ninai)** → **Normalize meaning** → **Apply discourse context (optional)** → **Pick language strategy (tier)** → **Realize text (lexicon + grammar)** → **Export (text, optionally UD)** → **Quality checks (optional)** -L79

## Step-by-step

1. **Provide meaning (input)**
   SemantiK Architect accepts meaning in two shapes:

* a **strict, flat semantic frame** (stable production input)
* a **recursive Ninai-style object tree** (more expressive, experimental input) 

2. **Normalize meaning (adapter stage)**
   If the input is Ninai-style, an adapter walks the object tree and converts it into the internal intent/frame representation via a **recursive object-walker** approach (not regex). 

3. **Use context for multi-sentence coherence (optional but core to “naturalness”)**
   If a session is active, the system tracks what entity is “in focus” and can replace repeated names with pronouns (a discourse-planning step). -L20

4. **Select a language strategy (coverage vs precision)**
   The system is designed to span the “long tail” by combining:

* a higher-precision rule-based path (GF-based)
* a broader-coverage path (weighted topology / factory-style linearization) 52L64-L69

5. **Realize the sentence (meaning → surface text)**
   Rendering is the assembly step: it combines

* **lexical choice** (words and their properties)
* **grammar/linearization** (how those words become a correct sentence in the target language) 68

6. **Export (outputs)**
   The primary output is **natural language text**, and the system can also output a **Universal Dependencies (CoNLL-U) view** for validation/evaluation. 

7. **Close the loop with quality checks (optional workflow)**
   A QA loop can compare generated output against a **gold standard** and flag regressions (including automated reporting workflows). 
