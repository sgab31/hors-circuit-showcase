# Hors-Circuit — qualifier avant de rapprocher

**Version publique adaptée de la note « données, collecte, exploitation et socle », 4 décembre 2026.**

## Corpus de départ

Le lot importé comportait 744 entités lexicalement distinctes issues de 22 sources et 21 domaines. Les catégories de qualification rapportées étaient :

| Statut | Nombre |
|---|---:|
| Source propre consultée | 9 |
| Documenté par un réseau | 92 |
| Repéré dans un annuaire | 301 |
| Piste à vérifier | 342 |
| Total | 744 |

Ces niveaux de provenance ne sont pas des validations individuelles. Un rôle potentiel est une hypothèse, pas une offre réelle. Après import, l'instantané V06 comptait 782 fragments représentant 759 acteurs selon l'importateur. Il ne s'agit ni d'utilisateurs ni de partenaires.

## Chaîne logique cible

```mermaid
flowchart LR
  C[Collecte] --> Q[Qualification et provenance]
  Q --> S[Corpus exporté]
  S --> E[Exploitation déterministe]
  E --> R[Exploration et rapprochements]
  R --> H[Décision humaine]
```

La collecte et l'exploitation ont des responsabilités distinctes. L'import ne démontre pas l'automatisation de la collecte en production. Conserver les preuves, l'historique et les identifiants ; éviter les enrichissements destructifs et les fusions sur le seul nom.

## Contrôles à conduire

1. Vérifier les sources propres, l'actualité, la localisation, les licences et les homonymes sur un échantillon stratifié.
2. Distinguer indice, initiative documentée, besoin exprimé et offre confirmée.
3. Mesurer les faux rapprochements et la compréhension par les utilisateurs.
4. Ne pas déduire affiliation, disponibilité, consentement ou accord de coopération.
5. Qualifier les droits des gisements avant toute diffusion de données.

## Socle réutilisable

Mutualiser collecte, recherche, classification, qualification, déduplication et rapprochements lorsque les contrats et tests le permettent. Les services communs restent facultatifs. Les échanges entre réseaux indépendants et la publication volontaire constituent des perspectives, non des fonctionnalités livrées.

Source : note interne de clôture V06 du 04/12/2026 ; version publique sans corpus brut, noms individuels, chemins d'exploitation ni données de production.

## Architecture fonctionnelle et parcours

Le prototype sépare le corpus importé, le service d'exploitation et l'interface. Le service Python lit un instantané JSON ; l'interface permet la recherche, les filtres et l'exploration. Les rapprochements sont des propositions à examiner, non des décisions automatiques.

```mermaid
flowchart LR
  S[Sources] -. collecte cible .-> C[Corpus qualifié]
  C --> I[Instantané importé]
  I --> E[Service exploitation]
  E --> U[Recherche et exploration]
  U --> H[Examen humain]
  E -. option expérimentale .-> M[Modèle local]
```

Exemple fictif : une association recherche un lieu et une compétence de réparation. Le système peut faire émerger des pistes complémentaires, puis présenter les éléments de provenance. La disponibilité effective et le consentement doivent être confirmés hors du rapprochement.

Le dossier de recette rapporte des vérifications métier, API et navigateur sur un environnement de laboratoire. Les parcours sur corpus réel, la qualité des rapprochements et la collaboration persistante restent à évaluer. L'IA locale est facultative ; aucun appel à un modèle réel n'est attesté dans la note de clôture.

**Sources complémentaires :** état technique V06, 4 décembre 2026 ; [architecture publique](../ARCHITECTURE.md) ; [contrat d'échange proposé](https://github.com/sgab31/open-interoperability/blob/main/research/contrat-echange-sga.md).
