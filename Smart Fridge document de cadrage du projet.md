# Smart Fridge : document de cadrage du projet

*Version 1.0 (finalisé) · 13 décembre 2026 · Auteurs : Chris Tansion, Philipine Langarel · Statut : finalisé*

Ce document est la référence commune de toutes les parties prenantes pendant la phase de cadrage du projet Smart Fridge de Homitech. Il définit l’espace du problème, les hypothèses initiales, le périmètre, et ce qui est explicitement hors périmètre. Il décrit la démarche à suivre avant tout développement, et non les résultats de cette démarche.

## 1. Contexte et problématique métier

Homitech est un fabricant d’électroménager de taille moyenne. Les réfrigérateurs traditionnels se vendent encore, mais les marges se réduisent, la concurrence est intense et l’innovation a ralenti. Le comité de direction pense qu’un réfrigérateur connecté pourrait diversifier l’offre, renforcer la capacité d’innovation et ouvrir de nouvelles opportunités de croissance.

Avant d’engager plusieurs millions, le comité a besoin de réponses éclairées à trois questions :

- Existe-t-il un véritable besoin utilisateur ?
- Le produit a-t-il un sens économique ?
- Est-il faisable sur les plans technique et opérationnel ?

L’entreprise ne dispose pas non plus d’une démarche claire pour initier un projet de ce type, d’où la nécessité d’une phase de cadrage structurée.

## 2. Objectif de la phase de cadrage

Cette phase vise à réduire l’incertitude, à aligner les parties prenantes et à préparer une décision Go / No Go éclairée avant d’engager du temps, du budget et des ressources significatifs.

Elle ne conçoit, ne construit et ne valide **pas** le produit. Elle définit les conditions dans lesquelles un produit pertinent, faisable et bien structuré pourrait être développé ensuite.

## 3. Questions clés à traiter

| Question du comité | Sous-questions à investiguer |
| --- | --- |
| Existe-t-il un véritable besoin utilisateur ? | Quels foyers valoriseraient un réfrigérateur connecté ? Quels problèmes comptent le plus pour eux (gaspillage alimentaire, courses, sécurité alimentaire, énergie) ? Que font-ils aujourd’hui ? |
| Le produit a-t-il un sens économique ? | Quel prix le marché accepterait-il ? Quelle marge est réaliste ? Quels concurrents existent et comment se positionnent-ils ? Quels sont les coûts et revenus attendus ? |
| Est-il faisable sur les plans technique et opérationnel ? | Les fonctionnalités visées peuvent-elles être réalisées avec les technologies disponibles à un coût unitaire acceptable ? Peut-on fabriquer, distribuer et assurer le support d’un produit connecté ? Quelles réglementations s’appliquent (vie privée, cybersécurité, sécurité électrique) ? |

## 4. Hypothèses initiales

Ce sont des hypothèses à tester, pas des faits. Chacune est liée à une étude du plan de recherche.

| N° | Hypothèse | Pourquoi nous y croyons | Risque si elle est fausse | Comment la tester |
| --- | --- | --- | --- | --- |
| H1 | Les foyers se préoccupent du gaspillage alimentaire et apprécieraient d’être aidés pour le réduire | \[Source ou raisonnement\] | La proposition de valeur centrale s’affaiblit | Recherche utilisateur (entretiens, enquête) |
| H2 | Les clients paieront un supplément pour des fonctions connectées | \[Source ou raisonnement\] | Le modèle économique échoue | Étude de marché, étude de prix |
| H3 | Les composants existants permettent de réaliser les fonctionnalités visées à un coût unitaire acceptable | \[Source ou raisonnement\] | Produit trop cher | Étude de faisabilité technique, benchmark fournisseurs |
| H4 | Le réfrigérateur doit rester pleinement fonctionnel sans internet | Attentes de sécurité et de confiance | Produit inutilisable lors des coupures | Revue des exigences techniques et utilisateurs |
| H5 | Les préoccupations de vie privée et de cybersécurité peuvent être traitées sans bloquer l’adoption | \[Source ou raisonnement\] | Frein réglementaire ou d’adoption | Revue réglementaire, recherche utilisateur |
| H6 | Homitech peut réunir ou se procurer les compétences logicielles, matérielles et de connectivité nécessaires | \[Source ou raisonnement\] | Retards de livraison, coût accru | Planification des ressources et évaluation des compétences |

