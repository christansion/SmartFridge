# Smart Fridge : registre des risques

*Version 0.2 (brouillon) · 17 décembre 2026 · Auteurs : Chris Tansion, Philipine Langarel · Statut : brouillon*

Ce registre recense les principaux risques qui menacent la réussite du projet Smart Fridge de Homitech, avec leur probabilité, leur impact, une stratégie d’atténuation et les documents à mettre à jour si le risque se réalise. Il privilégie la pertinence à l’exhaustivité et sera révisé à chaque nouvelle information. Les identifiants RS1 à RS10 évitent toute confusion avec les ressources (R01 à R63) et les études du plan de recherche (E1 à E8).

## 1. Échelles d’évaluation

La criticité est le produit de la probabilité par l’impact.

| Score | Probabilité | Impact |
| --- | --- | --- |
| 1 | Très improbable | Négligeable |
| 2 | Peu probable | Faible, absorbé par le planning |
| 3 | Possible | Modéré, retard ou surcoût limité |
| 4 | Probable | Fort, remise en cause d’un livrable |
| 5 | Quasi certain | Critique, remise en cause du projet |

Criticité de 15 à 25 : critique, traitement prioritaire. De 8 à 14 : modérée, suivi régulier. De 1 à 7 : faible, surveillance.

## 2. Registre

| ID | Risque | Probabilité | Impact | Criticité | Stratégie d’atténuation | Responsable | Documents à mettre à jour |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RS1 | Adoption insuffisante du produit par les consommateurs | 3 | 5 | 15 | Tester H1 en priorité (étude des utilisateurs, 18 janvier au 19 février 2027), fixer un critère d’arrêt clair avant le Go / No Go du 31 mars 2027 | Chercheur UX | Feuille de route, plan de recherche, communication à la direction |
| RS2 | Le consentement à payer est inférieur au prix nécessaire, ou la concurrence fait baisser les prix | 3 | 4 | 12 | Étude de prix dans l’enquête, analyse concurrentielle, scénarios financiers prudents, option d’une gamme à fonctionnalités réduites | Analyste de marché | Budget prévisionnel, plan de recherche |
| RS3 | Le coût unitaire des composants est trop élevé pour le prix cible | 3 | 4 | 12 | Benchmark de composants et de fournisseurs pendant l’étude de faisabilité (15 février au 12 mars), devis demandés avant le Go / No Go, priorité aux fonctionnalités à fort rapport valeur / coût | Responsable technique | Budget prévisionnel, liste des ressources |
| RS4 | Dépassement du budget et des délais | 3 | 4 | 12 | Réserve de 15 % (140 456,40 €), devis fournisseurs pour remplacer les estimations internes, suivi mensuel des écarts entre Gantt et budget, commande anticipée des éléments à long délai (réfrigérateurs de base, écrans tactiles, cartes électroniques : 3 à 4 semaines) | Chef de projet | Budget prévisionnel, Gantt |
| RS5 | Difficultés techniques liées à l’intégration des composants (capteurs, caméras, connectivité, logiciel embarqué) | 3 | 4 | 12 | Cinq prototypes pour itérer, période d’intégration dédiée (30 août au 30 septembre 2027), tests d’intégration en continu, formation technique IoT | Responsable technique | Gantt, liste des ressources, budget prévisionnel |
| RS6 | Vulnérabilités informatiques d’un objet connecté équipé de caméras et collectant des données personnelles | 3 | 5 | 15 | Exigences de cybersécurité dès les spécifications (avril 2027), ingénieur cybersécurité mobilisé à 50 % pendant le développement, audit externe avant le lancement, procédure de mises à jour de sécurité | Responsable technique | Gantt, profils et compétences, budget prévisionnel |
| RS7 | Contraintes réglementaires et industrielles : certification et capacité du partenaire industriel. Le délai d’obtention du laboratoire (4 à 8 semaines) est proche de la durée prévue pour la certification (1er décembre au 31 janvier) | 3 | 4 | 12 | Revue réglementaire dès la phase préparatoire, conseil juridique externe, contractualisation anticipée du laboratoire de certification et du partenaire industriel (délai de 6 à 8 semaines) | Responsable conformité | Gantt, budget prévisionnel, liste des ressources |
| RS8 | Indisponibilité de profils clés pendant les phases de pointe (jusqu’à 17 personnes mobilisées) | 3 | 3 | 9 | Documenter les décisions, prévoir des suppléants, former les équipes (IoT, cybersécurité), recourir à des prestataires externes | Chef de projet | Profils et compétences, Gantt, budget prévisionnel |
| RS9 | Dérive du périmètre : trop de fonctionnalités candidates retenues | 4 | 3 | 12 | Priorisation des fonctionnalités, périmètre figé au Go / No Go, gestion formelle des demandes de changement | Responsable produit | Document de cadrage, Gantt, budget prévisionnel |
| RS10 | Retard de contractualisation de l’agence d’études et de recrutement du panel (délai d’obtention de 2 à 3 semaines pour des études qui démarrent le 18 janvier) | 3 | 3 | 9 | Lancer les démarches dès le 4 janvier, prévoir des canaux de recrutement de secours, ajuster la taille de l’échantillon | Chercheur UX | Plan de recherche, Gantt |

## 3. Risques les plus critiques

Deux risques atteignent le seuil critique : RS1 (adoption) et RS6 (vulnérabilités), de criticité 15. Six risques sont modérés mais proches du seuil, avec une criticité de 12 : RS2, RS3, RS4, RS5, RS7 et RS9. Ils touchent directement le budget et le planning et sont suivis en priorité avec RS1 et RS6.

Les cinq risques présentés au comité de direction (adoption, dépassement du budget et des délais, intégration technique, vulnérabilités informatiques, contraintes réglementaires et industrielles) correspondent à RS1, RS4, RS5, RS6 et RS7.

## 4. Suivi et révision

- Révision du registre à chaque jalon du Gantt et au minimum toutes les \[deux semaines\].
- Tout nouveau risque est ajouté avec un identifiant, une évaluation et un responsable.
- Si un risque modifie le planning, le budget, les ressources ou les compétences, les documents concernés sont mis à jour dans le même lot de modifications, et le changement est noté dans le journal des modifications.

## 5. Liens vers les autres documents

- Document de cadrage : \[lien\]
- Plan de recherche : \[lien\]
- Feuille de route : \[lien\]
- Diagramme de Gantt, liste des ressources et budget prévisionnel : \[lien\]
- Profils et compétences : \[lien\]
