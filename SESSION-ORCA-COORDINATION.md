# Coordination du lot « fonctions d'Orca »

Résumé compacté de la session de coordination. **À réécrire (pas à compléter) à chaque push fait par cette session**, dans le
même push. Dernière réécriture : 2027-01-02. Pour reprendre sur une autre machine : lire ce fichier, puis `git fetch`.

## But
Reprendre dans Apex les fonctions d'Orca du catalogue `integration/CATALOGUE_DEMANDES_ORCA.md` (74 demandes). Premier lot :
D-002, D-003, D-007, D-008, D-010, D-011, D-019, D-020, plus six motifs de remplissage. Préparation détaillée et consignes :
`apex-engine`, branche `lot1-socle`, `docs/journal/preparation_lot1_2027-01-02.md`.

## État : tout le travail lancé est terminé et poussé, rien n'est fusionné

| Travail | Dépôt et branche | Commit |
|---|---|---|
| Correctif de débit (contrat 36), socle, préparation | `apex-engine` `lot1-socle` | `3104500c`, `2672f23c` |
| Vitesses (partie 2a) | `apex-engine` `lot1-vitesses` (part de `lot1-socle`) | `04a46e70` |
| Jupe et bordure | `apex-engine` `lot1-adhesion` (idem) | `d8458be4` |
| Six motifs plans, branchés | `apex-engine` `lot1-motifs` (idem) | `6dec4899` |
| Préréglages de traitement (D-002) | `apex-ui` `lot1-d002` | un commit |

**Pas sur GitHub** (ou pas à notre connaissance) : le travail non commité des sessions Aeon (moteur, contrat 35) et interface,
à commiter **par ces sessions**.

## Reste à faire, dans l'ordre
1. Après le commit de la session Aeon : fusionner les branches du moteur, puis vitesses du plein et de la surface du dessus (2b).
2. Après le commit de l'interface : D-003 (l'imprimante et la buse choisies doivent servir au tranchage).
3. Après la fusion moteur : afficher les nouveaux réglages et motifs dans l'interface (1c), synchroniser le schéma.
4. D-007, puis D-008.
5. Vérifier sur les cinq modèles de référence (un à la fois, mémoire plafonnée), essayer à l'écran, documenter dans
   `docs/limites` (le n° 120 est pris), versionner.

## À la fusion
- Conflits attendus avec le contrat 35 : `CONTRACT_CHANGES.md`, `config/schema.py`, `config/params.schema.json` (régénérer).
- `cpp/lib/apex_core.cp314-win_amd64.pyd`, suivi par git, est recompilé dans le socle.
- `lot1-vitesses`, `lot1-adhesion` et `lot1-motifs` touchent tous `tests/test_process_settings_base.py`.
- `step6_toolpath2d.py` (motifs) peut entrer en conflit avec le travail Aeon.
- `schema:check` de l'interface échoue tant que les deux dépôts n'ont pas le même contrat.

## Décisions de l'utilisateur
- Agents : modèle ou effort baissés d'un cran, jamais sous « moyen ». Consommation surveillée (limite de 5 h atteinte une fois).
- Correctif de débit accepté.

## Ouvert (à trancher ou corriger)
- `skin.thickness` n'atteint pas `gcode_params.skin_thickness` : débit du lissage faux si l'un change sans l'autre.
- Jupe hors plateau : refus seulement en fin de tranchage, sans code d'erreur Apex. Longueur mini de jupe calculée en 1,75 mm.
- Vitesses : la première couche l'emporte sur le rôle ; les ponts gardent `print_speed`.
- Motifs sur couches inclinées : les cellules glissent de hauteur de couche × tan(inclinaison) par couche (calculé, non mesuré).
- Reporter jupe haute, paravent, jupe par objet, bordure automatique ? Afficher sans effet les types de buse et de plateau ?
- Fusionner moteur et interface depuis une seule session (RULES §2) ?
- Le catalogue omet les choix manquants d'un réglage déjà relié (motifs de remplissage) : autres listes à vérifier.

## Non vérifié
Aucun tranchage des cinq modèles, aucun essai à l'écran, aucune impression. Relief actif avec jupe, bordure ou nouveaux motifs :
non testé. Temps de calcul des nouveaux motifs (chemin Python) : non mesuré.

## Estimations
Catalogue : environ 50 à 150 h et 20 à 55 M tokens, fiabilité faible. Reste du premier lot : 3 à 6 h.