## 5. Périmètre

**Dans le périmètre du projet que cette phase prépare :** l’évaluation et la structuration du lancement d’un réfrigérateur connecté, de l’exploration initiale à la préparation de la commercialisation. Le projet complet est planifié sur 15 mois, de janvier 2027 à mars 2028, en trois phases : préparation et cadrage, conception et développement, industrialisation et lancement. Il prévoit cinq prototypes et un lot pilote de 100 réfrigérateurs.

**Dans le périmètre de cette phase de cadrage (du 4 janvier au 31 mars 2027) :**

- Cadrer le projet et ses critères de décision
- Définir et mener les recherches (étude de marché, recherche utilisateur, analyse concurrentielle, faisabilité)
- Définir la feuille de route du processus d’idéation et de conception
- Préparer la démarche de gestion de projet, les ressources, le budget et la vision des risques
- Aboutir à la décision Go / No Go du 31 mars 2027

## 6. Hors périmètre

| Élément | Raison |
| --- | --- |
| Conception et prototypage du produit | Cette phase cadre le projet ; la conception relève de la phase 2, après un go |
| Développement logiciel et matériel | Ne démarre qu’après la décision Go / No Go, à partir du 1er avril 2027 |
| Certification et préparation de la production | Relèvent de la phase 3, à partir de décembre 2027 |
| Fabrication du lot pilote et contrats avec le partenaire industriel | Prématuré avant la décision Go / No Go |
| Campagne marketing et lancement commercial | Relèvent de la phase 3, à partir de janvier 2028 |

## 7. Parties prenantes

| Partie prenante | Intérêt | Influence | Attente | Implication |
| --- | --- | --- | --- | --- |
| Comité de direction | Croissance, retour sur investissement | Forte | Recommandation Go / No Go claire et budget justifié | Décideur |
| Chef de projet | Coordination, délais, budget, risques | Forte | Informations fiables pour la décision | Pilote du projet |
| Analyste de marché | Potentiel commercial, concurrence | Moyenne | Périmètre d’étude clair | Contributeur (études de marché et de concurrence) |
| Chercheur UX | Besoins et attentes des utilisateurs | Moyenne | Accès à un échantillon représentatif | Contributeur (étude des utilisateurs) |
| Responsable technique | Faisabilité technique | Forte | Périmètre technique réaliste | Contributeur (faisabilité technique et réglementaire) |
| Responsable produit | Vision et fonctionnalités du produit | Forte | Résultats des études exploitables | Consulté, puis pilote des spécifications en phase 2 |
| Responsable conformité | Exigences légales et de sécurité | Moyenne | Implication précoce | Consulté |
| Fabrication, marketing, commercial, service client | Production, lancement, support | Moyenne | Visibilité sur les contraintes et le calendrier | Informés, interviennent en phase 3 |
| Utilisateurs finaux et distributeurs | Utilité, prix, disponibilité | Moyenne | Un produit qui répond à leurs besoins | Participants à la recherche |

## 8. Contraintes et conditions

- **Budget :** l’enveloppe prévisionnelle du projet est de 1 076 832,40 €, réserve pour imprévus de 15 % incluse. Avant le Go / No Go, seule la phase préparatoire est engagée (139 750,30 € réserve incluse). Ces montants reposent sur des estimations internes, sans devis fournisseur vérifié à ce stade.
- **Délai :** la phase de cadrage dure du 4 janvier au 31 mars 2027, date du Go / No Go. Le projet complet couvre 15 mois, jusqu’en mars 2028.
- **Ressources :** 16 profils et 17 personnes mobilisées à différents niveaux, complétés par des prestataires externes.
- **Réglementation :** protection des données personnelles (RGPD), cybersécurité des objets connectés, normes de sécurité électrique et alimentaire.
- **Organisation :** expérience limitée de l’initialisation structurée de projet.
- **Technique :** le réfrigérateur doit continuer à fonctionner comme un réfrigérateur lorsque la connectivité est coupée.

