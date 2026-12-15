# Contribuer à K-GUARD

[Retour au README](../README.md) · [Issues](https://github.com/alphaomegacorporate/k-guard/issues) · [Jalons publics](https://github.com/alphaomegacorporate/k-guard/milestones)

## Proposer un changement

1. Choisis un sujet dans les issues ou indique dans la PR le problème que tu veux résoudre.
2. Pars de la dernière version de `develop` et crée une branche par changement, par exemple `feature/npm-job`, `fix/job-cleanup` ou `docs/report-format`.
3. Pousse sur ta branche et ouvre une pull request **vers `develop`**. Si tu contribues depuis un fork, sélectionne toujours `alphaomegacorporate/k-guard:develop` comme branche de base.
4. Décris ce qui a été vérifié. Pour les changements de confinement, de privilèges, de collecte ou de format de rapport, indique le contrôle testé et les limites connues.
5. La fusion dans `develop` exige au moins une approbation. Au moment d’une publication, le mainteneur ouvre ou fusionne une PR de `develop` vers `main`. Les deux branches sont protégées.

Pour une personne ayant accès en écriture au dépôt, voici le parcours typique.

```sh
git fetch origin
git switch --create feature/npm-job origin/develop
# Après modification, vérification et commit
git push --set-upstream origin feature/npm-job
```

## Mettre à jour l’avancement public

- Les [jalons GitHub](https://github.com/alphaomegacorporate/k-guard/milestones) regroupent les issues d’une étape. Une issue doit avoir un résultat attendu et une vérification, puis être clôturée quand son résultat est livré.
- Le tableau d’avancement du README résume les jalons pour les visiteurs. Actualise-le lorsqu’un résultat vérifiable change l’état d’un jalon ou qu’une version devient disponible.
- La barre de progression de GitHub reflète la proportion d’issues clôturées dans un jalon. Le tableau du README reste une synthèse éditoriale. Les phases prévues et les résultats réellement livrés y sont indiqués explicitement.
- La version de référence pour les visiteurs est celle de `main`. Les mises à jour passent par `develop` avant d’être publiées.

Les scénarios publics doivent utiliser des artefacts partageables et des données synthétiques. Les rapports joints aux issues et aux PR doivent être expurgés.
