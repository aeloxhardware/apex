# Coordination du lot « fonctions d'Orca »

Résumé compacté de la session de coordination. **À réécrire (pas à compléter) à chaque push fait par cette session**, dans le
même push. Dernière réécriture : 2027-01-02.

Il sert à reprendre la coordination **sur une autre machine** : commencer par le lire, et garder la règle de réécriture.

## Changer de machine
Poussé le 2027-01-02 : `apex-engine` : `lot1-socle` (avec la préparation), `lot1-vitesses`, `lot1-adhesion` ; `apex-ui` :
`lot1-d002` ; `apex` : ce fichier. Reprendre avec `git fetch` puis `git worktree add <dossier> <branche>`.

**Pas encore sur GitHub :**
- les six motifs (`lot1-motifs`, branchement en cours sur la machine d'origine) ;
- le travail non commité des sessions Aeon (moteur) et interface, **à commiter par ces sessions**.

Ne suivent pas : les agents et leur contexte, la mémoire locale de Claude, les dossiers de copie de travail, `.venv`,
`node_modules` et les fichiers temporaires.

## But
Reprendre dans Apex les fonctions d'Orca du catalogue `integration/CATALOGUE_DEMANDES_ORCA.md` (74 demandes). Premier lot :
D-002, D-003, D-007, D-008, D-010, D-011, D-019, D-020, plus six motifs de remplissage. Préparation détaillée et consignes :
`apex-engine/docs/journal/preparation_lot1_2027-01-02.md`.

## État
Rien n'est fusionné dans `main`. Les dossiers sont relatifs à `apex-engine/.claude/worktrees/` sur la machine d'origine.
La préparation citée plus haut est sur `lot1-socle`.

| Travail | Branche (dossier) | État |
|---|---|---|
| Correctif de débit (contrat 36) et socle | `lot1-socle` (`agent-a0b5f947ab439d1df`), commits `3104500c`, `2672f23c` | fait |
| Vitesses, partie 2a | `lot1-vitesses`, commit `04a46e70` | fait |
| Jupe et bordure | `lot1-adhesion`, commit `d8458be4` | fait |
| Six motifs : géométrie et branchement (4b) | `lot1-motifs` | branchement en cours |
| Préréglages D-002 | `apex-ui` : `lot1-d002` | fait, commité |

`agent-aa2bc793e668dd074` garde l'original de la géométrie des motifs (copié dans `lot1-motifs`).

## Reste à faire, dans l'ordre
1. Rapport du branchement des motifs.
2. Après le commit de la session Aeon (moteur, contrat 35) : vitesses du plein et de la surface du dessus (2b), fusion moteur.
3. Après le commit de l'interface : D-003 (l'imprimante et la buse choisies doivent servir au tranchage).
4. Après la fusion moteur : afficher les réglages dans l'interface (1c), synchroniser le schéma.
5. D-007, puis D-008.
6. Vérifier sur les cinq modèles de référence (un à la fois, mémoire plafonnée), essayer à l'écran, documenter dans
   `docs/limites` (le n° 120 est pris), versionner.

## À la fusion
- Conflits attendus avec le contrat 35 : `CONTRACT_CHANGES.md`, `config/schema.py`, `config/params.schema.json` (régénérer).
- `cpp/lib/apex_core.cp314-win_amd64.pyd`, suivi par git, est recompilé dans le socle.
- `lot1-vitesses` et `lot1-adhesion` touchent tous deux `tests/test_process_settings_base.py`.
- `schema:check` de l'interface échoue tant que les deux dépôts n'ont pas le même contrat.

## Décisions de l'utilisateur
- Agents : modèle ou effort baissés d'un cran, jamais sous « moyen ». Consommation surveillée (limite de 5 h atteinte une fois).
- Correctif de débit accepté. Reprendre et conserver le travail déjà fait.

## Ouvert (à trancher)
- `skin.thickness` n'atteint pas `gcode_params.skin_thickness` : débit du lissage faux si l'un change sans l'autre.
- Jupe hors plateau : refus seulement en fin de tranchage, sans code d'erreur Apex. Longueur mini de jupe calculée en 1,75 mm.
- Vitesses : la première couche l'emporte sur le rôle ; les ponts gardent `print_speed`.
- Reporter jupe haute, paravent, jupe par objet, bordure automatique ? Afficher sans effet les types de buse et de plateau ?
- Fusionner moteur et interface depuis une seule session (RULES §2) ?
- Le catalogue omet les choix manquants d'un réglage déjà relié (motifs de remplissage) : autres listes à vérifier.

## Non vérifié
Aucun tranchage des cinq modèles, aucun essai à l'écran, aucune impression. Le relief actif avec jupe et bordure non plus.

## Estimations
Catalogue : environ 50 à 150 h et 20 à 55 M tokens, fiabilité faible. Reste du premier lot : 3 à 6 h.
