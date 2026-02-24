# Inputs: Frames

Frames are the **strict**, **flat JSON** input format used by SemantiK Architect for stable generation. In the system’s dual-path design, Frames correspond to the **“Strict Path”** (validated internal objects such as `BioFrame`) intended for production reliability. :contentReference[oaicite:0]{index=0}

---

## What a “Frame” is

A Frame is a compact, structured way to express **meaning/intention** without tying it to any particular language’s surface grammar.

Conceptually, frames come from “frame-like semantic inputs” (e.g., `BioFrame`) that can later be mapped from richer semantic formalisms. :contentReference[oaicite:1]{index=1}

---

## How SemantiK Architect interprets Frames

- A Frame is identified by a **`frame_type`** field (e.g., `"bio"`).
- The remaining fields are the **arguments/slots** needed to express that meaning (e.g., `name`, `profession`, etc.).
- If `frame_type="bio"`, the request is handled by the strict path and validated as a `BioFrame`. :contentReference[oaicite:2]{index=2}

---

## Example: BioFrame (illustrative)

This example shows the “shape” of a typical Frame request:

```json
{
  "frame_type": "bio",
  "name": "Alan Turing",
  "profession": "computer scientist",
  "nationality": "british",
  "gender": "m"
}
````



(Other frame types will define different slots.)

---

## When to use Frames vs Ninai

Use **Frames** when you want:

* a **simple, stable contract** for upstream systems you control,
* **strict validation** and predictable behavior,
* an intentionally “flat” meaning form that is easy to author and debug. 

Use **Ninai** when you want:

* a recursive object-tree meaning representation that can be adapted into Frames by the Ninai bridge. 

See also:

* [[Inputs: Ninai|Inputs-Ninai]]
* [[API Overview|API-Overview]]


