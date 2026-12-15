# Architecture de K-GUARD

[Retour au README](../README.md)

**Statut · Conception du MVP.** Ce document fixe les frontières et les contrats à vérifier pendant le prototype. Les composants d’exécution restent à implémenter.

## Périmètre

Le MVP compare deux installations npm verrouillées sur une machine Linux de référence. L’opérateur contrôle les entrées et reste propriétaire des rapports. Le réseau sert à préparer les artefacts du registre autorisé. Les scripts d’installation s’exécutent ensuite dans des jobs isolés, sans accès au registre ni aux secrets de l’opérateur.

```mermaid
flowchart TB
    Operator["Opérateur"] --> CLI["CLI et orchestrateur"]
    Registry["Registre npm autorisé"] --> Prep["Préparation des artefacts"]
    CLI --> Prep
    Prep --> Verified["Cache vérifié et manifeste d’entrées"]
    CLI --> Runner["Lanceur et politique de confinement"]
    Verified --> Runner
    subgraph Jobs["Jobs jetables · réseau bloqué"]
        Ref["Installation de référence"]
        Candidate["Installation candidate"]
    end
    Runner --> Ref
    Runner --> Candidate
    Ref -. "Observations noyau" .-> Collector["Collecteur eBPF"]
    Candidate -. "Observations noyau" .-> Collector
    Runner --> Report["Comparaison et rapport local"]
    Collector --> Report
    Report --> Operator
```

Le lanceur produit le résultat des jobs, y compris un refus de lancement ou une interruption. Le collecteur produit les observations et l’état de couverture. Le rapport rapproche ces deux sources par identifiant de job.

## Organisation cible du dépôt

Les chemins du tableau situent le futur code. Les répertoires seront créés à l’arrivée de leur première implémentation vérifiable.

| Chemin | Responsabilité prévue |
| --- | --- |
| `crates/kguard-cli/` | Commandes opérateur, sélection des entrées, préparation et orchestration. |
| `crates/kguard-core/` | Types partagés en espace utilisateur, politique déclarée, résultats et contrat du rapport. |
| `crates/kguard-runner/` | Vérification des capacités, lancement isolé, quotas, arrêt et nettoyage. |
| `crates/kguard-collector/` | Chargement des sondes, collecte en espace utilisateur, attribution et suivi des pertes. |
| `crates/kguard-ebpf/` | Programmes eBPF Rust/Aya et données minimales échangées avec le collecteur. |
| `fixtures/npm/` | Projets npm synthétiques et résultats attendus pour vérifier le parcours dans son ensemble. |
| `docs/` | Architecture, contribution et documentation des décisions d’interface. |

Le contrat entre programmes eBPF et collecteur doit rester plus étroit que le format JSON public. Le lanceur applique la politique de confinement. Le collecteur observe les jobs. La CLI orchestre les deux et compare leurs résultats.

## Cycle de vie d’un job

| Étape | Condition de passage | Donnée utile au rapport |
| --- | --- | --- |
| Préparer | La révision, les manifestes, les lockfiles et les artefacts associés sont identifiés. La préparation évite l’exécution des scripts npm. | Empreintes, provenance et diagnostic de préparation. |
| Vérifier | Les capacités de confinement requises et les quotas sont disponibles. | Protections vérifiées et sources de télémétrie disponibles. |
| Exécuter | Le job reçoit ses entrées en lecture seule et un espace d’écriture borné. Les scripts s’exécutent avec une politique réseau hors ligne. | Identifiant, événements associés, code de sortie ou motif d’arrêt. |
| Nettoyer | Les processus du job sont arrêtés et les ressources temporaires sont libérées ou signalées si le nettoyage échoue. | État de terminaison et de nettoyage. |
| Comparer | Les deux résultats et leur couverture sont disponibles. Une incompatibilité de profil ou un job incomplet est signalé à la comparaison. | Écarts justifiés par leurs observations, limites et références aux deux jobs. |

Le cycle est identique pour les jobs de référence et candidat. La politique, les versions de Node.js et npm, l’image ou l’environnement de base et les limites doivent être identifiables dans le résultat.

## Contrats de sécurité et d’observation

- **Confinement.** Le lanceur vérifie les contrôles avant l’exécution. Si une protection requise manque, le job est refusé. Les descripteurs, sockets et répertoires hôtes sont exclus des entrées sauf autorisation explicite du profil.
- **Privilèges.** Les droits spécifiques au chargement des sondes ou au lancement sont isolés autant que possible. Un éventuel service local expose des opérations bornées, avec vérification de l’identité du client et de la politique demandée.
- **Attribution.** Un événement est rattaché au job d’abord. L’attribution à un paquet npm exige un signal supplémentaire. Une observation incertaine reste marquée comme telle.
- **Saturation.** Le transport d’événements peut perdre des observations. Le rapport conserve la période couverte, les interruptions et les compteurs disponibles. Les contrôles du lanceur restent actifs si le collecteur est dégradé.
- **Données.** La collecte initiale est limitée aux métadonnées nécessaires à la revue, avec expurgation des champs concernés avant l’export. Les sorties du job restent des données non fiables lors du rendu.
- **Portée.** Le profil local repose sur l’intégrité du noyau hôte. Une VM jetable et un hôte durci relèvent d’un profil distinct pour analyser des binaires présumés hostiles.

## Ordre d’implémentation du prototype

1. **Préparer deux révisions npm synthétiques.** Produire un manifeste d’entrées et vérifier les artefacts disponibles hors ligne.
2. **Lancer et nettoyer un job.** Démontrer une exécution normale, un refus de lancement si une protection manque, un arrêt sur quota et un nettoyage complet.
3. **Intégrer la collecte.** Observer d’abord les processus et les tentatives réseau. Ajouter le suivi de couverture et vérifier que la panne du collecteur laisse le confinement actif.
4. **Produire la comparaison.** Présenter une différence observable entre les deux révisions, un refus réseau confirmé et un résultat partiel. Publier le format du rapport une fois ces cas reproductibles.

La distribution de référence, le mécanisme de délégation des cgroups, l’identité de job côté collecteur, l’emplacement de stockage et la politique de rétention doivent être fixés à partir de ce prototype. [Scénarios de validation](../README.md#validation)
