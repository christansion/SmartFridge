# Smart Fridge : feuille de route de haut niveau

*Version 0.2 (brouillon) · 15 décembre 2026 · Auteurs : Chris Tansion, Philipine Langarel · Statut : brouillon*

Cette feuille de route décrit les grandes étapes de la phase préparatoire du projet Smart Fridge de Homitech, du 4 janvier au 31 mars 2027, leur ordre et leurs dépendances. Elle se concentre sur ce qu’il faut clarifier et sur ce qu’il faut valider en premier. Les dates proviennent du diagramme de Gantt, qui reste la référence du planning détaillé.

## 1. Vue d’ensemble

La feuille de route compte six étapes, de l’alignement initial à la décision Go / No Go du 31 mars 2027. Elle s’inscrit dans un projet de 15 mois en trois phases (préparation et cadrage, conception et développement, industrialisation et lancement) ; seule la première est détaillée ici.

*Diagram: Six étapes mènent au go/no-go du 31 mars 2027 (feuille de route · 6 étapes, du 4 janvier au 31 mars 2027)*

Les étapes 2 et 3 démarrent ensemble le 18 janvier. L’étape 4 attend les études de marché et de concurrence, et l’étape 5 attend l’étude des utilisateurs et la faisabilité.

## 2. Étapes, ordre et dépendances

| N° | Étape | Ce qu’il faut clarifier | Dépend de | Livrable | Dates et tâches du Gantt |
| --- | --- | --- | --- | --- | --- |
| 1 | Alignement et cadrage | Périmètre, objectifs, parties prenantes, hors périmètre | Aucune | Document de cadrage, cartographie des parties prenantes, communication interne | 4 au 15 janvier 2027 (1.1, 1.2) |
| 2 | Études de marché et de concurrence | Taille et segments du marché, offre concurrente, prix (E1, E2) | Étape 1 | Notes de synthèse, tableau comparatif | 18 janvier au 12 février (1.3, 1.5) |
| 3 | Étude des utilisateurs | Besoins réels, fonctionnalités attendues, consentement à payer (E3, E4) | Étape 1 | Synthèse des entretiens, rapport d’enquête | 18 janvier au 19 février (1.4) |
| 4 | Faisabilité technique et réglementaire | Fonctionnalités réalisables, coût des composants, obligations légales (E5, E6) | Étape 2 | Notes de faisabilité, liste d’exigences réglementaires | 15 février au 12 mars (1.6) |
| 5 | Ressources, budget et risques | Ressources et achats, capacités et compétences, rentabilité, risques (E7, E8) | Étapes 3 et 4 | Liste des ressources, budget prévisionnel, registre des risques, communication à la direction | 15 au 30 mars (1.7, 1.8) |
| 6 | Décision Go / No Go | La preuve du besoin, la viabilité économique et le niveau de risque justifient-ils d’engager les phases 2 et 3 ? | Étape 5 | Décision du comité de direction | 31 mars 2027 (1.9) |

En cas de go, la phase 2 (conception et développement) débute le 1er avril 2027 et dure jusqu’en novembre 2027. La phase 3 (industrialisation et lancement) court de décembre 2027 à mars 2028. Ces phases sont hors périmètre de ce document et sont planifiées dans le diagramme de Gantt.

## 3. Ce qu’il faut valider en premier, et pourquoi

| Priorité | À valider | Pourquoi en premier | Étude |
| --- | --- | --- | --- |
| 1 | Le besoin utilisateur existe (H1) | Sans besoin réel, le reste du projet perd son sens | E3, E4 |
| 2 | Le consentement à payer couvre le coût (H2, H3) | Un prix inacceptable ou un coût trop élevé ferme le dossier économique | E2, E4, E5, E7 |
| 3 | Aucun blocage réglementaire (H5) | Une exigence légale bloquante peut modifier la conception ou interdire des fonctionnalités | E6 |
| 4 | Le fonctionnement hors ligne est assuré (H4) | C’est une condition de sécurité et de confiance, qui contraint l’architecture | E5 |
| 5 | Les compétences et les capacités existent (H6) | Un écart important allonge le planning et augmente le budget | E8 |

Les études qui testent les deux premières priorités démarrent le plus tôt possible, dès le 18 janvier. Une réponse négative à l’une d’elles permet d’arrêter ou de réorienter le projet avant d’avoir dépensé le reste du budget.

Point d’attention : la faisabilité technique (étape 4) démarre le 15 février, avant la fin de l’étude des utilisateurs (19 février). Les premiers résultats de l’étape 3 doivent donc être partagés avec le responsable technique dès que possible.

## 4. Point de décision

| Point de décision | Après l’étape | Question posée | Issue possible |
| --- | --- | --- | --- |
| Go / No Go, 31 mars 2027 | 5 | Le besoin, la rentabilité et les risques justifient-ils d’engager les phases 2 et 3 ? | Go, go conditionnel, no-go |

Le comité de direction décide. Le budget et les risques lui sont présentés dans la communication à la direction, qui demande l’approbation de principe de l’enveloppe prévisionnelle et l’autorisation d’engager la phase préparatoire.

## 5. Hypothèses de planification

- Équipe de la phase 1 : chef de projet, analyste de marché, chercheur UX, responsable technique, avec l’appui du responsable conformité.
- Le contrat de l’agence d’études (R43) et le panel de participants (R44) ont un délai d’obtention de 2 à 3 semaines : les démarches doivent commencer dès le 4 janvier pour que les études démarrent le 18 janvier.
- Accès aux interlocuteurs internes (R&D, juridique, fabrication) pendant l’étape 4.
- Toute évolution de ces hypothèses entraîne la mise à jour du diagramme de Gantt et du journal des modifications.

## 6. Liens vers les autres documents

- Document de cadrage : \[lien\]
- Plan de recherche : \[lien\]
- Diagramme de Gantt : \[lien\]
- Registre des risques : \[lien\]
