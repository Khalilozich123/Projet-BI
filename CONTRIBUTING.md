# Contributing

[Français](#français)

## Workflow

1. Update `main`, then create a branch: `feature/…`, `fix/…` or `docs/…`.
2. Work in `powerbi/Sales_Analytics.pbip`, save, and close Power BI before committing.
3. Review the changed files with `git diff --stat` and commit only what belongs to your change.
4. Open a pull request and have a teammate open the report before merging.

## Rules

- **Use the same Power BI Desktop version across the team.** A newer version can write properties that an older one refuses to open.
- **Avoid working on the same page at the same time**: conflicts in visual files are hard to resolve.
- **Leave `localSettings.json` out of commits.** It is specific to each computer and is ignored by Git.
- **Keep `cache.abf` in the repository.** It lets anyone open the report with its data. If it conflicts, keep either version and refresh.
- **Never edit `data/raw/`.** Transformations belong in Power Query.
- **Update the documentation in both languages** when you add or change a column or a measure.

---

## Français

### Méthode de travail

1. Mettre à jour `main`, puis créer une branche : `feature/…`, `fix/…` ou `docs/…`.
2. Travailler dans `powerbi/Sales_Analytics.pbip`, enregistrer, puis fermer Power BI avant de faire un commit.
3. Relire les fichiers modifiés avec `git diff --stat` et n'inclure que ce qui concerne la modification.
4. Ouvrir une pull request et demander à un membre de l'équipe d'ouvrir le rapport avant la fusion.

### Règles

- **Utiliser la même version de Power BI Desktop dans toute l'équipe.** Une version récente peut écrire des propriétés qu'une version plus ancienne refuse d'ouvrir.
- **Éviter de travailler à plusieurs sur la même page** : les conflits dans les fichiers de visuels sont difficiles à résoudre.
- **Ne pas inclure `localSettings.json` dans les commits.** Il est propre à chaque poste et ignoré par Git.
- **Garder `cache.abf` dans le dépôt.** Il permet à chacun d'ouvrir le rapport avec ses données. En cas de conflit, garder l'une des deux versions et actualiser.
- **Ne jamais modifier `data/raw/`.** Les transformations se font dans Power Query.
- **Mettre à jour la documentation dans les deux langues** pour toute colonne ou mesure ajoutée ou modifiée.
