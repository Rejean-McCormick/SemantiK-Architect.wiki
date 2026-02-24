# 15. Add a Language (High Level)

## Goal

Bring a new language online with a **minimal, runnable** generation path first, then iterate toward higher quality using the system’s maturity signals.

SemantiK Architect treats “language support” as a **measured state** (not a checkbox): the Everything Matrix computes per-language scores that drive build/runtime decisions. 

---

## Step 1 — Choose the initial quality path (Tier choice)

Pick the best available strategy for the language:

* **Tier 1 (High quality):** if the language already has strong grammar support (GF/RGL path). 
* **Tier 3 (Guaranteed availability):** if it’s under-resourced, start with the **weighted topology / factory** approach so the language is available quickly, then improve later. 

---

## Step 2 — Create the language “home” using ISO-2

Add the language using the **two-letter ISO code** everywhere (this is explicitly enforced). 

---

## Step 3 — Seed the minimum Lexicon so the language is runnable

A language is considered “data-ready” based on Lexicon maturity. Minimum expectations are defined explicitly (e.g., “Minimal” requires `core.json` with more than 10 words; “Functional” adds `people`). 

Bootstrapping workflow (high level):

1. Create the language lexicon directory
2. Seed `core.json` (manually or via helper tooling)
3. Run the audit so the system detects the new language 

Important guardrail: if the “core seed” is too low, the system marks the language non-runnable to avoid crashes from empty dictionaries. 

Optional: the Lexicographer helper exists specifically to prevent “empty dictionary” languages by generating a starter `core.json`. 

---

## Step 4 — Register + audit via the Everything Matrix

Do not hardcode language lists. The documented rule is: **create the file structure** and let the Matrix indexer pick it up. 

The Matrix is described as the “central nervous system” that drives autonomous decisions (e.g., high-road vs safe-mode). 

---

## Step 5 — Add at least one correctness checkpoint (so it can’t silently regress)

Quality is not “it compiles.” The Judge compares generation to a **Gold Standard** dataset (notably described as migrated from Udiron) and applies a pass/fail threshold. 
Contributing guidance also states PRs can be blocked if Judge similarity drops below **0.8** for existing languages. 

If your language work includes new syntactic constructors in the factory path, you must keep UD export mappings in sync (standards compliance rule). 

---

## Definition of “done” (for a first PR)

A new language is “added” when:

* It exists under the ISO-2 naming scheme 
* It has at least a minimal Lexicon seed that makes it runnable 
* It shows up in the Everything Matrix audit 
* It has at least one Gold Standard case so quality can be tracked over time 
