## Wissam Abdelwahed

I am a final-year engineering student at ESIGELEC, specialising in artificial intelligence, and I would like to continue with a PhD. What draws me to research is the mathematics behind learning methods, and the question of how models can make use of what we already know about a system — its physics, its structure, the uncertainty in our observations — rather than relying on data alone.

### Research interests

- **World models and representation learning** — learning representations of a system's state and of how it evolves, and what it would take for such models to generalise beyond the conditions they were trained on.
- **Scientific and physics-informed machine learning** — combining differential equations and physical knowledge with learning from data: physics-informed networks, inverse problems, hybrid models.
- **Probabilistic and Bayesian machine learning** — representing and quantifying predictive uncertainty: Bayesian inference, Gaussian processes and deep GPs, and how these methods behave when the model is misspecified.

These are directions I want to work on, rather than areas I claim to master. Underlying all three is an interest in the theory of learning — probability, statistics and optimisation — and in causal questions: understanding why a model works, not only how well.

### Research

**[Reconstruction base and observation regime confound performance attribution in neural flood forecasting](https://github.com/wissamsama/floodcast-attribution)**
W. Abdelwahed, K. Khodjerane, K. Alsaih, J. Ah-Pine, M. H. F. Md Fauadi — submitted.

Neural flood forecasters are often compared without separating what actually changes between them: the prediction target, the observations, the training objective or the inference procedure. This study tries to disentangle these factors. It compares a diffusion forecaster with a deterministic counterpart of the same architecture, uses the same sparse sensor masks for every model, and runs two pre-registered factorial experiments with dense and 95%-missing observations. The repository rebuilds every table and figure from versioned data, and 122 automated checks recompute each number reported in the paper.

**[The abelian sandpile model](https://github.com/wissamsama/abelian-sandpile)**
M1 research project (TER), Applied Mathematics and Modelling, Université de Rouen Normandie, 2024–2025, supervised by J.-B. Bardet.

A study of the simplest model of self-organized criticality, following F. Redig's lecture notes: recurrent configurations and the burning algorithm, their bijection with spanning trees, the sandpile group and the stationary measure of the dynamics. The repository adds a small simulation that checks these results numerically, such as the number of recurrent configurations equal to det Δ, and draws the identity element of the sandpile group.

### Applied work

**[ARGOS](https://github.com/wissamsama/hackathon-hutchinson)** — a prototype built with a team during the ESIGELEC × Hutchinson hackathon: computer vision for part quality, workstation layout and protective equipment, with an MLOps layer for datasets, training and model tracking.

**[Delivery consolidation](https://github.com/wissamsama/delivery-consolidation)** — a team project at ESIGELEC: planning supplier-to-plant deliveries so that loads fit into fewer trucks. I wrote the planning engine: an exact shortest path in a directed acyclic graph of departure days for each supplier–plant couple, then an integer linear programme that spreads deliveries over the week for each plant.

**[Mur'AI](https://github.com/wissamsama/murai-ai-governance)** — a team project: a registry of the AI applications used in a company, with a rule engine that builds a compliance assessment (responsible AI, GDPR) from each application's context, and monthly cost tracking. I worked in particular on the FinOps report and its carbon-footprint estimate.

**[TravelAgent.ai](https://github.com/wissamsama/travelagent-multi-agent)** — a team project: a multi-agent travel planner built with Google ADK and Gemini, where a supervisor agent routes each request to flight, hotel and activity agents grounded in their databases. I built the supervisor and its integration of the specialist agents, a ReAct variant, the user-preference handling and the interface.

### Links

[ORCID 0009-0004-5171-5708](https://orcid.org/0009-0004-5171-5708) · [LinkedIn](https://www.linkedin.com/in/wissam-abdelwahed/)

<sub>Python · PyTorch · scikit-learn · MLflow · Git · Docker · LaTeX</sub>

<details>
<summary>🇫🇷 Version française</summary>

## Wissam Abdelwahed

Je suis en dernière année d'école d'ingénieur à l'ESIGELEC, spécialisé en intelligence artificielle, et je souhaite poursuivre en doctorat. Ce qui m'attire dans la recherche, ce sont les mathématiques derrière les méthodes d'apprentissage, et la question de savoir comment un modèle peut tirer parti de ce que l'on sait déjà d'un système (sa physique, sa structure, l'incertitude de nos observations) plutôt que de s'appuyer uniquement sur les données.

### Centres d'intérêt scientifiques

- **World models et apprentissage de représentations** : apprendre des représentations de l'état d'un système et de son évolution, et comprendre ce qu'il faudrait à ces modèles pour généraliser au-delà des conditions d'entraînement.
- **Machine learning scientifique et guidé par la physique** : associer équations différentielles et connaissances physiques à l'apprentissage à partir des données : réseaux informés par la physique, problèmes inverses, modèles hybrides.
- **Machine learning probabiliste et bayésien** : représenter et quantifier l'incertitude des prédictions : inférence bayésienne, processus gaussiens et deep GP, et comportement de ces méthodes lorsque le modèle est mal spécifié.

Ce sont des directions sur lesquelles je souhaite travailler, pas des domaines que je prétends maîtriser. Elles ont en commun un intérêt pour la théorie de l'apprentissage (probabilités, statistiques, optimisation) et pour les questions causales : comprendre pourquoi un modèle fonctionne, pas seulement à quel point.

### Recherche

**[Reconstruction base and observation regime confound performance attribution in neural flood forecasting](https://github.com/wissamsama/floodcast-attribution)**, article soumis.

Les prévisionnistes neuronaux d'inondations sont souvent comparés sans distinguer ce qui change réellement entre eux : la cible prédite, les observations, l'objectif d'entraînement ou la procédure d'inférence. Cette étude cherche à démêler ces facteurs. Elle compare un modèle de diffusion à un modèle déterministe de même architecture, utilise les mêmes masques de capteurs pour tous les modèles et repose sur deux expériences factorielles pré-enregistrées, avec des observations denses et 95 % manquantes. Le dépôt reconstruit chaque tableau et chaque figure à partir de données versionnées, et 122 vérifications automatiques recalculent chaque chiffre publié dans l'article.

**[Le modèle du tas de sable abélien](https://github.com/wissamsama/abelian-sandpile)**
Projet de recherche de M1 (TER), Mathématiques Appliquées et Modélisation, Université de Rouen Normandie, 2024-2025, encadré par J.-B. Bardet.

Étude du modèle le plus simple de criticalité auto-organisée, en suivant les notes de cours de F. Redig : configurations récurrentes et algorithme de brûlage, bijection avec les arbres couvrants, groupe du tas de sable et mesure stationnaire de la dynamique. Le dépôt ajoute une petite simulation qui vérifie numériquement ces résultats, par exemple que le nombre de configurations récurrentes vaut det Δ, et trace l'élément neutre du groupe du tas de sable.

### Travaux appliqués

**[ARGOS](https://github.com/wissamsama/hackathon-hutchinson)** : prototype réalisé en équipe lors du hackathon ESIGELEC × Hutchinson. Vision par ordinateur pour la qualité des pièces, l'organisation du poste et les équipements de protection, avec une couche MLOps pour les jeux de données, les entraînements et le suivi des modèles.

**[Delivery consolidation](https://github.com/wissamsama/delivery-consolidation)** : projet d'équipe à l'ESIGELEC pour planifier les livraisons fournisseurs vers usines afin de remplir moins de camions. J'ai écrit le moteur de planification : un plus court chemin exact dans un graphe orienté acyclique des jours de départ, pour chaque couple fournisseur–usine, puis un programme linéaire en nombres entiers qui répartit les livraisons sur la semaine pour chaque usine.

**[Mur'AI](https://github.com/wissamsama/murai-ai-governance)** : projet d'équipe. Un registre des applications d'IA d'une entreprise, avec un moteur de règles qui construit l'évaluation de conformité (IA responsable, RGPD) à partir du contexte de chaque application, et un suivi mensuel des coûts. J'ai notamment travaillé sur le rapport FinOps et son estimation de l'empreinte carbone.

**[TravelAgent.ai](https://github.com/wissamsama/travelagent-multi-agent)** : projet d'équipe. Un planificateur de voyages multi-agents (Google ADK, Gemini) : un agent superviseur confie chaque demande à des agents vols, hôtels et activités qui s'appuient sur leurs bases de données. J'ai réalisé le superviseur et l'intégration des agents spécialisés, une variante ReAct, la gestion des préférences utilisateur et l'interface.

</details>
