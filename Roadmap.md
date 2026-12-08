# Roadmap

The SA v1 core architecture and canonical pipeline are implemented. The next work is predominantly **release/integration work**, not creation of a second core.

## Immediate milestone — first real released language RuntimeSet

Take a mature GF language (Albanian is a natural current candidate) through the complete SA gate:

```text
real PGF
+ v1 SA↔GF bridge
+ lexical artifact
+ capability profile
+ conformance suite
+ passing evidence
→ RELEASED RuntimeSet
```

Then execute a real end-to-end semantic communication through SA and the concrete GF language.

## Product integration milestones

Build product-specific ACLs when upstream contracts are explicit:

- Kristal semantic/epistemic projection;
- Orgo task/workflow communication;
- eThikos structured thought/argument articulation;
- KeenKonnect/Konnaxion multilingual system communication.

## Language scaling

Once the first profile is proven end-to-end, scaling is primarily:

```text
GF language development
→ artifact build
→ SA conformance
→ RuntimeSet release
```

not modification of shared planning code.

## Later extensions

Only add these when justified by concrete requirements:

- richer discourse/anaphora strategies;
- additional SA↔GF operations;
- richer locale artifacts;
- more capability profiles;
- additional lexical source adapters;
- alternate realizers as explicit adapters (never silent replacements).

## Référence propriétaire — snapshot du 7 décembre 2026

Repository-reported implementation status and remaining work.

### Ecosystem ACL status

The canonical ACL interface, canonical-schema adapter, and `KristalV6Acl` are implemented. The Kristal adapter consumes the explicit portable `semantik.kristal-v6.communication-projection/1.0` boundary, verifies selected-assertion traceability, and preserves v6 role/valuation/applicability/actionability metadata as supporting context. Kristal/Kristall `7.0.0-draft.3.2` is the upstream design baseline and remains outside SA core. DaaT is transport/contract mapping rather than communication selection; Kompiler context does not create obligations. Other product-specific ACLs are added only when the upstream structured semantic contract is explicit. SA does not infer structured meaning from free text or from metadata magnitude inside an ACL.

### Extension candidate v0.11 — qualification FR/EN

Ajout du CLI `preview-candidate-batch` (lot borné de demandes canoniques),
réutilisant exclusivement le moteur `CandidateConformance` et le réalisateur
GF existant. Aucune publication. La recette Defluens v0.11 contrôle parité,
empreintes, blocs et obligations; la conformité linguistique réelle reste à
qualifier sur le poste Windows GF 3.12. Voir
`docs/reference/DEFLUENS_CORE_QUALIFICATION_v011.md`.

Source du dépôt : `docs/22_IMPLEMENTATION_STATUS.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
