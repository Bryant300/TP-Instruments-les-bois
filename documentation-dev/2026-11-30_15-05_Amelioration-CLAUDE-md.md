# Amélioration de CLAUDE.md et point de reprise

- **Date** : 2026-11-30 15:05
- **Branche** : main

## Agents intervenus

| Agent | Niveau | Rôle / résultat |
|-------|--------|-----------------|
| session principale | opus | Analyse du dépôt (`/init`), propositions validées par l'utilisateur, modifications, rédaction de la fiche |

**Échecs et reprises** : aucun

## Fichier(s) modifié(s)

- `CLAUDE.md` — modifié
- `.claude/MEMORY.md` — modifié
- `documentation-dev/2026-11-30_15-05_Amelioration-CLAUDE-md.md` — créé

## Résumé des changements

- §2.1 : ajout de la règle WSL (projet dans `/home/...`, jamais dans `/mnt/c/...`).
- §2.2 : « AssetMapper + ImportMap », aligné sur le `README.md` et le cahier des charges.
- §9 : ajout des documents déjà rédigés, `PLAN.md` et le cahier des charges.
- `.claude/MEMORY.md` : « Point de reprise » rempli (il était vide).

## Raison

`/init` a montré que `CLAUDE.md` ne mentionnait ni la feuille de route ni le périmètre, et que le « Point de reprise » vide privait une nouvelle session de tout repère sur l'état du dépôt.

## Vérification

Sans objet (documentation uniquement, aucun code modifié).

## Mémoire

`.claude/MEMORY.md` mis à jour (section « Point de reprise »).

## Message de commit proposé

```
docs: compléter CLAUDE.md (PLAN, cahier des charges, WSL, ImportMap) et remplir le point de reprise
```
