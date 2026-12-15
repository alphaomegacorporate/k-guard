# K-GUARD

**Auditer le comportement d’une mise à jour de dépendances avant de l’intégrer.**

K-GUARD est un projet d’audit dynamique et de confinement sur Linux destiné aux mainteneurs de logiciels libres et aux petites équipes. Le premier parcours compare deux installations npm dans des environnements jetables. Il met en évidence ce qui change, ce que la politique de confinement a refusé et les opérations que la collecte n’a pas couvertes.

## Coming soon · Premier prototype

**État actuel · En conception.** La documentation d’architecture et la feuille de route sont disponibles. Le premier prototype exécutable reste à construire. Les versions installables et les dates de sortie seront annoncées dans les [releases GitHub](https://github.com/alphaomegacorporate/k-guard/releases).

| Jalon | État | Résultat attendu |
| --- | --- | --- |
| Conception | Documentée | Périmètre npm, frontières de confiance et parcours d’audit décrits. |
| Prototype npm | À venir | Deux installations isolées, comparées dans un rapport local. |
| Alpha | Planifiée | Installation reproductible, profils Linux testés et export JSON versionné. |
| Pilote | Planifié | Audits de mises à jour réelles par de petites équipes. |
| V1 | Planifiée | CLI, format de rapport et procédures de maintenance stabilisés. |

```mermaid
flowchart LR
    Design["Conception · documentée"] --> Prototype["Prototype npm · prochain jalon"]
    Prototype --> Alpha["Alpha · planifiée"]
    Alpha --> Pilot["Pilote · planifié"]
    Pilot --> V1["V1 · planifiée"]
```

[Architecture du MVP](docs/architecture.md) · [Suivi des travaux](https://github.com/alphaomegacorporate/k-guard/milestones) · [Contribuer](docs/contributing.md)

## Sommaire

- [Pourquoi K-GUARD](#pourquoi-k-guard)
- [MVP](#mvp)
- [Déroulement d’un audit](#déroulement-dun-audit)
- [Rapport et comparaison](#rapport-et-comparaison)
- [Architecture](#architecture)
- [Modèle de menace](#modèle-de-menace)
- [Données et confidentialité](#données-et-confidentialité)
- [Compatibilité et installation](#compatibilité-et-installation)
- [Validation](#validation)
- [Vision complète](#vision-complète)
- [Feuille de route](#feuille-de-route)
- [Contribution et maintenance](#contribution-et-maintenance)
- [Licence](#licence)

## Pourquoi K-GUARD

Un lockfile permet de connaître les versions résolues. Lorsqu’une mise à jour arrive, le mainteneur peut aussi avoir besoin de savoir ce que l’installation exécute sur Linux. Un script peut lancer un compilateur, écrire une configuration ou demander le téléchargement d’un binaire. Ces comportements n’ont pas tous les mêmes conséquences pour l’équipe qui intègre le changement.

K-GUARD vise trois résultats.

1. **Exécuter l’installation sous une politique explicite.** Le système définit les fichiers, le réseau et les ressources accessibles avant le démarrage du job.
2. **Rendre les écarts lisibles.** Le rapport permet de demander pourquoi un processus, un accès ou une tentative réseau apparaît avec la version candidate.
3. **Partager un audit que l’on peut relire et reproduire.** Le rapport documente les entrées, les paramètres et la couverture. Les jeux d’essai et les méthodes de validation doivent pouvoir être repris par d’autres équipes.

Les scanners de dépendances répondent aux questions de version et de vulnérabilités connues. Des outils comme Falco et Tetragon fournissent des capacités d’observation et de sécurité runtime. La contribution visée par K-GUARD est un parcours reproductible qui associe confinement, comparaison d’installations et rapport portable. [Falco](https://falco.org/) · [Tetragon](https://tetragon.io/docs/overview/)

## MVP

| Dimension | Première version envisagée |
| --- | --- |
| Public | Mainteneurs de projets Node.js et petites équipes capables de lancer un audit sur Linux. |
| Interface | CLI locale, rapport pour la revue humaine et export JSON versionné. |
| Entrées | Deux révisions d’un projet npm, leurs manifestes et lockfiles, un registre pris en charge et un profil d’exécution identifié. |
| Travail exécuté | Installation offline avec scripts npm activés dans le job. Les téléchargements nécessaires sont préparés en amont. |
| Confinement | Système de fichiers réduit, espace de travail jetable, aucun secret du poste exposé au job, sortie réseau interdite et limites de ressources. |
| Observation | Exécutions de processus, tentatives de connexion et accès fichier ciblés, avec indication de la couverture et des pertes mesurables. |
| Déploiement | Un opérateur, une machine Linux x86-64 de référence et des audits stockés localement. |

Les dépendances Git, les registres privés, les sources locales hors projet et les topologies de workspace qui ne figurent pas dans la matrice publiée doivent être signalés à la préparation. Une suite de tests du projet ou une application longuement exécutée nécessite un profil distinct.

## Déroulement d’un audit

1. **Définir la référence et la candidate.** Identifier les deux révisions ainsi que les manifestes et lockfiles qui les accompagnent. Enregistrer leurs empreintes avant l’exécution.
2. **Préparer les entrées.** Récupérer les artefacts du registre autorisé, vérifier leur intégrité selon les informations disponibles et alimenter un cache destiné à l’audit. Les scripts d’installation restent désactivés pendant cette préparation. Un artefact manquant doit produire un diagnostic de préparation.
3. **Vérifier l’environnement.** Contrôler les capacités nécessaires au profil demandé, l’activation effective des protections et l’état du collecteur. Refuser de lancer un job si une protection requise manque. Signaler séparément les sources d’événements indisponibles.
4. **Lancer deux jobs séparés.** Exécuter l’installation de référence puis la candidate dans des espaces distincts, avec les mêmes versions de Node.js et npm, le même environnement Linux et les mêmes limites. Garder les entrées immuables et fournir à chaque job sa propre zone inscriptible.
5. **Clore les exécutions.** Recueillir le code de sortie, le motif de fin et l’état des sources d’événements. À la fin, sur interruption ou sur dépassement du délai, arrêter les processus du job, vérifier leur terminaison et supprimer l’espace temporaire selon la politique de conservation.
6. **Comparer et exporter.** Montrer les comportements ajoutés, retirés ou modifiés, puis permettre de remonter à l’exécution qui les a produits.

### Exemple de lecture

| Résultat dans la candidate | Interprétation |
| --- | --- |
| Un compilateur apparaît parmi les processus observés. | La mise à jour a introduit une compilation dans les conditions de l’audit. Le mainteneur peut vérifier si elle était attendue. |
| Une opération réseau est refusée et l’installation échoue. | La politique hors ligne a pu empêcher une étape dont dépendait l’installation. Les phases suivantes restent inobservées si le script s’arrête. |
| Un accès à un fichier est attribué au job, avec une origine npm incertaine. | Le rapport permet de remonter au processus. L’attribution au paquet reste indéterminée. |
| Un écart apparaît pendant une période avec perte d’événements. | La candidate a produit un signal visible, mais l’absence d’événement correspondant dans la référence ne permet pas de conclure qu’il est nouveau. |

## Rapport et comparaison

Le rapport doit rester compréhensible indépendamment de la CLI. Sa première version contiendra les informations suivantes.

| Groupe | Données prévues |
| --- | --- |
| Identité de l’audit | Version du schéma et de K-GUARD, identifiants de l’audit et des jobs, heures et durées d’exécution. |
| Entrées | Révisions, empreintes des manifestes, lockfiles et artefacts, provenance disponible et profil de préparation. |
| Environnement | Versions Linux, Node.js et npm, architecture, profil de confinement demandé et protections effectivement actives. |
| Exécution | Résultat de chaque job, code de sortie, étape atteinte, dépassement de quota éventuel et état du nettoyage. |
| Couverture | Sources actives ou indisponibles, période observée, compteurs de pertes lorsque disponibles et interruptions de collecte. |
| Observations | Événement, cible expurgée, processus ou job concerné, résultat connu et niveau d’attribution. |
| Écarts | Comportements ajoutés, retirés, modifiés ou indéterminés, avec un lien vers les observations correspondantes. |

Un résultat d’exécution et une qualité de collecte sont deux informations indépendantes. Une installation réussie peut donner un rapport partiel. Un job refusé avant son lancement ne contient aucune observation d’installation. Un appel système vu à son entrée constitue une tentative. Un résultat de retour ou une décision observée au point de contrôle permet de préciser l’issue quand la source le fournit.

Pour la comparaison, les identifiants éphémères comme les PID et les chemins temporaires seront normalisés en conservant la provenance des observations. Les répétitions éventuelles doivent distinguer les écarts reproductibles des comportements variables. Les runs effectués sous des profils ou des versions d’environnement incompatibles doivent être marqués comme tels. Chaque audit ne couvre que le comportement exercé par les entrées, la politique et la durée déclarées.

## Architecture

La [spécification d’architecture](docs/architecture.md) décrit le flux de données, le cycle de vie d’un job, les responsabilités des composants et l’ordre de mise en œuvre.

| Composant | Rôle et frontière |
| --- | --- |
| CLI et orchestrateur | Valider les entrées, préparer l’audit, demander des jobs selon des profils définis et produire les rapports. |
| Préparateur d’artefacts | Accéder au registre autorisé, vérifier les entrées et transmettre uniquement les éléments nécessaires au job. Le réseau de préparation est séparé du réseau du job. |
| Lanceur | Mettre en place les protections, démarrer puis superviser le job. La conception envisage Bubblewrap, des namespaces Linux, une politique seccomp, Landlock et des limites via cgroups v2. |
| Environnement jetable | Fournir les entrées en lecture seule et une zone inscriptible bornée. Retirer de la vue du job le répertoire personnel du poste, les identifiants et les interfaces de contrôle. |
| Collecteur eBPF | Avec Rust et Aya, observer des familles d’opérations d’exécution, d’accès fichier et de connexion, y compris les chemins pertinents autour de `execve`, `openat` et `connect`. La couverture exacte sera publiée avec les profils testés. |
| Transport d’événements | Drainer le ring buffer noyau vers l’espace utilisateur. Remonter la saturation et les pertes. La durée de vie du rapport relève du stockage utilisateur. |
| Moteur de comparaison | Regrouper les événements par exécution, normaliser les champs utiles et comparer les deux résultats. |
| Frontière de contrôle locale | Si un agent permanent est nécessaire, exposer des opérations limitées via un socket Unix réservé aux utilisateurs autorisés. Séparer les opérations privilégiées du lanceur ou du collecteur des vues et de l’export. |

La politique de confinement doit rester active pendant une interruption du collecteur. Le collecteur doit limiter sa portée aux jobs déclarés. Son arrêt provoque un état de collecte dégradée, même lorsque le travail se termine normalement.

La compatibilité dépend des fonctionnalités réellement disponibles, notamment BTF lorsqu’il est requis, des hooks utilisables, des namespaces autorisés par la distribution, de l’ABI Landlock et des contrôleurs cgroups délégués. Les profils d’audit décriront leurs prérequis et les effets d’une capacité manquante. [Documentation BPF](https://docs.kernel.org/bpf/) · [BPF Ring Buffer](https://docs.kernel.org/6.7/bpf/ringbuf.html) · [Landlock](https://docs.kernel.org/userspace-api/landlock.html) · [cgroups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) · [Bubblewrap](https://github.com/containers/bubblewrap)

## Modèle de menace

Le code d’installation et les contenus qu’il produit sont traités comme non fiables. Dans le profil local, la machine hôte, son noyau, l’opérateur et les services K-GUARD font partie de l’environnement de confiance.

| Risque | Contrôle visé |
| --- | --- |
| Lecture de secrets ou modification du poste | Entrées minimales, environnement de processus filtré, absence de montages du domicile et fermeture des descripteurs non requis. |
| Communications externes | Pas de sortie réseau depuis le job. Exclusion des sockets, agents et interfaces hôtes qui pourraient lui donner un accès indirect. |
| Épuisement des ressources | Limites de CPU, mémoire, nombre de processus, durée, espace de travail et volume de sortie. Arrêt et nettoyage supervisés. |
| Remontée de données hostiles | Validation des entrées et des échanges entre composants, traitement du texte comme donnée et échappement à l’affichage. |
| Surcharge ou perte de télémétrie | Comptage des événements perdus, bornage du stockage et état explicite de collecte partielle. |
| Défaut de configuration de la sandbox | Contrôles avant le lancement et tests de refus effectif sur chaque configuration prise en charge. |
| Compromission du noyau hôte | Le profil local partage ce noyau et dépend de son intégrité. L’analyse de binaires présumés hostiles et les services publics ou multi-utilisateurs exigent une frontière d’isolation distincte. |

L’audit s’applique aux artefacts que l’opérateur est autorisé à exécuter et à examiner. Le corpus public utilisera des programmes de test et des données synthétiques.

## Données et confidentialité

- **Traitement local par défaut.** Les entrées d’audit et les événements restent sur la machine. Un export ou un futur transfert à distance nécessite une action explicite de l’opérateur.
- **Collecte minimale.** Le rapport standard doit éviter les variables d’environnement brutes, le contenu des fichiers, les arguments susceptibles de contenir des secrets et le contenu TLS. Les chemins et métadonnées encore nécessaires feront l’objet de règles d’expurgation.
- **Conservation visible.** L’opérateur doit pouvoir connaître ce qui survit à un job, supprimer les rapports locaux et contrôler le niveau de détail d’un export. La durée de conservation par défaut reste à fixer.
- **Partage contrôlé.** Les rapports et sorties de scripts peuvent contenir des détails sur un projet privé. L’export doit identifier les champs qu’il contient et permettre de relire les données expurgées avant leur partage.

## Compatibilité et installation

La première cible est une distribution Linux x86-64 à sélectionner, avec les fonctionnalités de confinement et de collecte vérifiées sur une machine de référence. Les versions de distribution, de noyau, de Node.js et de npm supportées seront publiées après validation. Les besoins de privilèges du collecteur et la délégation cgroups du lanceur seront documentés séparément.

Le premier guide d’installation devra couvrir les prérequis, la vérification de l’hôte, le lancement de la démonstration hors ligne, la lecture du rapport et la désinstallation. Les commandes et liens de téléchargement seront ajoutés à la première version distribuable.

## Validation

| Scénario | Résultat attendu |
| --- | --- |
| Dépendance compatible avec une installation hors ligne | Le job termine, son résultat est lisible et le rapport décrit la collecte disponible. |
| Nouvelle exécution légitime dans la candidate | Le rapport identifie l’écart et relie le processus à l’exécution qui l’a produit. |
| Tentative d’accès à un secret synthétique | Le job ne peut pas lire le leurre. Le rapport indique ce que la politique et la télémétrie permettent de confirmer. |
| Tentative de connexion sortante | Le job ne peut pas joindre la destination. Une observation de la tentative est affichée si la source correspondante est disponible. |
| Protection requise indisponible | Le job est refusé avant l’exécution et la protection manquante est identifiée. |
| Dépassement d’un quota ou interruption | La cause de fin est visible et le nettoyage des ressources du job peut être vérifié. |
| Surcharge ou arrêt du collecteur | Le confinement reste actif et le rapport signale la couverture dégradée ainsi que les pertes mesurables. |
| Export pour revue | Une autre personne retrouve le contexte, la politique et l’origine des écarts à partir du rapport expurgé. |

Les pilotes mesureront le temps jusqu’au premier rapport, le surcoût d’une installation instrumentée et les pertes sous charge. Ils devront aussi montrer si une autre équipe sait répéter l’audit et expliquer un écart sans l’aide de l’auteur. Les seuils de performance seront fixés après une première mesure sur la machine de référence.

## Vision complète

Ces extensions seront évaluées après la mise à l’épreuve du parcours npm.

| Chantier | Objectif et conditions |
| --- | --- |
| **Écosystèmes supplémentaires et CI** | Étendre le modèle à pip ou Composer lorsque les profils d’installation peuvent être documentés. Permettre à la CI de produire un rapport et de conserver la politique utilisée. |
| **Tableau de bord et labs** | Envisager une interface locale Next.js et TypeScript pour consulter les rapports et la télémétrie. Les parcours envisagés sont l’audit d’un dépôt Git, l’analyse d’un fichier importé, une session terminal Web avec xterm.js et une session de navigation isolée. Toute interface interactive demande sa propre politique d’autorisation et de transfert. |
| **Analyse de fichiers à risque** | Étudier une VM jetable ou une frontière équivalente sur un hôte durci. Vérifier l’isolation des jobs, les quotas et la remise à zéro avant toute mise à disposition partagée. |
| **Navigateur isolé** | Diffuser une session distante via WebRTC ou noVNC. Définir les droits de session, le réseau, le contrôle des téléchargements et du presse-papiers. Mesurer la latence d’interaction sur les réseaux des utilisateurs pilotes. |
| **Worker distant facultatif** | Déléguer explicitement un job à un worker dédié, d’abord mono-organisation. Comparer mTLS, WireGuard et SSH inversé après définition de l’authentification et de l’autorisation. Prévoir une file en espace utilisateur avec des limites de taille et une reprise après coupure. |
| **Détection de secrets avant chiffrement TLS** | Étudier des uprobes sur un client contrôlé, d’abord avec des données synthétiques. Évaluer la couverture et les faux positifs des motifs de secrets et de l’entropie. OpenSSL, BoringSSL et NSS demandent des validations distinctes. Toute prévention exigerait un point de refus synchrone et une validation indépendante de la collecte. |

## Feuille de route

Les périodes sont des cibles de travail à partir du lancement, à ajuster d’après les résultats.

| Horizon | Livrable | Critère de passage |
| --- | --- | --- |
| Semaines 1 à 6 | Démonstration CLI de la comparaison de deux installations npm et premier corpus d’essai. | Les scénarios de référence produisent des résultats compréhensibles, notamment en cas de refus et d’installation interrompue. |
| Mois 2 à 4 | Alpha installable, vérification des prérequis, export JSON versionné et matrice Linux initiale. | Une personne extérieure reproduit l’audit. Les tests de protections, d’interruption et de collecte dégradée sont documentés. |
| Mois 5 à 8 | Pilotes avec deux petites équipes Linux à identifier. Revue de la frontière de privilèges et amélioration du parcours. | Les équipes comprennent les limites des rapports et utilisent le parcours sur leurs propres mises à jour. |
| Mois 9 à 12 | Stabilisation de la CLI, du format de rapport et des procédures de maintenance. Sélection d’une extension. | Le cœur peut être installé, vérifié et maintenu à partir des ressources publiques du projet. |

## Contribution et maintenance

Les contributions partent d’une branche créée depuis `develop`. Elles sont proposées par pull request vers `develop`, avec une approbation requise avant fusion. Les publications passent ensuite de `develop` vers `main`, où seul le mainteneur autorisé peut fusionner. Le [guide de contribution](docs/contributing.md) détaille la procédure et le suivi des jalons.

Les contributions les plus utiles à ce stade sont des cas d’usage concrets de revue de dépendances, des retours sur le modèle de menace, des scénarios de test reproductibles et des retours de compatibilité Linux. Un scénario de test partagé doit employer des artefacts publiables et des secrets synthétiques. Un retour de compatibilité doit préciser les versions de distribution, de noyau, de Node.js et de npm, ainsi que le résultat attendu et celui observé.

Avant la première version publique, le projet devra publier ses modalités de contribution, son canal privé de signalement des vulnérabilités et sa politique de support des versions. Les décisions qui modifient le périmètre du confinement, le niveau de privilèges, la collecte ou le format des rapports devront être documentées et accompagnées d’un moyen de vérification.

## Licence

K-GUARD est publié sous licence [Apache 2.0](LICENSE). Les conditions des dépendances et des jeux d’essai devront être documentées avec leurs sources.
