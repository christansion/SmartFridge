# Smart Fridge : plan de recherche

*Version 1.0 (finalisé) · 14 décembre 2026 · Auteurs : Chris Tansion, Philipine Langarel · Statut : finalisé*

Ce plan décrit les études à mener pendant la phase préparatoire du projet Smart Fridge de Homitech, du 4 janvier au 31 mars 2027, pour répondre aux trois questions du comité : besoin utilisateur, sens économique, faisabilité. Il définit pour chaque étude son objectif, sa méthode, son responsable et son livrable attendu, et le relie aux tâches du diagramme de Gantt. Les études sont décrites ici et ne sont pas réalisées à ce stade.

## 1. Objectifs de la recherche

La recherche doit permettre au comité de direction de prendre la décision Go / No Go du 31 mars 2027 en connaissance de cause. Elle sert trois buts :

- Tester chaque hypothèse du document de cadrage (H1 à H6) avec une méthode adaptée.
- Réduire l’incertitude là où elle est la plus coûteuse : besoin réel, prix acceptable, coût de production.
- Produire des preuves traçables, citables dans le dossier de décision.

## 2. Vue d’ensemble des études

| Étude | Question du comité | Hypothèses testées | Tâche du Gantt | Responsable | Livrable attendu |
| --- | --- | --- | --- | --- | --- |
| E1. Étude de marché | Sens économique | H2 | 1.3 · 18 janv. au 12 févr. | Analyste de marché | Note de synthèse avec segments cibles prioritaires |
| E2. Analyse concurrentielle | Sens économique | H2, H3 | 1.5 · 18 janv. au 12 févr. | Analyste de marché | Tableau comparatif et carte de positionnement |
| E3. Entretiens utilisateurs | Besoin utilisateur | H1, H4, H5 | 1.4 · 18 janv. au 19 févr. | Chercheur UX | Synthèse des entretiens et premiers personas |
| E4. Enquête quantitative | Besoin utilisateur, sens économique | H1, H2 | 1.4 · 18 janv. au 19 févr. | Chercheur UX | Rapport chiffré avec fourchette de prix acceptable |
| E5. Faisabilité technique | Faisabilité | H3, H4 | 1.6 · 15 févr. au 12 mars | Responsable technique | Note de faisabilité par fonctionnalité |
| E6. Revue réglementaire | Faisabilité | H5 | 1.6 · 15 févr. au 12 mars | Responsable technique, avec le responsable conformité | Liste d’exigences réglementaires |
| E7. Faisabilité économique | Sens économique | H2, H3 | 1.8 · 22 au 30 mars | Chef de projet | Budget prévisionnel et scénarios |
| E8. Faisabilité opérationnelle | Faisabilité | H6 | 1.7 · 15 au 19 mars | Chef de projet | Plan des ressources et des achats, écarts de compétences |

## 3. Détail des études

### E1. Étude de marché

- **Objectifs :** estimer la taille du marché des appareils électroménagers connectés, identifier les segments (familles, étudiants, seniors, etc.) et les tendances d’adoption.
- **Méthodes :** recherche documentaire (rapports sectoriels, statistiques publiques, presse spécialisée), analyse PESTEL, segmentation.
- **Moyens :** analyste de marché ; agence d’études de marché (contrat R43, délai d’obtention de 2 à 3 semaines).
- **Livrable :** note de synthèse avec les segments prioritaires et les hypothèses de volume.

### E2. Analyse concurrentielle

- **Objectifs :** cartographier les réfrigérateurs connectés existants, leurs fonctionnalités, leurs prix et leurs avis clients.
- **Méthodes :** benchmark de produits, analyse SWOT, lecture d’avis clients.
- **Moyens :** analyste de marché.
- **Livrable :** tableau comparatif et carte de positionnement prix / fonctionnalités.

### E3. Entretiens utilisateurs

- **Objectifs :** comprendre comment les foyers gèrent aujourd’hui leurs courses, leurs stocks et le gaspillage, et ce qu’ils attendent d’un appareil connecté.
- **Méthodes :** entretiens semi-directifs de 30 à 45 minutes, grille d’entretien, analyse thématique, méthode Jobs-to-be-Done.
- **Échantillon :** \[8 à 12\] participants, recrutés dans le panel externe de 30 participants prévu dans la liste des ressources (R44, délai d’obtention de 2 à 3 semaines).
- **Livrable :** synthèse thématique, besoins hiérarchisés et premiers personas.

### E4. Enquête quantitative

- **Objectifs :** mesurer à plus grande échelle l’intérêt pour chaque fonctionnalité candidate et le prix que les foyers seraient prêts à payer.
- **Méthodes :** questionnaire en ligne (logiciel de sondage, R28), questions d’intérêt par fonctionnalité, sensibilité au prix (par exemple la méthode Van Westendorp).
- **Échantillon :** \[à définir avec l’agence d’études de marché selon le budget alloué\]. Les 30 participants du panel sont probablement insuffisants pour des résultats chiffrés : hypothèse à confirmer.
- **Livrable :** rapport chiffré, classement des fonctionnalités, fourchette de prix acceptable.

### E5. Faisabilité technique

- **Objectifs :** confirmer que les fonctionnalités candidates (suivi des stocks, alertes, surveillance à distance) sont réalisables, et que le réfrigérateur reste pleinement fonctionnel hors connexion.
- **Méthodes :** entretiens avec des experts, benchmark de composants et de fournisseurs, revue d’architecture de haut niveau.
- **Moyens :** responsable technique.
- **Livrable :** note de faisabilité par fonctionnalité (réalisable, risquée, hors portée) avec une estimation du coût des composants.