## 9. Étapes requises et leur logique

| Ordre | Étape | Pourquoi c’est important | Ce qu’elle doit permettre | Outils ou méthodes courants | Gantt |
| --- | --- | --- | --- | --- | --- |
| 1 | Analyse des parties prenantes | Aligne les attentes dès le départ | Une vision partagée de qui décide, qui contribue, qui est concerné | Cartographie des parties prenantes, matrice RACI | 1.2 · 4 au 15 janv. 2027 |
| 2 | Définition du problème, des objectifs et du périmètre | Évite de construire une solution sans problème | Un énoncé de problème clair, des objectifs et un périmètre | Arbre des problèmes, Lean Canvas | 1.1 · 4 au 15 janv. 2027 |
| 3 | Analyse du marché et de la concurrence | Montre où le produit peut gagner | Taille du marché, concurrents, écarts de positionnement | PESTEL, SWOT, benchmark | 1.3 et 1.5 · 18 janv. au 12 févr. |
| 4 | Recherche utilisateur | Confirme que le besoin existe | Besoins, irritants et personas validés | Entretiens, enquêtes, Jobs-to-be-Done | 1.4 · 18 janv. au 19 févr. |
| 5 | Étude de faisabilité technique et réglementaire | Teste si c’est réalisable et conforme | Vision de la faisabilité technique et des obligations légales | Revue d’experts, benchmark fournisseurs, analyse réglementaire | 1.6 · 15 févr. au 12 mars |
| 6 | Planification des ressources, du budget et des risques | Chiffre et sécurise le projet | Ressources et achats planifiés, budget, registre des risques | Liste des ressources, budget prévisionnel, registre des risques | 1.7 et 1.8 · 15 au 30 mars |
| 7 | Décision Go / No Go | Maîtrise l’investissement | Une décision documentée au regard de critères convenus | Liste de critères de décision, comité de direction | 1.9 · 31 mars 2027 |

*Dépendances :* les étapes 1 et 2 viennent en premier, car toutes les suivantes en dépendent. Les étapes 3 et 4 démarrent en parallèle le 18 janvier. L’étape 5 s’appuie sur l’étape 3. L’étape 6 s’appuie sur les étapes 4 et 5. L’étape 7 clôt la phase.

## 10. Critères de décision et gouvernance

- **Décideur :** comité de direction de Homitech.
- **Point de décision :** Go / No Go le 31 mars 2027, à la fin de la phase préparatoire.
- **Demande au comité :** approbation de principe de l’enveloppe prévisionnelle et autorisation d’engager la phase préparatoire. Les investissements de développement et d’industrialisation restent conditionnés aux résultats des études.
- **Critères provisoires :** preuve du besoin utilisateur, modèle économique crédible, risque technique et réglementaire acceptable, et budget dans les limites fixées par le comité.
- **Reporting :** \[fréquence et format des points d’avancement au comité\].

## 11. Liens vers les autres documents

- [Plan de recherche](https://claude.ai/artifact/YXanJumrjC7NLkJBmdnUGT)
- [Feuille de route de haut niveau](https://claude.ai/artifact/DhHZra5MCgbcMC1eGVWfZk)
- Diagramme de Gantt
- Profils et compétences
- Liste des ressources
- Budget prévisionnel
- [Registre des risques](https://claude.ai/artifact/RfT1Zg91NigFyUo3JkqNin)
- [Communication interne](https://claude.ai/artifact/61gEd21r6JDbCSd2wGd3wS) et communication à la direction
- [Plan de management de projet](https://claude.ai/artifact/3a1ZD7G8oVhKoTHbzHVE7W)
