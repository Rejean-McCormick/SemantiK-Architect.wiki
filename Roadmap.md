# Roadmap.md — SemantiK Architect

> Formerly “Abstract Wiki Architect”. SemantiK Architect is not affiliated with WMF/Abstract Wiki.

## Guiding principles
- **Deterministic builds by default** (no automated LLM calls during the normal build sequence). :contentReference[oaicite:0]{index=0}
- **Human-in-the-loop** for complex grammar repairs; AI tools (if enabled) are interactive, not “fire-and-pray” build hooks. :contentReference[oaicite:1]{index=1}
- **Quality is enforceable** via Gold Standard + Judge thresholding. :contentReference[oaicite:2]{index=2}

---

## Near-term (Wiki v1 scope)
### 1) Product clarity + documentation stabilization
- Publish the **short GitHub Wiki** (Home, Positioning, How it Works, Quality, Using, Dev Notes, Project).
- Align wording across docs on AI usage and build determinism (remove contradictions). :contentReference[oaicite:3]{index=3}
- Normalize naming (“SemantiK Architect”) across UI/docs/repo.

### 2) Language onboarding (reliable first pass)
- Make “Add a language” consistently result in a **runnable** language (minimum lexicon seed + matrix detection).
- Keep **Everything Matrix** as the single discovery/health registry that drives build strategy. :contentReference[oaicite:4]{index=4}

### 3) Verifiability baseline
- Ensure **Gold Standard** dataset is in place and Judge gating is stable (target threshold behavior is documented). :contentReference[oaicite:5]{index=5}
- Keep UD export usable as a validation surface where applicable.

---

## Execution order (implementation roadmap, simplified)
1. **Foundation**: config cleanup + topology weights file. :contentReference[oaicite:6]{index=6}  
2. **Deterministic adapters**: Ninai adapter + UD mapping. :contentReference[oaicite:7]{index=7}  
3. **Core logic**: weighted factory + session context hooks. :contentReference[oaicite:8]{index=8}  
4. **Optional AI services**: frozen prompts + Judge improvements (kept out of the default build path). :contentReference[oaicite:9]{index=9}  
5. **Integration**: wire middleware + finalize orchestration. :contentReference[oaicite:10]{index=10}  

---

## Later (v2 — explicitly out of “simple wiki” scope)
- **Learned micro-planning**: optional pre-render rewriting for style variation (“formal”, synonym choices) before deterministic rendering. :contentReference[oaicite:11]{index=11}