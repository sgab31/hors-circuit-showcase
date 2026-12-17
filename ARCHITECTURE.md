# Architecture and evidence / Architecture et preuves

## Documented prototype / Prototype documenté

```mermaid
flowchart LR
  S[Imported snapshot] --> P[Python service]
  P --> U[Search and exploration UI]
  U --> H[Human review]
  P -. experimental .-> L[Optional local model]
```

The source snapshot is imported; this diagram does not imply automated collection. / L'instantané est importé ; ce schéma ne suppose pas de collecte automatisée.

## Target architecture / Architecture cible

```mermaid
flowchart LR
  A[Independent network A] <-. open exchange .-> X[Minimal exchange contract]
  B[Independent network B] <-. open exchange .-> X
  X -. discovery .-> H[Hors-Circuit]
```

Dashed links are research objectives, not deployed federation. / Les liens pointillés sont des objectifs de recherche et non une fédération déployée.

Evidence: internal V06 record dated 2026-12-04. Public reproduction, interoperability tests and external user evaluation remain outstanding. / Preuves : dossier interne V06 du 04/12/2026. Reproduction publique, tests d'interopérabilité et évaluation externe restent à mener.