### E6. Revue réglementaire et vie privée

- **Objectifs :** identifier les obligations applicables : protection des données (RGPD), cybersécurité des objets connectés, sécurité électrique, étiquetage énergétique.
- **Méthodes :** analyse des textes applicables, consultation d’un conseil juridique et réglementaire externe (R47, délai d’obtention de 2 semaines), évaluation préliminaire des risques sur les données.
- **Moyens :** responsable technique, responsable conformité.
- **Livrable :** liste d’exigences réglementaires avec leur impact sur la conception et le planning. Les références exactes des textes sont à vérifier au moment de l’étude.

### E7. Faisabilité économique

- **Objectifs :** estimer le coût de revient, le prix cible, la marge et le point mort.
- **Méthodes :** modèle financier simplifié, trois scénarios (prudent, central, ambitieux), analyse de sensibilité sur le prix et le volume.
- **Dépendances :** s’appuie sur E1, E2, E4 et E5.
- **Livrable :** budget prévisionnel et synthèse des scénarios, présentés dans la communication à la direction.

### E8. Faisabilité opérationnelle

- **Objectifs :** évaluer la capacité de Homitech à fabriquer, distribuer et assurer le support d’un produit connecté, et à réunir les compétences nécessaires.
- **Méthodes :** entretiens internes, cartographie des compétences existantes et manquantes, analyse de la liste des ressources et des délais d’obtention.
- **Livrable :** plan des ressources et des achats, écarts de compétences.

## 4. Ordre et dépendances

1. **4 au 15 janvier 2027 :** cadrage (tâches 1.1 et 1.2). Lancer dès cette période la contractualisation de l’agence d’études (R43) et le recrutement du panel (R44), dont le délai d’obtention de 2 à 3 semaines laisse peu de marge avant le démarrage des études le 18 janvier.
2. **18 janvier au 19 février :** E1 et E2 (jusqu’au 12 février) et E3 puis E4 (jusqu’au 19 février) se déroulent en parallèle. Les entretiens précèdent l’enquête, car ils nourrissent le questionnaire.
3. **15 février au 12 mars :** E5 et E6, qui dépendent de E1 et E2. Elles démarrent avant la fin de l’étude utilisateurs : les premiers résultats de E3 doivent être partagés avec le responsable technique dès que possible.
4. **15 au 30 mars :** E8 (dépend de E3, E4 et E5), puis E7 et l’évaluation des risques.
5. **31 mars :** synthèse des résultats, test des hypothèses H1 à H6 et décision Go / No Go.

À valider en priorité : H1 (existence du besoin) et H2 (consentement à payer), car un échec sur l’une de ces deux hypothèses remet en cause tout le projet.

## 5. Critères de validation des hypothèses

| Hypothèse | Seuil de validation proposé | Étude(s) |
| --- | --- | --- |
| H1. Gaspillage et besoin d’aide | \[Part des participants citant le gaspillage comme préoccupation\] | E3, E4 |
| H2. Consentement à payer | \[Prix moyen acceptable supérieur au coût cible plus la marge visée\] | E1, E2, E4, E7 |
| H3. Coût unitaire acceptable | \[Coût de composants inférieur à un plafond à définir\] | E2, E5, E7 |
| H4. Fonctionnement hors ligne | \[Fonctionnalités critiques réalisables en local\] | E3, E5 |
| H5. Vie privée et cybersécurité | \[Aucune exigence bloquante identifiée, ou solution connue\] | E3, E6 |
| H6. Compétences et capacités | \[Écarts comblables par recrutement, formation ou partenariat\] | E8 |

## 6. Moyens prévus

- **Équipe :** analyste de marché (3 mois), chercheur UX (5 mois), responsable technique, responsable conformité (à 50 %), sous la coordination du chef de projet.
- **Prestations et outils :** agence d’études de marché (R43), panel de 30 participants (R44), logiciel de sondage et d’analyse (R28, 2 comptes), conseil juridique et réglementaire (R47).
- **Budget :** le budget prévisionnel de la phase 1 prévoit 15 500 € de prestations externes, à répartir entre ces prestations. Ces montants sont des estimations internes, sans devis vérifié.

## 7. Éthique et protection des données

- Recueillir le consentement éclairé des participants aux entretiens et à l’enquête.
- Anonymiser les données et limiter leur conservation à la durée de l’étude.
- Respecter le RGPD pour toute donnée personnelle collectée.

## 8. Limites et risques de la recherche

- Biais de déclaration : ce que les gens disent vouloir n’est pas ce qu’ils achètent.
- Échantillons réduits : les résultats qualitatifs ne sont pas généralisables.
- Informations de marché payantes ou incomplètes : recourir à des sources publiques et le signaler.
- Évolution rapide du marché : dater chaque source utilisée.
- Délais d’obtention des prestataires : voir le registre des risques (RS10).

## 9. Liens vers les autres documents

- [Document de cadrage](https://claude.ai/artifact/4t8QxWkn8SiNhYQ4gNcRsg)
- [Feuille de route de haut niveau](https://claude.ai/artifact/DhHZra5MCgbcMC1eGVWfZk)
- Diagramme de Gantt
- Liste des ressources et budget prévisionnel
- [Registre des risques](https://claude.ai/artifact/RfT1Zg91NigFyUo3JkqNin)
- [Plan de management de projet](https://claude.ai/artifact/3a1ZD7G8oVhKoTHbzHVE7W)
