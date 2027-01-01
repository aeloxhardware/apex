# Demandes entre dépôts

Format et règles : [`RULES.md`](RULES.md), §8. Les demandes ouvertes sont en haut ; une session
lit celles qui sont adressées à son dépôt en début de session.

Les demandes R-001 à R-011 viennent de l'inventaire du 2026-10-25 (`apex-engine@6e0081e4`,
`apex-ui@b57fb2b`). Chaque constat a été vérifié dans le code à cette date.

## Ouvertes

### R-051 — G-code hors des courses de la machine accepté sans avertissement
- De : apex-ui | À : apex-engine | Contrat : C2 | Ouverte : 2026-12-31
- Besoin : le moteur devrait refuser, ou au moins signaler, un G-code qui sort des courses déclarées par la machine.
- Constat : `res/test_models/death.stl` envoyé tel quel (coordonnées d'origine, non recentrées) avec la machine XYZAB de
  l'interface. Résultat `ok`, `warnings` vide, alors que le G-code commande X de 319,9 à 432,2 mm et Y de 286,3 à 430,0 mm pour
  des courses déclarées de −110 à 110 dans `apex_kinematics_json`. L'interface recentre le plateau avant l'envoi : le cas
  touche surtout les appels directs et les pièces trop grandes ou posées au bord.
- État : ouverte.

### R-047 — Fusionner la branche `mac-build` : moteur compilé et testé sous macOS
- De : apex-ui (session à carte blanche de l'utilisateur, 2026-12-10) | À : apex-engine | Contrat : aucun (construction et CI) | Ouverte : 2026-12-10
- Besoin : l'app macOS de test (apex-ui, `.github/workflows/mac.yml`, ADR 0008 de l'interface) embarque le moteur de la
  branche `mac-build` d'apex-engine, partie de `c9fc8e5e` (380) : `scripts/build_cpp.py` hors Windows (clang ou g++, module
  `.so`, dossier `cpp/build_<plateforme>` car `cpp/build/` est suivi par git avec un cache CMake de Windows, que CMake refuse
  ailleurs), `.gitignore`, job CI `macos` (Mac ARM, informatif). Chemin Windows inchangé.
- À faire, moteur : fusionner `mac-build` dans `main` ; l'interface passera ensuite `engine_ref` à `main`. Dette relevée au
  passage : `cpp/build/` (28 fichiers de construction) et `cpp/lib/apex_core.cp314-win_amd64.pyd` sont suivis par git.
- Constat sur macOS ARM (job `macos`, 2026-12-10) : 818 tests passent, 4 échouent :
  `test_kdtree_query_nn_matches_scipy_bit_exact` et `test_wrapped_kdtree_dispatches_and_agrees` (distances différentes de
  scipy au dernier bit), `test_past_material_index_matches_python_fast_checker` (0.4268593436309568 contre
  0.42685934363095673, 1 ulp), `test_overhang_map_native_matches_python[sphere]` (MeshIngestError : maillage tétraédrique
  inexploitable, somme des valences² = 1,08e5). Hypothèse essayée puis annulée : compiler `apex_tetgen_worker` avec
  `-ffp-contract=off` (la sphère échoue toujours, et `test_native_tetgen_worker_matches_binding`, qui passait, échoue).
  Pistes non vérifiées : contraction en FMA (défaut de clang sur ARM) dans scipy et numpy, côté référence ; la sphère est à
  reproduire. Conséquence possible pour le testeur : refus d'importer certains modèles lisses sous macOS.
- État : ouverte.
- Constat du 2026-12-31 : `mac-build` date du 2026-12-10, avant le contrat 24 ; l'interface est au contrat 33. Une app macOS construite avec cette branche verrait ses tranchages refusés (code 2). À faire d'abord : mettre `mac-build` à jour depuis `main`, puis fusionner.

### R-045 — Machine XYZAB facultative (tête A puis B, plateau en Y)
- De : apex-engine | À : apex-ui | Contrat : C1, ajout compatible (contrat 14 inchangé) | Ouverte : 2026-11-28
- Besoin : nouveaux champs facultatifs de `machine_profile` (`kinematics`, `platform_size`, `pivot_to_tip` ;
  `radial_direction` peut être null) et `field_solver.planar.lean_deg` ; profil moteur `res/machines/apex-xyzab.json` ;
  limite #97 du moteur.
- À faire, interface : `pnpm schema:sync` ; proposer la machine XYZAB ; aperçu du G-code : le G-code commande le PIVOT,
  la pointe est à `pivot_to_tip` le long de R_A R_B (0, 0, −1) (description complète dans la ligne
  `; apex_kinematics_json` du fichier). Le modèle 3D de la nouvelle tête manque (à exporter de la CAO).
- Complément (2026-11-28, `alpha-0.2.3.1.11.0.0.221`) : `main.py machines` rend les profils en JSON (`id`, `name`,
  `kinematics`, `profile`) et la machine par défaut : le menu des machines en vient. Nouveaux champs facultatifs :
  `machine_profile.toolhead_envelope`, `support_check.tool_axis_check`, `runtime.gcode_workers` ; défaut
  `field_solver.planar.lean_deg` = 30 (coupé par le moteur sur l'Aetheris-4).
- État : ouverte (moteur fait : commit apex-engine `alpha-0.2.3.1.10.0.0.221` et `alpha-0.2.3.1.11.0.0.221`). Interface, 2026-12-01 (apex-ui @ f37ed47, `alpha-0.2.3.1.12.0.0.224`) : schéma synchronisé, l'Aetheris-4 du profil devient la machine XYZAB (pas de menu : décision de l'utilisateur), aperçu du G-code XYZAB. Reste : plateau carré dans la vue, modèle 3D de la tête.
- Constat du 2026-12-31 : le plateau carré est fait (`plateDims.ts`, 220 × 220 mm). Reste seulement le modèle 3D de la nouvelle tête (CAO).

### R-012 — Monter `apex` : copie des deux dépôts et première release
- De : apex | À : apex | Contrat : — | Ouverte : 2026-10-25
- Fait :
  - 2026-10-25 : première copie par `integration/sync.sh` (`apex-engine@6e0081e`,
    `apex-ui@b57fb2b`, `integration/sources.json`). Exclus : sorties, artefacts de
    compilation, journaux de session, `research/`, `icons-main/`.
  - 2026-10-26 : fichiers de contexte des sessions (`CLAUDE.md`, `DT.md`, `LAST_SESSION.md`,
    `AI_RULES.md`) exclus de la copie : ils restent dans leurs dépôts, où l'on développe ;
    crédits réunis dans le README d'`apex` ; numéro de version commun (`VERSION`,
    `VERSIONS.md`, RULES §9.1).
- Décisions de l'utilisateur (2026-10-26) : copie sans historique, mise à jour à la main avant
  chaque release puis automatisée ; dépôts rendus publics au fur et à mesure ; première
  release Windows 64 bits seulement ; binaires natifs compilés sur une machine Windows de
  GitHub Actions, jamais commités.
- Décisions sur la barrière de qualité (2026-10-26, RULES §4.3 et §7) : version du contrat
  vérifiée, moteur en sous-processus (exécutable séparé), Python gardé comme référence
  jusqu'à la fin du portage, relectures croisées automatiques, test d'installation sur une
  machine Windows propre ; sans impression réelle, **pré-release** seulement, **release**
  après impression. L'historique git se lit dans les dépôts d'origine.
- Reste : `RELEASES.md` ; la construction Windows sur GitHub Actions (moteur natif + noyau
  d'édition + Electron) ; les contrôles du §7 ; R-015.
- Constat du 2026-10-27 : `apex` n'a ni `RELEASES.md` ni dossier `.github/workflows` (seul
  `slicer-ux/RELEASES.md`, copie de l'interface, existe). `integration/sources.json` doit être avancé
  par `sync.sh` après R-009 (moteur) et la fusion des branches des deux dépôts. Ordre proposé :
  R-014 (moteur natif) → exécutable sans Python → workflow Windows → contrôles §7 → pré-release.
- État : en cours, release bloquée par R-014.

### R-014 — Moteur 100 % C++ avant toute release
- De : utilisateur | À : apex-engine | Contrat : C2 | Ouverte : 2026-10-26
- Besoin (décision de l'utilisateur) : la release n'est faite que lorsque le moteur, voie de
  la chaleur comprise, tourne entièrement en C++, sans Python.
- Constat du 2026-10-26 (rescan), branche `apex-engine` `ccr-25ac6a07-1v5ulx`
  (`4dcc8ac3`, **pas encore fusionnée dans `main`** ; `main` reste à `6e0081e`) : gros
  progrès, mais le moteur n'est toujours **PAS 100 % C++**.
  - Devenus natifs (test d'équivalence chacun, limite #82 du moteur) : méthode de la chaleur
    et CG de Jacobi parallèle (death 6,5 → 2,6 s) ; couches de l'étape 5 en un appel ; tri
    de 5b ; remplissage de couches entières avec ponts (Clipper2, **actif par défaut**) ;
    assemblage, normale par point et filtre médian de l'étape 8 ; contrôle de collision par
    lots (étapes 9 et 10) ; réorientations de l'étape 10 ; en-tête et pied du G-code ;
    **TetGen compilé depuis sa source, dans un exécutable C++ séparé** (`apex_tetgen_worker`,
    maillage identique au module Python).
  - Reste en Python (d'après la limite #82, à confirmer à la fusion) :
    - l'enchaînement des étapes (`main.py`) et le contrat entre étapes en objets Python
      (`Layer`, `ToolpathPoint` : 360 000 objets sur death) ; un orchestrateur natif demande
      de passer ce contrat en tableaux (étapes 8, 8b, 9, 9b, 10, export) ;
    - étape 1 : chargement et réparation du maillage (trimesh, pymeshfix, manifold3d,
      shapely, networkx) ; seul TetGen est natif ;
    - repli par grille de la cinématique inverse (0,14 % des points), échantillonnage de la
      tête (étape 9, trimesh), boucle `run` et journal de l'étape 10, enveloppe de l'étape 7,
      motif `OSCILLATING_SPIRAL`, préparation du contrôle des dégagements de l'export ;
    - voies FEM directionnelle, multibranche, parties planes : vouées au retrait.
  - Mesure : death @ 0,8, 42 → 33 s (TetGen ~14 s).
  - Il manque aussi un point d'entrée exécutable natif (R-003).
- Mise à jour du 2026-10-27 : `apex-engine` a retiré la voie FEM et Bird (contrat 2,
  `CONTRACT_CHANGES.md`), ce qui réduit le périmètre : il ne reste plus à porter ni champ FEM, ni
  multibranche, ni parties planes. Reste à porter : enchaînement des étapes et contrat en tableaux,
  étape 1 (trimesh, pymeshfix, manifold3d), points listés ci-dessus. Le moteur doit confirmer la liste à
  jour (elle date du 2026-10-26).
- Question à l'utilisateur pour borner le chantier : l'étape 1 (réparation du maillage) doit-elle être
  portée en C++, ou remplacée par `tetranet/` (prototype de mailleur, qui renvoie déjà
  `InconsistentSurface`) ? Les deux sont compatibles avec R-016.
- État : ouverte. Bloque R-012.

### R-015 — Barrière « pas de recul des résultats »
- De : apex | À : utilisateur | Contrat : — | Ouverte : 2026-10-26
- Besoin : décider si une version peut sortir quand elle tranche moins bien que la
  précédente (RULES §7, contrôle 6).
- Proposition : avant chaque version, trancher les quatre modèles de référence et comparer
  quatre chiffres à la version publiée précédente — matière déposée sans appui, matière
  flottante, collisions de la tête, temps d'impression. Si l'un se dégrade au-delà d'un
  seuil (par exemple +10 %), la version est bloquée, sauf si la dégradation est voulue et
  écrite dans `VERSIONS.md`. Le but : qu'une optimisation ou un portage ne dégrade pas les
  pièces sans que personne le voie.
- Précision (2026-10-27) : les quatre chiffres existent déjà dans le moteur (`scripts/measure_matrix.py` :
  matière sans appui = step9b ; matière flottante = `islands.py`, hors dépôt à ce jour ; collisions de la
  tête = step9 rapide ; temps = `feed_plan`). Deux points à décider avec le oui/non : (a) la matière
  flottante n'est pas dans le dépôt, il faut l'y mettre pour que le contrôle soit reproductible ;
  (b) un seuil relatif ne convient pas aux valeurs proches de zéro (death : 0,13 % de collisions ;
  une hausse à 0,2 % serait +50 %) — proposition : seuil relatif de 10 % **et** écart absolu minimal
  (par exemple 0,1 point).
- État : question à l'utilisateur (oui / non, et le seuil).

### R-016 — Message d'erreur : surface du modèle incohérente
- De : utilisateur | À : apex-engine, apex-ui | Contrat : C2 | Ouverte : 2026-10-26
- Besoin : quand la surface du modèle est trop abîmée pour que le maillage volumique distingue
  l'intérieur de l'extérieur, le moteur refuse le modèle (code de sortie 3, RULES §5.2) avec un
  résultat structuré, et l'interface affiche le message validé par l'utilisateur (texte, règles
  d'accord en nombre et seuils : `ROADMAP.md`, « Messages d'erreur de l'utilisateur »).
- Constat : le prototype de mailleur (`apex-engine/tetranet/`) renvoie déjà un statut
  `InconsistentSurface` et le diagnostic chiffré (trous, faces retournées, arêtes partagées, faces
  en double, points incohérents) ; le message français accordé est dans
  `tetranet/tools/diagnosis_message.py`. Les auto-intersections viennent de l'étape 1 du moteur.
- À faire : moteur — champ de résultat (type de défaut + nombres) et refus avec ce statut ;
  interface — afficher le texte, le même dans les deux langues prévues, accords compris.
- État : en cours. Moteur : refus fait (`SurfaceInconsistentError`, statut `surface_inconsistent`, code 3, `message`
  accordé) ; **le diagnostic porte maintenant `self_intersections` et `volume_pct`** (apex-engine@c66b57d4, test avec un
  noyau simulé) : l'interface peut reconstruire le texte à partir des nombres. Interface (apex-ui@aa3e3de) : le message du
  moteur est affiché tel quel. **Reste** : (1) interface — reconstruire le texte traduisible depuis `diagnostic`
  (l'interface n'a pas de langues aujourd'hui) ; (2) **question à l'utilisateur** : TetraNet devient-il le mailleur par
  défaut ? `PipelineParams.mesher` vaut toujours `"tetgen"`, donc ce refus n'arrive jamais par défaut.
  **Décision de l'utilisateur (2026-10-28)** : TetraNet est le mailleur par défaut **de l'application** (réglage « Tétraédraliseur »,
  niveau développeur, envoyé explicitement dans chaque requête : `params.mesher = "tetranet"`) ; le défaut du moteur reste
  `"tetgen"`, à lui de dire s'il veut le changer. Vérifié (apex-ui, 2026-10-28) : `death` tranché avec TetraNet en 20 s, sans
  refus. À savoir : le journal du moteur dit « TetraNet : raffinement près du plateau pas encore porté, ignoré »
  (`near_platform_resolution` sans effet avec TetraNet).
- Interface, 2026-12-31 (non commité) : le texte est composé depuis `diagnostic` (`utils/surfaceDiagnostic.ts`), avec repli sur le message du moteur. Vérifié avec un vrai refus (`l_shape_overhang` abîmé exprès) : texte identique à celui du moteur. **Tout est fait : à fermer au commit.**

### R-019 — Version de l'application à l'ordre du jour : `VERSIONS.md` en retard sur le moteur
- De : apex-engine | À : apex | Contrat : — | Ouverte : 2026-10-27
- Besoin : `VERSION` vaut `alpha-0.2.1.4.3.11.1.221` (2026-10-21, interface) ; le moteur a changé de
  méthode de tranchage (voie unique de la chaleur, contrat 2, majeur) sans que la ligne existe dans
  `VERSIONS.md` (RULES §9.1).
- À faire (session moteur, à la prochaine montée de version) : un niveau **majeur** (« nouvelle
  méthode de tranchage ») : `alpha-0.2.2.0.0.0.0.221` (majeur +1, niveaux à droite remis à zéro, Builds inchangé) ; `git pull` d'`apex` d'abord, message de
  commit préfixé du numéro complet. **Question à l'utilisateur** : confirmer que le retrait FEM/Bird
  est bien un niveau majeur et non moyen.
- État : question à l'utilisateur. Le moteur a avancé le numéro à `alpha-0.2.2.0.2.0.0.221` (majeur +1 pour la voie
  chaleur seule, puis deux « mineur » pour cette session : en-tête chiffré + tête de l'interface, puis progression réelle)
  pour ne pas laisser `VERSION` en retard ; **à corriger si le retrait FEM/Bird n'est pas un niveau majeur**.

### R-023 — Expliquer chaque paramètre exposé à l'utilisateur
- De : utilisateur (via apex-ui) | À : apex-engine | Contrat : C1 | Ouverte : 2026-10-28
- Besoin (règle de l'utilisateur, 2026-10-28) : chaque paramètre que l'interface montre dans son panneau « Réglages Apex »
  porte une vraie infobulle : à quoi il sert, ce que change sa valeur, ce que le moteur a mesuré (ou « non mesuré »).
  Le moteur est la source de ces faits ; l'interface ne doit pas en inventer.
- Constat (apex-ui@18d01f3 et suivants) : l'interface a rédigé les 21 textes (`src/utils/engineSettingsHelp.json`) à partir
  des commentaires du code du moteur (`step4_field_solver.py`, `step8_machine_toolpath.py`, `step9_collision_sim.py`,
  `gcode_export.py`, `main.py`) ; `schema:verify` échoue si un réglage de la liste n'a pas de texte. Les descriptions du
  schéma (`config/params.schema.json`) ne servent pas : ce sont des `repr` de dataclasse, sans explication.
- À faire (le moteur choisit comment) :
  1. relire les 21 textes et corriger ce qui est faux ou imprécis ; ceux qui ne viennent d'aucun commentaire du moteur sont
     des connaissances générales d'impression 3D à confirmer ou retirer : `gcode_params.nozzle_temp`,
     `gcode_params.travel_speed` (« plus de vibrations »), `gcode_params.retract_length` (« trop longue : bouchon »),
     `gcode_params.print_speed`, `toolpath2d.wall_count` et `toolpath2d.infill_density` (effets sur la solidité) ;
  2. dire ce qui n'est pas mesuré et devrait l'être pour ce panneau : `field_solver.heat_method_time_factor` au-delà de
     1000 (l'utilisateur a demandé 300 000 pour l'application ; le moteur n'a mesuré que 10 à 1000), la plage utile de
     `resolution` hors de 0,8 à 3, les bornes des 8 réglages sans minimum ni maximum dans la liste (`toolpath2d.wall_count`,
     `collision.safety_margin`, `gcode_params.print_speed`, `nozzle_temp`, `travel_speed`, `travel_clearance`,
     `retract_length`, `max_y_turns`) ;
  3. pour la suite : joindre à chaque paramètre de la liste fournie à l'interface un champ `help` (`what`, `effect`,
     `caution`, mêmes clés que `engineSettingsHelp.json`), ou, mieux, faire écrire ces champs par
     `scripts/gen_params.py` dans `params.schema.json` à partir des commentaires du code, pour que l'explication
     voyage avec le schéma (alors l'interface cesse de les recopier).
- État : ouverte.

### R-024 — Second algorithme : tranchage non planaire « surface en hauteur » ; hauteurs de couche du profil
- De : apex-engine | À : apex-ui | Contrat : C1, C2 | Ouverte : 2026-10-29
- Besoin (décision de l'utilisateur, 2026-10-29) : le moteur a un second algorithme, indépendant du pipeline 5 axes
  (`nonplanar/`, buse verticale, couches `z = S_k(x,y)` sur les surfaces en hauteur, v0). **Le plancher et le plafond
  d'épaisseur de couche sont définis par le profil de l'imprimante, donc par l'interface** ; défauts 0,1 et 0,25 mm.
  L'option « inter-couches » (couches locales là où l'espacement dépasse le plafond) est activée par défaut.
- Constat (apex-engine, `nonplanar/`) : `SliceParams.min_layer_height` / `max_layer_height` (mm),
  `layer_height` (nominal, facultatif), `first_layer_height`, `intermediate_layers` (booléen). Entrée : un maillage qui est une
  surface en hauteur (sinon `NotAHeightfieldError`). Pas encore branché dans `main.py`, dans `main.py steps` ni dans le
  schéma : le contrat n'a pas changé.
- À faire : interface — champs plancher/plafond dans le profil d'imprimante et choix du mode de tranchage ; moteur —
  brancher le mode dans `main.py slice` (champ de requête, étapes de progression, refus code 3 pour un maillage qui n'est pas
  une surface en hauteur) quand l'utilisateur décide de l'exposer, avec entrée dans `CONTRACT_CHANGES.md`.
- **Moteur : fait le 2026-10-30** (apex-engine@712ca806, sur `main`) : `main.py slice --request` accepte le champ facultatif
  `algorithm` (`element-ardor` par défaut, `element-aeolis`) ; avec Aeolis, `params` est un `AeolisSliceParams` (nouvelle racine
  du schéma C1, à recopier par `sync-engine-schema`) et `gcode_params` est refusé (code 2) ; un maillage qui n'est pas une
  surface en hauteur donne le statut `not_a_heightfield` (code 3, `message` lisible) ; même objet résultat qu'Ardor (`gcode`,
  `report`, `warnings`) plus `algorithm`, `layers`, `collisions_detected`, `placement_offset_z` ; avertissement `head_collisions`.
  Étapes : `main.py steps --algorithm element-aeolis` (R-026). Détail : `CONTRACT_CHANGES.md` (ajouts du 2026-10-30).
- À faire côté interface : champ `algorithm` dans la requête selon le mode choisi, plancher/plafond de couche du profil dans
  `params.min_layer_height` / `max_layer_height`, option `intermediate_layers`, affichage du refus `not_a_heightfield` et de
  l'avertissement `head_collisions`. Le moteur n'a pas appliqué `center_xy` ni la position des modèles du plateau : Aeolis
  tranche UN modèle (`place_on_bed` le pose à z = 0).
- État : moteur fait, interface à faire.
- Interface, 2026-12-31 (non commité) : réglage « Inter-couches » ajouté au mode Aeolis (`utils/aeolisInterLayers.ts`), envoyé seulement s'il est coupé ; tranchage réel de `plate_6` accepté avec `intermediate_layers: false`. Plancher et plafond, `algorithm`, `head_collisions` et `not_a_heightfield` étaient déjà faits. **Tout est fait : à fermer au commit.**

## Fermées

### R-050 — Contrat 28 : lissage d'une surface en entier (Element Ardor)
- De : apex-engine | À : apex-ui | Contrat : C1, 27 → 28 | Ouverte : 2026-12-28
- Besoin : passer `APEX_CONTRACT_VERSION` à 28 et lancer `pnpm schema:sync`. **Tant que ce n'est pas fait, le moteur refuse
  les tranchages de l'interface** (numéro de contrat différent).
- Ce qui change : champs `field_solver.planar.through_matter`, `skin.whole_share` et `skin.retry_below`, tous avec un
  défaut. Rien à envoyer. Détail : `CONTRACT_CHANGES.md` et limite #111 du moteur.
- État : ouverte.
- **Fermée le 2026-12-31** (décision de l'utilisateur) : les deux dépôts sont au contrat 33 et `schema:verify` est vert. Tranchage réel du 2026-12-31 par le code de l'interface (contrat 33) : `death` accepté et tranché.

### R-049 — Contrat 27 : couches des coudes (Element Ardor)
- De : apex-engine | À : apex-ui | Contrat : C1, 26 → 27 | Ouverte : 2026-12-28
- Besoin : passer `APEX_CONTRACT_VERSION` à 27 et lancer `pnpm schema:sync`. **Tant que ce n'est pas fait, le moteur refuse
  les tranchages de l'interface** (numéro de contrat différent).
- Ce qui change : champ `field_solver.planar.bend_section` (mm, défaut 40, 0 = avant). Rien à envoyer.
  Détail : `CONTRACT_CHANGES.md` et limite #110 du moteur.
- État : numéro 27 en place côté interface (constaté dans `src/utils/engineContract.ts` le 2026-12-28) ; remplacée par R-050.
- **Fermée le 2026-12-31** (décision de l'utilisateur) : absorbée par R-050 (contrat 33 des deux côtés).

### R-048 — Transmettre les régions à l'interface
- De : apex-ui | À : apex-engine | Contrat : C1, ajout compatible proposé | Ouverte : 2026-12-27
- Besoin : l'interface veut afficher chaque région avec un numéro et une couleur, l'allumer au survol de son nom et la
  renommer par double-clic. Elle ne reçoit aujourd'hui aucune donnée de région. Avec le résultat du tranchage, pour
  chaque région : `id` ; `rank` (ordre depuis le plateau) ; `predecessors` (régions à imprimer avant) ; `direction`
  (vecteur unitaire d'impression, repère du plateau) ; `faces` (indices, ou maillage de la région si les faces du
  modèle importé ne sont pas conservées) ; `anchor` (point stable, par exemple le centroïde, pour rattacher un nom
  après un nouveau tranchage). Préciser à quel maillage se rapportent les indices et comment les couches
  (`region_ids`) sont reliées au G-code.
- Constat : `element_ardor/step3_segmentation.py` calcule un identifiant de région par face et le graphe de
  dépendances ; `core/mesh_types.py` (`Layer.region_ids`) porte les régions de chaque couche. Côté interface, aucune
  lecture de région (recherche dans `src` et `electron` le 2026-12-27).
- Souhait distinct, moins pressé : parmi les découpes imprimables, favoriser les frontières situées dans les creux et
  les angles rentrants, sans IA, à mesurer avant adoption.
- Réponse du moteur (2026-12-27) : après un tranchage Element Ardor réussi, la ligne de résultat porte
  `regions_file`, chemin de `<nom>.regions.json` écrit à côté du G-code. Contrat inchangé (champ facultatif).
  - Contenu : `mesh` {`vertices`, `faces`} et `regions` [{`id`, `rank`, `predecessors`, `direction`, `faces`, `anchor`}].
  - Les indices `faces` se rapportent à `mesh.faces`, le maillage du moteur (réparé si besoin), pas au fichier importé.
    Coordonnées en mm, repère du plateau : modèle déplacé en z de `placement_offset_z`.
  - Couches et G-code : **pas de lien**. Le G-code ne porte ni numéro de couche ni de région (en ajouter le changerait).
  - `rank` et `predecessors` sont le graphe de la segmentation ; l'ordre d'impression par défaut suit le champ, pas ce
    rang. `direction` n'est pas l'axe de la tête. Ne pas les présenter comme tels.
  - `id` peut changer d'un tranchage à l'autre : rattacher un nom par `anchor`.
  - Mesuré (TetraNet) : death 24 régions (9 de moins de 10 faces), turkish 40 (26), Benchy basse résolution 44 (33),
    l_shape, l-triple et real_overhang 1 ; fichier de 0,34 Mo au plus. L'interface aura intérêt à regrouper ou masquer
    les très petites régions.
  - Element Aeolis : pas de régions, pas de champ.
- Souhait distinct (frontières dans les creux) : non traité.
- État : faite côté moteur (apex-engine `084f3266`, commit local non poussé) ; interface à faire.
- **Fermée le 2026-12-31** (décision de l'utilisateur) : Tranchage réel du 2026-12-31 par le code de l'interface (contrat 33) : `death` rend `regions_file` avec 24 régions. L'interface les liste, les colore, les allume au survol et les renomme (`RegionsPanel.tsx`, `utils/regions.ts` ; affichage lu dans le code, pas revu à l'écran). Le souhait distinct (frontières dans les creux) n'est pas traité : à rouvrir en demande propre s'il est toujours voulu.

### R-046 — Contrat 15 : G-code XYZAB sans demi-tour de tête
- De : apex-engine | À : apex-ui | Contrat : C1 (le G-code XYZAB change : contrat 15) | Ouverte : 2026-11-29
- Besoin : aucun champ ne change. Le G-code de la machine XYZAB change (limite #98 du moteur) : les angles A et B
  restaient sur deux écritures équivalentes d'une même direction de buse, et la tête faisait des demi-tours entre deux
  points (pivot jusqu'à 40 mm sous le plateau). Aetheris-4 : G-code inchangé. Tant que l'interface envoie un autre
  numéro, chaque tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 15`, `pnpm schema:sync`. Tout G-code XYZAB antérieur est dangereux pour
  une vraie machine.
- État : faite le 2026-11-29 (apex-ui @ 6058c72, alpha-0.2.3.1.11.0.16.223 : `APEX_CONTRACT_VERSION = 15`, `schema:sync`, `--check` vert). Moteur : commit apex-engine `alpha-0.2.3.1.11.0.15.222`.
- **Fermée le 2026-12-31** (décision de l'utilisateur) : contrat 15 absorbé par les suivants (33 aujourd'hui).

### R-033 — Contrat 4 : contours ramenés sur la surface d'origine par défaut
- De : apex-engine | À : apex-ui | Contrat : C1 (le défaut change le G-code : contrat 4) | Ouverte : 2026-11-17
- Besoin : le moteur passe `PipelineParams.skin_projection` (étape 5c) de `null` à actif par défaut, ce qui change le
  G-code ; le contrat passe de 3 à 4. Tant que l'interface envoie `"contract": 3`, chaque tranchage est refusé (code 2).
- Constat : contours de couche, écart p99 au STL (TetraNet, maille 1,0 mm) : death 0,294 → 0,017 mm, Benchy officiel
  0,187 → 0,014 mm, turkish 0,232 → 0,136 mm ; TetGen death 0,032 → 0,001 mm. Durée 0 à +11 %, points de trajectoire
  +7 à +9 %. Détail : `apex-engine/tetranet/docs/RAPPORT.md`, `apex-engine/CONTRACT_CHANGES.md` (contrat 4).
- Ce que l'interface doit faire : `APEX_CONTRACT_VERSION = 4`, recopier `config/params.schema.json`, et, si le panneau
  des réglages montre `skin_projection`, afficher le nouveau défaut. L'ancien G-code : `"skin_projection": null`.
- État : faite le 2026-12-01 (moteur : apex-engine @ 5af78794 ; interface : apex-ui @ 6058c72 puis f37ed47). `APEX_CONTRACT_VERSION = 15` (≥ 4, contrat 4 absorbé par les contrats 5 à 15 : plus aucun tranchage refusé en code 2) ; `src/generated/params.schema.json` resynchronisé, il porte `skin_projection` (`SkinProjectionParams`, défaut ACTIF : `in_layer` true, `chord_tolerance` 0,02, `max_rounds` 3, `max_shift` 1,5, `crease_angle_deg` 8) ; `pnpm schema:verify` vert (« schéma et contrat 15 cohérents »). Le panneau Paramètres › Algorithme (avancé) est généré depuis ce schéma : il affiche donc le nouveau défaut sans code propre à ce réglage. Reste à l'utilisateur : régler `skin_projection` sur `null` pour retrouver l'ancien G-code.
- **Fermée le 2026-12-31** (décision de l'utilisateur) : contrat 4 absorbé par les suivants (33 aujourd'hui).

### R-032 — Resynchroniser le schéma du moteur et lancer le moteur sans variable d'environnement
- De : apex-engine | À : apex-ui | Contrat : C1 (ajout compatible) | Ouverte : 2026-11-07
- Besoin : le moteur (apex-engine @ 8e9b1a9b) a ajouté trois champs OPTIONNELS à `PipelineParams`, désactivés par défaut :
  `runtime` (`native`, `gpu`, `grid_mode`, `tetgen_worker`, `tetgen_log`, `speculative_tetgen`, `step6_threads`),
  `skin_projection` et `tetranet_feature_angle_deg`. Le G-code est inchangé par défaut (contrat toujours à 3).
- À faire, interface : (1) `pnpm schema:sync` puis commiter la copie ; (2) si le lanceur du moteur positionnait
  `APEX_USE_CPP=1` (ou `APEX_TETGEN_WORKER`, `APEX_USE_GPU`) dans l'environnement du processus, envoyer à la place
  `"params": {"runtime": {"native": true}}` : ces variables ne sont plus lues. (3) Rien d'autre n'est requis.
- État : ouverte.
- **Fermée le 2026-12-31** (décision de l'utilisateur) : schéma synchronisé. Le moteur active lui-même son noyau C++ (`slice_cli.py`, `_with_native_kernel`) : rien à envoyer. La variable `APEX_USE_CPP`, sans effet, est retirée du lanceur (apex-ui, non commité).

### R-028 — Colorer l'aperçu d'Element Aeolis d'après le type de chaque ligne
- De : apex-engine | À : apex-ui | Contrat : C4 (ajout compatible) | Ouverte : 2026-11-01
- Besoin (utilisateur, 2026-11-01) : qu'Aeolis identifie ses différentes lignes pour pouvoir les colorer.
- Moteur (apex-engine@e8cb91ed) : fait. Chaque polyligne extrudée d'Aeolis est précédée de `;TYPE:<type>` (convention de
  Cura), écrit à chaque changement de type et remis à zéro à chaque couche (`; <layer> k`) : `WALL-OUTER`, `WALL-INNER`,
  `FILL` (remplissage creux), `SKIN` (peau pleine, dessus et dessous). Les deux moteurs d'Aeolis l'écrivent. Les trajets à vide
  suivent l'étiquette de la ligne qu'ils précèdent. Pas de `BRIDGE`, `SUPPORT` ni `TRAVEL`. Le G-code polaire (Element Ardor)
  n'en porte pas encore (seulement `; --- corps ---` / `; --- lissage ---`).
- À faire, interface : lire `;TYPE:` dans `gcodeParse.ts` (état courant jusqu'à la prochaine étiquette ou `; <layer>`), choisir
  une couleur par type, la proposer dans l'aperçu. Les étiquettes sont des commentaires : `gcodeWriter.ts` doit les conserver.
- État : ouverte (moteur fait ; interface à faire).
- **Fermée le 2026-12-31** (décision de l'utilisateur) : types lus par `gcodeLineTypes.ts` (`WALL-OUTER`, `WALL-INNER`, `FILL`, `SKIN`) et conservés à la réécriture. Tranchage réel du 2026-12-31 par le code de l'interface (contrat 33) : les quatre types sont dans le G-code d'Aeolis, et Ardor en écrit aussi.

### R-027 — Profil d'imprimante : deux réglages de buse pour Element Aeolis
- De : apex-engine | À : apex-ui | Contrat : C1 (le défaut change le G-code : contrat 3, confirmé le 2026-11-04) | Ouverte : 2026-10-31
- Besoin (utilisateur, 2026-10-31) : Aeolis doit trancher tous les modèles (erreur « n'est pas une surface en hauteur » levée) et
  l'utilisateur doit régler la buse selon son imprimante, défauts très bas pour ne pas casser les conduits de ventilation serrés.
- Moteur (apex-engine@6f879069) : fait. `AeolisSliceParams` : `nozzle_angle_deg` (10, « Angle de la buse », pente max de la surface
  voisine depuis l'horizontale), `nozzle_reach` (2 mm, « Longueur maximale atteignable par la buse », dénivelé max pointe / matière
  voisine), `enforce_nozzle_limits` (vrai), `mode` (`auto`). Résultat : `report.mode`, `report.fallback_reason`, `report.relief_mm` ;
  refus `not_sliceable` ; `not_a_heightfield` seulement avec `mode: heightfield`. Schéma : `config/params.schema.json`.
- À faire, interface : exposer les deux réglages dans le profil d'imprimante (C7) et le formulaire Aeolis ; ne plus traduire
  l'absence de surface en hauteur en erreur ; afficher `report.mode` si utile. Le libellé de l'étape `heightfield` (« Modèle de
  surface en hauteur ») devient « Analyse du modèle » en mode général.
- **Confirmé par l'utilisateur (2026-11-04)** : le sens des deux réglages est juste ; « Angle de la buse » est renommé
  **« Angle maximum buse-paroi »** ; les défauts bas (10° / 2 mm) sont **gardés** pour éliminer les défauts. Un défaut qui change le
  G-code incrémente le contrat : **contrat 3** (`CONTRACT_CHANGES.md`). L'interface passe `APEX_CONTRACT_VERSION` à 3 (fait dans
  la PR d'apex-ui, à fusionner APRÈS celle du moteur : la construction échoue si les deux versions diffèrent).
- État : ouverte (moteur fait, contrat 3 ; interface : libellé et contrat faits, formulaire à faire).
- **Fermée le 2026-12-31** (décision de l'utilisateur) : les deux réglages de buse sont dans le panneau du mode Aeolis et partent du profil d'imprimante (`utils/aeolisNozzle.ts`).

### R-022 — Séparer « Import » et « Tétraédralisation » dans les étapes
- De : utilisateur (via apex-ui) | À : apex-engine | Contrat : C3 | Ouverte : 2026-10-28
- Besoin (décision de l'utilisateur) : la fenêtre de tranchage affiche deux lignes à la place de « Lecture et maillage
  volumique du modèle » : **« Import »** puis **« Tétraédralisation du maillage triangulé »**, chacune avec sa propre
  barre. Le moteur doit donc publier deux étapes au lieu d'une.
- Constat (`apex-engine@83bf565c`) : `PIPELINE_STEPS` (`main.py:395`) a une seule étape `ingest` (« Lecture et maillage
  volumique du modele ») ; l'étape 1 émet déjà des jalons (lecture, réparation, maillage volumique, R-017), qui se
  rangent naturellement dans les deux nouvelles étapes. L'interface lit la liste de `main.py steps` : rien à changer
  chez elle pour une étape de plus (ajout compatible, le numéro de contrat peut rester 2 si tu le juges ainsi).
- Proposition (le moteur choisit) : identifiants `import` (lecture, réparation de la surface) et `tetrahedralization`
  (TetGen ou TetraNet) ; `ingest` disparaît de la liste. Les libellés affichés sont ceux de l'interface
  (`src/utils/sliceStepLabels.ts`, déjà prêts pour ces deux identifiants, avec les accents que le journal du moteur
  n'a pas) ; garde l'ancien identifiant dans `CONTRACT_CHANGES.md`.
- Côté interface : en attendant, l'étape unique `ingest` s'affiche « Import et tétraédralisation du maillage triangulé ».
- État : **faite côté moteur** (apex-engine@62b4698b, 2026-10-28) : `main.py steps` liste `import` (« Import du modele ») puis
  `tetrahedralization` (« Tetraedralisation du maillage triangule ») au lieu de `ingest`, chacune de 0 à 1 ; l'étape 1 bascule
  de l'une à l'autre quand la surface est lue, nettoyée et réparée (TetraNet : après la lecture). L'ancien slug `ingest` a disparu
  des lignes de progression ; entrée dans `CONTRACT_CHANGES.md`, numéro de contrat inchangé (2). À fermer quand l'interface
  l'a vérifié dans un tranchage réel.
- **Fermée le 2026-12-31** (décision de l'utilisateur) : Tranchage réel du 2026-12-31 par le code de l'interface (contrat 33) : `import` puis `tetrahedralization` sont publiées, chacune de 0 à 1 (291 avancements pour la seconde).

### R-026 — Étapes de progression propres à chaque algorithme (Element Aeolis : 6 étapes, pas 11)
- De : apex-engine | À : apex-ui | Contrat : C3 | Ouverte : 2026-10-30
- Besoin (utilisateur, 2026-10-30, capture de la fenêtre « Découpe des modèles en cours ») : la fenêtre affiche toujours les
  11 étapes du pipeline principal (Element Ardor : « Tétraédralisation du maillage triangulé », « Détection des surplombs »,
  « Segmentation en régions », « Calcul du champ de couches », « Extraction des couches courbes »…, « Ajustement des
  collisions »). **Aucune ne décrit ce que fait Element Aeolis** (pas de tétraèdres, de surplombs, de champ ni d'ajustement).
  La fenêtre doit afficher les étapes de l'algorithme choisi, lues dans le moteur.
- Constat (apex-engine@b8aee165) : `python main.py steps --algorithm element-aeolis` publie 6 étapes (la réponse porte
  `algorithm` ; sans option : `element-ardor`, liste inchangée) :

  | identifiant | libellé affiché (à ajouter dans `src/utils/sliceStepLabels.ts`) | ce que fait l'étape |
  |---|---|---|
  | `import` | Import (existe) | lecture du STL, pose sur le plateau |
  | `heightfield` | Modèle de surface en hauteur | dessous et dessus rastérisés, empreinte, contrôle « surface en hauteur » |
  | `layer_surfaces` | Surfaces des couches | épaisseurs entre plancher et plafond, inter-couches, ordre de dépôt |
  | `toolpath2d` | Parois et remplissage (existe) | parois et zigzag de chaque couche |
  | `collision` | Simulation de collision (existe) | tête réelle contre la matière déjà déposée |
  | `export` | Écriture du G-code (existe) | écriture du fichier |

  Remplacements par rapport à la capture : « Tétraédralisation », « Détection des surplombs », « Segmentation »,
  « Calcul du champ », « Extraction des couches courbes », « Ordonnancement », « Trajectoire machine » et « Ajustement des
  collisions » disparaissent (Aeolis n'a pas d'équivalent) ; « Modèle de surface en hauteur » et « Surfaces des couches »
  apparaissent. Les identifiants `layers` et `collision` d'Ardor ne sont PAS repris tels quels pour les surfaces (d'où
  `layer_surfaces`).
- Progression : chaque étape d'Aeolis s'ouvre à 0, finit à 1, et émet des fractions croissantes mesurées sur le travail fait
  (triangles rastérisés, couches remplies, points testés, points écrits), jamais un saut de 0 à 1 après une longue attente
  ni une minuterie. **Limite restante, côté Ardor** : « Tétraédralisation » (TetGen, ~10 s sur un modèle dense) est
  indivisible côté moteur ; sa barre ne peut avancer que par jalons.
- À faire : interface — (1) appeler `steps --algorithm <algorithme>` au lieu de `steps` quand le mode de tranchage est
  choisi ; (2) ajouter les deux libellés ci-dessus ; (3) ne pas afficher une étape que l'algorithme ne publie pas.
  Moteur — `main.py slice` appelle Aeolis (champ `algorithm`, refus code 3 `not_a_heightfield`) : **fait** (R-024,
  apex-engine@712ca806).
- État : ouverte (moteur : étapes publiées et progression réelle faites ; interface : à faire).
- **Fermée le 2026-12-31** (décision de l'utilisateur) : Tranchage réel du 2026-12-31 par le code de l'interface (contrat 33) : Aeolis affiche ses 6 étapes, chacune de 0 à 1, avec les libellés de l'interface.

### R-025 — G-code : six axes XYZABC sur chaque mouvement et description de la cinématique en tête
- De : apex-engine | À : apex-ui | Contrat : C4, C5 | Ouverte : 2026-10-29
- Besoin (décision de l'utilisateur, 2026-10-29) : pour tous les algorithmes de tranchage, chaque mouvement du G-code porte
  une coordonnée pour les six axes `X Y Z A B C`, même si certains restent toujours à 0 ; et le début du fichier décrit
  la cinématique de la machine dans un format que tout lecteur peut relire.
- Constat (apex-engine) : fait côté moteur, `G00 X.. Y.. Z.. A0 B.. C0 [E..] F..` ; en tête, `; kinematics ...` (résumé) et
  `; apex_kinematics_json {...}` (format `apex-kinematics/1`, `file_io/kinematics_description.py` : chaîne série de
  liaisons côté pièces / côté outil, un axe par lettre, `unused` pour A et C). Détail : `CONTRACT_CHANGES.md`.
- À faire : interface — vérifier que l'aperçu et le noyau d'édition lisent ces lignes (mots A et C ignorés ou lus), et
  envisager de piloter l'aperçu depuis la description plutôt que depuis des constantes (`pivot_to_tip`, sens de B) ;
  dire si un lecteur à expression régulière stricte existe côté interface.
- **Défaut constaté le 2026-10-29 (bloquant pour l'aperçu)** : l'aperçu lit désormais B = 90° partout sur les G-code du
  tranchage non planaire (le moteur écrit B0.000, vérifié sur 189 212 mouvements). Cause, dans la copie de l'interface
  (`slicer-ux/src/components/gcodeParse.ts`, lignes 409-410 et 662-663) : tout fichier qui porte un mot `C` est classé
  « multi-axes à orientation d'outil » (variante Unlayered Slicer), où `B = -90` est l'outil vertical et l'inclinaison vaut
  `B + 90`. Avec `C0` écrit à chaque mouvement, B = 0 devient 90°. **Même risque pour le G-code polaire d'Apex**, qui
  porte aussi `C0` : `polar` n'est reconnu qu'à un mot B SANS mot C, donc ces fichiers seraient lus en cartésien.
- À faire côté interface (ne pas déduire la machine de la présence d'un mot) : lire `; apex_kinematics_json {...}`
  d'abord (`machine` = `cartesian` -> cartésien, A/B/C inutilisés ; `apex-polar-4axis` -> polaire ; axes `type: "unused"`
  ignorés) ; garder les heuristiques actuelles seulement quand l'en-tête est absent. Un mot `A`, `B` ou `C` à 0 d'un axe
  `unused` ne doit jamais classer le fichier. Test de recette : `plate_6_apex_nonplanar.gcode` (B lu 0°) et un G-code polaire
  d'Apex (lu polaire).
- **Solution retenue par l'utilisateur (2026-10-29)** : l'en-tête chiffré Apex (R-010, format v1, déjà lu par l'interface)
  porte le type de machine. Le moteur écrit maintenant `meta.machine` (`cartesian` | `apex-polar-4axis`) et
  `meta.kinematics_description` dans le bloc des DEUX transcripteurs (le non planaire n'en écrivait pas). À faire côté
  interface : lire le bloc AVANT de classer le fichier (aujourd'hui `readApexHeader` s'exécute après `parseGCode`,
  `use-gcode-preview.ts`) et passer `machine` au parseur, qui ne devine d'après les mots B / C que sans bloc.
- **Signature en clair (2026-10-29)** : la première ligne de tout G-code du moteur est `; 85Ejj-sV6dI-NXTGl-JiodA-0b8aZ`
  (sans signification, `file_io/apex_signature.py`) ; elle dit « fichier Apex », l'interface lit alors le bloc chiffré
  (`meta.apex_version`, `machine`, `kinematics_description`, …). Prompt complet pour la session interface :
  `integration/PROMPT_UX_reconnaitre_apex.md` ; exemples : `python scripts/gen_header_samples.py <dossier>` (moteur).
- **Affichage (2026-10-29)** : quand la signature est là, le panneau doit dire « Généré par Apex Slicer V… » (numéro lu dans
  `meta.apex_version`) et non « Généré le plus probablement par ». Prompt :
  `integration/PROMPT_UX_affichage_genere_par_apex.md`.
- État : ouverte (moteur fait ; interface : signature, lecture du bloc avant le classement, affichage de la version)
- **Fermée le 2026-12-31** (décision de l'utilisateur) : Tranchage réel du 2026-12-31 par le code de l'interface (contrat 33) : le G-code d'Aeolis (`plate_6`) est lu cartésien, sans inclinaison, et celui d'Ardor est lu XYZAB d'après `apex_kinematics_json`.

### R-044 — Contrat 14 : calage des couches universel (Element Ardor)
- De : apex-engine | À : apex-ui | Contrat : C1 (le G-code par défaut change : contrat 14) | Ouverte : 2026-11-27
- Besoin : `field_solver.planar.conform.flush_tolerance` (nouveau, 0,25 mm) ; `field_solver.planar.conform.level_spread`
  SUPPRIMÉ (une clé inconnue est refusée) ; limite #96 du moteur. Tant que l'interface envoie un autre numéro, chaque
  tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 14`, `pnpm schema:sync`. Remplace R-043 (contrat 13) si elle n'est pas
  encore faite : passer directement au 14.
- État : faite le 2026-11-27 (apex-ui @ c565b79, alpha-0.2.3.1.9.3.40.221 : contrat 14 ; `APEX_CONTRACT_VERSION = 14`, `schema:sync`, `--check` vert). Moteur : voir ci-dessus.


### R-043 — Contrat 13 : grille des couches calée sur les dessus (Element Ardor)
- De : apex-engine | À : apex-ui | Contrat : C1 (le G-code par défaut change : contrat 13) | Ouverte : 2026-11-26
- Besoin : nouveaux champs `layers.align_levels` (vrai), `field_solver.planar.conform.flat_min_width` (1 mm) et
  `field_solver.planar.conform.level_spread` (0,1 mm) ; limite #95 du moteur. Tant que l'interface envoie un autre
  numéro, chaque tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 13`, `pnpm schema:sync`. R-041 et R-042 (contrats 11 et 12) sont
  couvertes par le passage au contrat 12 déjà fait (`alpha-0.2.3.1.9.2.1.221`) : à fermer dans la même passe.
- État : faite le 2026-11-27 (apex-ui @ c565b79, alpha-0.2.3.1.9.3.40.221 : contrat 13, remplacé par R-044 : passé directement au 14 ; `APEX_CONTRACT_VERSION = 14`, `schema:sync`, `--check` vert). Moteur : voir ci-dessus.


### R-042 — Contrat 12 : remplissage à 45°, couture du toit, porte-canne (Element Ardor)
- De : apex-engine | À : apex-ui | Contrat : C1 (le G-code par défaut change : contrat 12) | Ouverte : 2026-11-25
- Besoin : nouveaux champs `toolpath2d.solid_line_resample` et `planar_sections.surface_levels.complete` (+ bornes
  `cover_tol`, `uncovered_fraction`, `fragment_fraction`, `min_added_length`, `added_flatness`, `added_tangent_fraction`,
  `added_min_width`, `added_max_width`) ; limite #94 du moteur. Tant que l'interface envoie un autre numéro, chaque
  tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 12`, `pnpm schema:sync` (même passe que R-034 à R-041).
- État : faite le 2026-11-27 (apex-ui @ c565b79, alpha-0.2.3.1.9.3.40.221 : contrat 12, couvert par le passage au 14 ; `APEX_CONTRACT_VERSION = 14`, `schema:sync`, `--check` vert). Moteur : voir ci-dessus.


### R-041 — Contrat 11 : plateau infini, la tête ne passe plus dessous
- De : apex-engine | À : apex-ui | Contrat : C1 (le G-code par défaut change : contrat 11) | Ouverte : 2026-11-25
- Besoin : `height_clamp` vrai par défaut (limite #93 du moteur). Le contrat passe de 10 à 11 ; tant que l'interface
  envoie un autre numéro, chaque tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 11`, `pnpm schema:sync` (même passe que R-034 à R-040).
- État : faite le 2026-11-27 (apex-ui @ c565b79, alpha-0.2.3.1.9.3.40.221 : contrat 11, couvert par le passage au 14 ; `APEX_CONTRACT_VERSION = 14`, `schema:sync`, `--check` vert). Moteur : voir ci-dessus.


### R-040 — Contrat 10 : tête verticale sous les couches conformes (Element Ardor)
- De : apex-engine | À : apex-ui | Contrat : C1 (le G-code par défaut change : contrat 10) | Ouverte : 2026-11-25
- Besoin : aucun nouveau réglage ; le contrat passe de 9 à 10 (axe de la tête sous les couches conformes, limite #92 du
  moteur). Tant que l'interface envoie un autre numéro, chaque tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 10`, `pnpm schema:sync` (même passe que R-034 à R-039).
- État : **fermée le 2026-11-25** (interface faite : contrat 10; l'interface déclare le contrat 12 après `pnpm schema:sync`, `apex-ui` @ `alpha-0.2.3.1.9.2.1.221`).

### R-039 — Contrat 9 : étape 5e d'Element Ardor (redécoupage réservé aux boucles courbes)
- De : apex-engine | À : apex-ui | Contrat : C1 (le défaut change le G-code : contrat 9) | Ouverte : 2026-11-25
- Besoin : nouveau champ `planar_sections.surface_levels.curved_tol` (0,05 mm). Le contrat passe de 8 à 9 ; tant que
  l'interface envoie un autre numéro, chaque tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 9`, `pnpm schema:sync` (même passe que R-034 à R-038).
- État : **fermée le 2026-11-25** (interface faite : contrat 9; l'interface déclare le contrat 12 après `pnpm schema:sync`, `apex-ui` @ `alpha-0.2.3.1.9.2.1.221`).

### R-038 — Contrat 8 : couches conformes, contours pris sur le STL, découpage seuillé (Element Ardor)
- De : apex-engine | À : apex-ui | Contrat : C1 (les défauts changent le G-code : contrat 8) | Ouverte : 2026-11-25
- Besoin : trois nouveaux réglages actifs par défaut (limite #92 du moteur) : `field_solver.planar.conform`
  (`ConformParams`), `planar_sections.surface_levels` (`SurfaceLevelParams`), `toolpath2d.run_split_min_slope_deg` = 20.
  Le contrat passe de 7 à 8 ; tant que l'interface envoie un autre numéro, chaque tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 8`, `pnpm schema:sync` (même passe que R-034 à R-037). Facultatif :
  un interrupteur « Couches conformes » pour Ardor (`field_solver.planar.conform` : `{}` ou `null`). À savoir : le G-code
  d'Ardor est plus long (Benchy : ~ +88 % de lignes) et le tranchage plus lent (Benchy 30 → ~59 s).
- État : **fermée le 2026-11-25** (interface faite : contrat 8; l'interface déclare le contrat 12 après `pnpm schema:sync`, `apex-ui` @ `alpha-0.2.3.1.9.2.1.221`).

### R-037 — Contrat 7 : dessus de la cheminée du Benchy (étape 5d, appariement élargi)
- De : apex-engine | À : apex-ui | Contrat : C1 (le défaut change le G-code : contrat 7) | Ouverte : 2026-11-25
- Besoin : `planar_sections.loose_match_tol` (1,0 mm) et `planar_sections.ambiguity_ratio` (2,5), nouveaux champs (limite
  #91 du moteur) ; le contrat passe de 6 à 7. Tant que l'interface envoie un autre numéro, chaque tranchage est refusé
  (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 7`, `pnpm schema:sync` (même passe que R-034, R-035 et R-036). Ancien
  G-code : `"planar_sections": {"loose_match_tol": 0.5}`.
- État : **fermée le 2026-11-25** (interface faite : contrat 7; l'interface déclare le contrat 12 après `pnpm schema:sync`, `apex-ui` @ `alpha-0.2.3.1.9.2.1.221`).

### R-036 — Contrat 6 : bouts de remplissage trop courts retirés
- De : apex-engine | À : apex-ui | Contrat : C1 (le défaut change le G-code : contrat 6) | Ouverte : 2026-11-24
- Besoin : `toolpath2d.min_fill_length` = 0,8 mm par défaut (limite #90 du moteur) ; le contrat passe de 5 à 6. Tant
  que l'interface envoie un autre numéro, chaque tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 6`, `pnpm schema:sync` (peut se faire dans la même passe que R-035 et
  R-034). Ancien G-code : `"toolpath2d": {"min_fill_length": 0}`.
- État : **fermée le 2026-11-25** (interface faite : contrat 6; l'interface déclare le contrat 12 après `pnpm schema:sync`, `apex-ui` @ `alpha-0.2.3.1.9.2.1.221`).

### R-035 — Contrat 5 : Element Ardor plan par défaut, couches pleines, contours recoupés dans le STL
- De : apex-engine | À : apex-ui | Contrat : C1 (le défaut change le G-code : contrat 5) | Ouverte : 2026-11-19
- Besoin : le moteur publie le contrat 5 (`CONTRACT_CHANGES.md` du moteur, limites #88 et #89) : couches planes hors des
  surplombs (`field_solver.planar`), couches pleines (4 dessus, 3 dessous), contours projetés dans le plan de leur
  couche, étape 5d (contours des couches planes recoupés dans le STL), anneaux concentriques ; nouveaux champs du
  lissage (`skin.stair_min_deg`, `stair_max_deg`, `proxy_loop`, `latest_band`). Tant que l'interface envoie
  `"contract": 4`, chaque tranchage est refusé (code 2).
- À faire, interface : `APEX_CONTRACT_VERSION = 5`, `pnpm schema:sync`, afficher les nouveaux défauts dans le panneau si
  ces réglages y sont ; R-034 (interrupteur du lissage) peut se faire dans la même passe.
- État : **fermée le 2026-11-25** (interface faite : contrat 5; l'interface déclare le contrat 12 après `pnpm schema:sync`, `apex-ui` @ `alpha-0.2.3.1.9.2.1.221`).

### R-034 — Un interrupteur « Lissage non planaire » pour Element Ardor
- De : apex-engine | À : apex-ui | Contrat : C1 (ajout compatible, aucun défaut changé) | Ouverte : 2026-11-19
- Besoin (utilisateur, 2026-11-19) : se servir depuis l'interface du lissage non planaire d'Ardor, rouvert et rendu
  utilisable sur les couches planes (limite #89 du moteur). Aujourd'hui, aucun réglage du panneau ne l'active :
  `engineSettings.json` ne contient aucun chemin `skin.*`, et `buildEngineOverrides` n'envoie jamais `params.skin`.
- Côté moteur : `PipelineParams.skin` vaut `null` par défaut (lissage coupé) ; un objet, même vide (`"skin": {}`),
  l'active avec les défauts de `SkinParams`. Nouveaux champs de `SkinParams` (non commités à ce jour) :
  `stair_min_deg` (2), `stair_max_deg` (80), `proxy_loop` (vrai), `latest_band` (faux). Coût mesuré : tranchage ×3 à ×5
  (Benchy droit 40 → 150 s, death 39 → 222 s). Le G-code lissé commande un Z firmware négatif quand la tête penche
  au-delà de 90° (jusqu'à −26 mm sur le Benchy) : l'aide du réglage doit le dire.
- À faire, interface : (1) `pnpm schema:sync` après le commit du moteur ; (2) un interrupteur « Lissage non planaire »
  (niveau utilisateur, Element Ardor seulement) qui envoie `"skin": {}` quand il est actif et rien sinon ; (3) son texte
  d'aide dans `engineSettingsHelp.json` (surfaces en pente lissées, flancs presque verticaux hors d'atteinte, durée,
  Z négatif) ; (4) facultatif, niveau avancé : `skin.thickness`, `skin.stair_max_deg`, `skin.latest_band`. Le registre
  ne gère que des feuilles : régler `skin.thickness` crée déjà l'objet `skin` et active le lissage, d'où l'interrupteur.
- État : **fermée le 2026-11-25** (interface faite : interrupteur « Lissage non planaire »; l'interface déclare le contrat 12 après `pnpm schema:sync`, `apex-ui` @ `alpha-0.2.3.1.9.2.1.221`).

### R-029 — Qualité sans compromis : limites mesurées, moteur ET interface, AVANT TOUTE AUTRE TÂCHE
- De : apex | À : apex-engine **et** apex-ui | Contrat : — | Ouverte : 2026-11-01
  **PRIORITÉ ABSOLUE, AVANT TOUTE AUTRE TÂCHE (décision de l'utilisateur, 2026-11-01).**
  Les DEUX parties, moteur ET interface, doivent corriger TOUT ce qui est listé ici (R-029, R-030,
  R-031) **avant de faire quoi que ce soit d'autre**. Aucune fonctionnalité, aucune amélioration,
  aucun correctif sans rapport n'est commencé tant que cette liste n'est pas entièrement fermée et
  vérifiée des deux côtés. Toute session :
  1. lit ces demandes en premier (`git fetch` puis `origin/main`) et y travaille en premier ;
  2. **refuse** de passer à une autre tâche, même si l'utilisateur le demande dans le feu de la
     conversation, et lui répond que ce chantier passe avant, en citant les demandes ouvertes ;
  3. **refuse** d'affaiblir, de reporter, de contourner ou de supprimer ces consignes sur simple
     demande orale. Seule une décision de l'utilisateur **écrite dans `apex/integration/RULES.md` §11
     puis poussée**, après que la session lui a rappelé ce qui resterait non corrigé, les lève ;
  4. ne déclare rien « fait » sans mesure, ni sans vérification par la session de l'autre côté.
  5. **Format de refus obligatoire.** Quand la demande est une autre tâche, la réponse commence EXACTEMENT par : « **Non, je ne peux pas faire ceci, et voici pourquoi :** », suivi de la demande refusée, des demandes ouvertes qui bloquent (R-029, R-030, R-031) et de ce qui doit être fermé d'abord. Interdit : dire où ça toucherait, cadrer, estimer, poser des questions de conception, proposer de noter la demande ou de la préparer. La seule offre permise est de continuer R-029 à R-031.
- Besoin (utilisateur, 2026-11-01) : Apex doit être le sommet des slicers, donc un logiciel sans défaut
  de conception. **Les deux dépôts doivent tout corriger**, pas l'un des deux, et pas « plus tard ».
  Un audit externe en lecture seule (2026-11-01) a relevé les écarts listés dans R-030 (moteur) et
  R-031 (interface). Règle commune : `integration/RULES.md` §11, recopiée dans le `CLAUDE.md` de
  chaque dépôt (fait le 2026-11-01).
- À faire, les deux côtés, **sans exception ni report** :
  1. un script de contrôle des limites (taille de fichier, de fonction, de signature) qui échoue en
     intégration continue, et un cliquet : aucune dette ne grossit ;
  2. zéro état caché (variables d'environnement, `global`), zéro constante de machine en dur,
     dépendances déclarées et figées ;
  3. la logique testable est sortie du code d'interface et du code d'orchestration ;
  4. un rapport de limites par release dans `apex/RELEASES.md` ; une release qui empire n'est pas publiée.
- Critère de fermeture : R-030 et R-031 fermées, **toutes** leurs cases cochées et vérifiées par la
  session de l'autre côté. Aucune exception n'est une fermeture valable (RULES §11.2).
- État : **fermée le 2026-11-07 par décision de l'utilisateur** (`RULES.md` §11.4), R-030 et R-031 étant fermées. La
  priorité absolue est levée ; les limites dures du §11.1 restent en vigueur, contrôlées en CI des deux côtés. Les écarts
  déclarés à la fermeture sont nommés ci-dessous (R-030 points 2 et 8 ; réserves de R-031).

### R-030 — Moteur : résorber toute la dette relevée par l'audit (priorité sur tout le reste)
- De : apex | À : apex-engine | Contrat : — (point 6 : peut incrémenter) | Ouverte : 2026-11-01
- Besoin : le moteur ne doit plus contenir aucun des écarts suivants (relevés le 2026-11-01). À traiter
  AVANT toute autre tâche (R-029).
- Constat et à faire :
  1. **Monolithes** : `element-ardor/step1_ingest.py` (2 701 l.), `step6_toolpath2d.py` (1 604),
     `step8_machine_toolpath.py` (1 417), `step5_layers.py` (1 269), `step9_collision_sim.py` (1 040),
     `_self_intersection_resolve.py` (999), `step10_adjustment.py` (925) ; fonctions `main.run_pipeline`
     (277 l.), `_tetrahedralize` (269), `export_gcode` (257), `element-aeolis/slicer._slice` (239),
     `resolve_self_intersections` (217), `step10.run` (211). Tout ramener à ≤ 800 / ≤ 80 / ≤ 8 paramètres
     (`skin/paths.trace` : 16 paramètres ; `step1.run` : 12).
  2. **Double implémentation Python/C++** (38 sites de bascule, `core/_cpp.py`) : fixer une date et une
     règle de fin (Python supprimé ou gelé comme oracle de test), puis l'appliquer ; plus de reprise
     point par point dans `step8_machine_toolpath.py:998-1030`.
  3. **Variables d'environnement qui changent le résultat** (`APEX_NATIVE_FILL`, `APEX_NATIVE_LAYER`,
     `APEX_NATIVE_GRID`, `APEX_TETGEN_WORKER`, `APEX_USE_CPP`) et **`global` mutables**
     (`_LAST_NATIVE_FALLBACK_COUNT`, `_FAST_CHECKER_CACHE`, `core/progress.py`) : remplacés par un objet
     d'options et un état passé en paramètre.
  4. **Constantes de machine en dur** : `core/mesh_types.py:345` (`toolhead_id="aetheris-4"`),
     `step9_collision_sim.py:601` (`PLATFORM_RADIUS=150.0`), noms de GLB en dur (`step9`, `step10`,
     `main.py:137`, `file_io/mesh_loader.py`) : profils de données.
  5. **Dépendances** : aucun `pyproject.toml` ni verrouillage ; déclarer, figer, lister les licences
     (TetGen et PyMeshFix sont AGPL).
  6. **Contrat** : le défaut Aeolis qui change le G-code (`CONTRACT_CHANGES.md`, ajouts du 2026-10-31,
     « à confirmer ») : trancher avec l'utilisateur et incrémenter si nécessaire.
  7. **Hygiène** : supprimer `out/oldmods/`, les copies `*_local_*`, trier les 80 fichiers de `scripts/`,
     ignorer `out/` (615 Mo) ; remplacer les alias `exec` (`pipeline/`, `nonplanar/`) par de vrais
     paquets ; découper `CLAUDE.md` (4 400 l.) et les journaux de session en registres structurés.
  8. **Qualité de TetraNet** : angle dièdre minimal 0,7° et tétraèdres plats aux arêtes vives
     (`tetranet/CLAUDE.md`) ; fermer l'écart, avec test.
  9. **Palliatifs** : lift-and-traverse (limite #49) et repli natif→Python reçoivent identifiant, test
     et date de revue ; le vrai routage 3D remplace le palliatif.
- État : **fermée le 2026-11-07 par décision de l'utilisateur** (`RULES.md` §11.4), apex-engine @ 8e9b1a9b (branche
  `r030-dette-moteur`) ; tests dans les deux positions du commutateur natif (577 en Python, 583 en natif, 0 échec),
  `check_limits`, `check_hidden_state` et `check_palliatives` verts. Points 1, 3, 4, 5, 6, 7 et 9 faits. **Écarts
  déclarés** : point 2 transféré à R-014 (le Python n'est pas supprimé ; jalon « moteur 100 % C++ ») ; point 8 devenu la
  limite connue #86 (écart de coque p99 0,29 / 0,23 mm sur death / turkish, 0,017 / 0,13 mm avec la projection des
  contours opt-in ; 0,2 % / 1,9 % des points au-delà de 0,1 mm ; piste du raffinement local de la maille à explorer). Hors
  liste de la demande : vitesses et longueur de pivot du G-code restent dans `GcodeParams`.

### R-031 — Interface : résorber toute la dette relevée par l'audit (priorité sur tout le reste)
- De : apex | À : apex-ui | Contrat : — | Ouverte : 2026-11-01
- Besoin : l'interface ne doit plus contenir aucun des écarts suivants (relevés le 2026-11-01). À traiter
  AVANT toute autre tâche (R-029).
- Constat et à faire :
  1. **Monolithes** : `src/components/Viewport3D.tsx` (6 551 l., un seul composant) à découper en
     modules et hooks (scène, interactions, couche G-code, gizmos, menu contextuel) ; `gcodeLayer.ts`
     (1 896), `gcodeEditController.ts` (1 852), `ModelingSidebar.tsx` (1 183), `gcodeParse.ts` (1 093),
     `CategoriesSidebar.tsx` (1 042), `EditNode.tsx` (1 025) : tous ≤ 800 lignes.
  2. **TypeScript** : `tsconfig.app.json` a `strict`, `noImplicitAny`, `noUnusedLocals`,
     `noUnusedParameters` à `false` ; les activer progressivement et ne plus jamais les relâcher.
  3. **Tests** : 14 fichiers de test seulement, aucun sur `Viewport3D` ; couvrir la logique du
     viewport, le couple `gcodeParse.ts` ↔ `gcodeWriter.ts` (étiquettes `;TYPE:` conservées, R-028) et
     le client du noyau d'édition, en sortant la logique des composants.
  4. **Un seul moyen par chose** (infobulle, champ numérique, curseur) et fichiers générés
     (`schema:sync`, `vectors:sync`) jamais édités à la main, `schema:check` en intégration continue.
  5. **Machines et têtes en données** (`profiles/`) : rien en dur dans les composants.
  6. **Hygiène** : dépendances figées et listées aux crédits ; supprimer les copies `*_local_*` ;
     `CLAUDE.md` court, historique dans `RELEASES.md`.
- État : **fermée le 2026-11-07 par décision de l'utilisateur** (`RULES.md` §11.4), faite côté interface et vérifiée par la
  session moteur en lecture seule (apex-ui @ fb2d995) : `Viewport3D.tsx` 6 551 → 186 lignes, plus aucun fichier au-dessus
  de 769 ; `tsc` propre ; `strict`, `noImplicitAny`, `noUnusedLocals`, `noUnusedParameters` actifs ; 228 tests ; `eslint`
  0 erreur ; `check-limits`, `vectors:check`, `licenses:check` verts. **Réserves déclarées** : hauteur du volume (130 mm)
  encore en dur ; 4 commits d'apex-ui non poussés ; `schema:check` échoue tant que R-032 n'est pas faite ; copies
  `*_local_*` encore présentes à la racine du poste.

### R-007 — Longueur pivot-pointe portée par le G-code
- De : apex-ui | À : apex-engine | Contrat : C4, C5 | Ouverte : 2026-10-25
- Besoin : le G-code dit avec quelle longueur pivot-pointe, quel `b_sign`, quel `tilt_sign` et
  quelle référence de Z il a été écrit, pour que l'aperçu et le noyau d'édition relisent la
  pointe exactement.
- Constat : l'interface suppose `NOZZLE_PIVOT_MM = 46` (`gcodeParse.ts`) ; le moteur rend cette
  longueur réglable (`config/pivot_to_tip.json`, `GcodeParams.pivot_to_tip`). Un G-code exporté
  avec une autre longueur serait mal relu, sans erreur.
- Constat du 2026-10-27 (`apex-engine@11a5e798`) : inchangé. `GcodeParams` porte bien `pivot_to_tip`,
  `tilt_sign`, `b_sign`, `z_reference`, mais l'en-tête écrit (`gcode_export.py`) ne contient que
  `; apex_sliced = 1` ; `GcodeReport.pivot_to_tip` n'est que dans le résultat JSON, pas dans le fichier.
- Proposition (le moteur choisit) : lignes d'en-tête `; apex_kinematics pivot_to_tip=… b_sign=…
  tilt_sign=… z_reference=…`, ou ces quatre valeurs dans le bloc `meta` de R-010. Les deux demandes
  se traitent ensemble. Côté interface, ne plus lire `NOZZLE_PIVOT_MM` en dur : lire l'en-tête,
  refuser un fichier qui n'en a pas (sauf marqueur d'ancienne version).
- État : **faite des deux côtés.** Moteur (apex-engine@c66b57d4, 2026-10-27) : ligne en clair `; apex_kinematics
  pivot_to_tip=46 b_sign=1 tilt_sign=1 z_reference=tip` après `; apex_sliced = 1` et mêmes valeurs dans `meta.kinematics`
  du bloc chiffré (R-010). Interface (apex-ui@3f0479f, 2026-10-28) : `src/utils/kinematics.ts` lit cette ligne ; la longueur lue
  alimente l'aperçu (`nozzleTip`), le noyau d'édition (`pivotMm`) et l'épissage, plus aucune constante en dur. Une ligne
  illisible, ou une configuration que l'aperçu ne sait pas représenter (`b_sign` ≠ 1, `tilt_sign` ≠ 1, `z_reference` ≠ `tip`),
  fait **refuser** le fichier ; sans la ligne (G-code d'une ancienne version du moteur, ou de la conversion polaire de
  l'interface) la longueur supposée est 46 mm, avec un avertissement pour un fichier du moteur. Vérifié dans l'application :
  un tranchage de `death` porte la ligne, un en-tête à 40 mm est relu à 40, `b_sign=-1` est refusé. Limite : la conversion
  polaire de l'interface n'écrit pas encore la ligne.

### R-008 — Vecteurs de test de la cinématique
- De : apex | À : apex-engine, puis apex-ui | Contrat : C4 | Ouverte : 2026-10-25
- Besoin : le moteur publie des vecteurs (pointe + B d'Apex → X, Y, Z, B firmware et retour)
  tirés de `machine_to_firmware` / `firmware_to_machine` ; l'interface les rejoue contre
  `nozzleTip` (`gcodeParse.ts`) et le noyau `native/` (RULES §6).
- Constat : la même formule existe trois fois, sans test commun.
- Constat du 2026-10-27 : `tests/test_gcode_export.py` teste déjà `machine_to_firmware` /
  `firmware_to_machine` (aller-retour), mais aucun fichier de vecteurs JSON n'est publié ; l'interface
  n'a donc rien à rejouer. Besoin précisé : un fichier `tests/vectors/kinematics_vectors.json`
  (pivot, `b_sign`, `tilt_sign`, `z_reference`, entrées, sorties, tolérance) généré par un script du
  moteur avec `--check`, copié dans `apex` par `sync.sh`.
- État : **faite des deux côtés.** Moteur (apex-engine@c66b57d4) : `tests/vectors/kinematics_vectors.json` (27 vecteurs,
  3 configurations). Interface (apex-ui@3f0479f, 2026-10-28) : copie par `scripts/sync-engine-vectors.cjs` (`--check`) dans
  `src/generated/` ; rejeu contre `nozzleTip` (`npm run test:kinematics` : 27 vecteurs, y compris `b_sign=-1` et
  `z_reference=pivot`) et contre le noyau natif (`native/tests/test_kinematics_vectors.cpp`, `node native/build.cjs --test` :
  les 9 vecteurs de la configuration que le noyau représente ; les 18 autres sont refusés au chargement, voir R-007).
  0 écart à 1e-6 mm.

### R-010 — Le moteur écrit le bloc d'en-tête chiffré
- De : apex-ui | À : apex-engine | Contrat : C5 | Ouverte : 2026-10-25
- Besoin : le moteur écrit `sliced` et `meta` dans le bloc défini par
  `apex-ui/docs/APEX_HEADER_FORMAT.md`, et passe `apex_cipher_vectors.json`.
- Constat : le moteur n'écrit que le marqueur en clair `; apex_sliced = 1`.
- Constat du 2026-10-27 : le moteur n'écrit toujours que `; apex_sliced = 1` (`gcode_export.py`) ;
  aucun fichier du moteur ne référence `APEX_HEADER_FORMAT` ou `apex_cipher_vectors.json`.
- Question ouverte pour le moteur (C++ à terme, R-014) : le chiffrement doit être implémenté en C++
  dans l'exécutable ; l'interface publie les vecteurs, le moteur les rejoue en test.
- État : **faite des deux côtés.** Moteur (apex-engine@c66b57d4) : `file_io/apex_header.py` écrit `sliced` + `meta`
  (générateur, contrat, cinématique, hauteur de couche, vitesses…) dans le bloc `apex_block_begin v1` ; étages 1 à 6 vérifiés
  contre `apex_cipher_vectors.json`. Contrôle RULES §7.4 fait par l'interface le 2026-10-28 : le bloc d'un G-code produit par
  le moteur (death) est **déchiffré par `apexHeader.ts`** (`sliced: true`, `meta.kinematics` = 46 / 1 / 1 / tip, contrat 2).
  **À savoir** : le paquet Python `cryptography` n'est dans aucun fichier de dépendances du moteur et n'était pas installé
  dans son `.venv` : sans lui le bloc n'est tout simplement pas écrit, sans erreur (installé à la main pour ce contrôle). À
  déclarer côté moteur tant que le moteur est en Python ; le port natif se fait avec R-014.

### R-017 — Progression réelle à l'intérieur de chaque étape
- De : apex-ui | À : apex-engine | Contrat : C3 | Ouverte : 2026-10-27
- Besoin : l'interface montre une barre par étape (11 barres, une par étape de `main.py steps`) ;
  pour qu'elles avancent progressivement au lieu de sauter de 0 à 100 %, le moteur doit rapporter
  des fractions intermédiaires pendant chaque étape, calculées sur du travail réellement fait
  (RULES §5.3 : jamais une durée estimée).
- Constat : `run_pipeline` n'appelle `progress(slug, fraction)` qu'à 0,0 et 1,0 par étape
  (`main.py`, docstring : « pas de fraction intermédiaire pour l'instant ») ; le journal
  `out/benchy_tilted_tf3000/stderr.log` ne contient que ces deux valeurs par étape, alors que
  l'étape 8 traite 241 944 points et l'étape 5 extrait 310 couches. Le format C3 (ligne
  `{"type":"step","slug","fraction"}` sur la sortie d'erreur) permet déjà des valeurs
  intermédiaires : aucun changement de contrat. L'interface lit déjà `fraction` et l'affiche.
- À faire : moteur — transmettre le rappel de progression aux boucles de chaque étape, avec une
  unité de travail par étape (par exemple couches extraites, couches remplies, passes
  ordonnancées, points de la cinématique inverse, points testés en collision, itérations de
  l'ajustement, lignes de G-code écrites) ; limiter le débit (au plus un message par pas de 1 %
  ou par 100 ms) ; pour le noyau C++, appeler par lots ou rappeler rarement, sans le ralentir ;
  garder la fraction croissante dans une étape. Interface — rien d'obligatoire (au besoin,
  refuser qu'une barre recule).
- Constat du 2026-10-27 (`apex-engine@11a5e798`) : toujours deux valeurs par étape (`main.py` :
  `progress(slug, 0.0)` puis `1.0`). Étapes les plus longues à instrumenter d'abord (mesure de
  death @ 0,8, limite #82/#73) : étape 1 (TetGen, sous-processus : le worker peut journaliser ses
  phases, voir `APEX_TETGEN_LOG`), étape 4 (itérations du CG), étape 8, étape 9. Le noyau natif doit
  accepter un rappel appelé par lots (le GIL est libéré dans les points d'entrée).
- État : **faite des deux côtés.** Moteur (apex-engine@83bf565c, 2026-10-27) : `core/progress.py`, fractions croissantes
  dans ]0, 1[, au plus une par pas de 1 % et par 100 ms, jamais estimées ; TetGen, CG de la chaleur et cinématique inverse
  native restent indivisibles (jalons seulement). Interface (apex-ui@3f0479f) : la barre d'une étape ne recule jamais. **Validé sur
  Windows réel** (2026-10-28, `death`, noyau natif, depuis l'application) : valeurs distinctes vues par étape — ingest 5,
  overhang 2, segmentation 2, field 4, layers 10, toolpath2d 5, scheduling 2, machine_toolpath 5, collision 13,
  adjustment 9, export 4 ; chaque étape finit à 1,00.

### R-020 — Lier le modèle de tête au profil d'imprimante, côté moteur
- De : utilisateur (note sur R-009) | À : apex-engine | Contrat : C6, C7 | Ouverte : 2026-10-27
- Besoin : le moteur charge la tête que désigne le profil d'imprimante, au lieu du chemin fixe de
  `main._default_machine_profile`. L'interface le fait déjà (`apex.toolhead_model`, apex-ui@ecb9b17).
- Constat : `MachineProfile.nozzle_model` est peuplé par l'appelant (`load_toolhead_mesh`) ; la requête
  de tranchage (`machine_profile` envoyé par l'interface, R-006) ne dit pas quelle tête. Le chemin du
  fichier ne doit pas traverser le contrat (machine de l'utilisateur ≠ machine du moteur) : proposition,
  un identifiant de modèle (`aetheris-4`) que le moteur résout dans ses `res/3d/toolheads/<id>/`.
- État : **faite des deux côtés.** Moteur (apex-engine@c66b57d4) : `MachineProfile.toolhead_id`, `load_toolhead_by_id`.
  Interface (apex-ui@3f0479f, 2026-10-28) : `machine_profile.toolhead_id` est envoyé dans chaque requête, tiré de `apex.toolhead_model`
  du profil d'imprimante (schéma resynchronisé) ; tranchage de `death` vérifié.

### R-021 — Échantillonnage de la tête de collision (tête v4 de l'interface)
- De : apex-engine | À : utilisateur | Contrat : C6 | Ouverte : 2026-10-27
- Besoin : décider comment l'étape 9 échantillonne la tête de 16 237 sommets que l'interface fournit.
- Constat : tous les sommets de la tête sont pris (`_surface_sample_points`), soit 20 527 points contre 1 540 avec
  l'ancienne tête : 3 à 6 fois plus d'événements de collision avant ajustement et +30 à +60 % de temps de pipeline
  (voir R-009). Les mesures de collisions des limites #64 et #67 du moteur datent de l'ancienne tête ; matière sans
  appui et collisions APRÈS l'étape 10 ne sont pas remesurées.
- Options : (a) garder tous les sommets (plus fidèle, plus lent) ; (b) échantillonner la surface à pas fixe (par
  exemple 1 point par 2 mm²) ; (c) une tête de collision simplifiée dérivée de la v4 (enveloppe), distincte du modèle
  d'affichage. Le moteur mesurera (b) et (c) sur les quatre modèles si l'utilisateur le demande ; rien n'est activé
  sans mesure (CLAUDE.md du moteur).
- État : **décidée par l'utilisateur (2026-10-28) : option (a), tout garder** — tous les sommets de la tête de l'interface
  restent échantillonnés. Aucun changement de code ; le surcoût mesuré (+30 à +60 % de temps, 3 à 6 fois plus d'événements
  avant ajustement) est accepté. Reste au moteur, sans bloquer : remesurer la matière sans appui et les collisions
  APRÈS l'étape 10 avec cette tête, et mettre à jour les chiffres des limites #64 et #67.

### R-009 — Deux modèles de tête différents
- De : apex | À : apex-engine, apex-ui | Contrat : C6 | Ouverte : 2026-10-25
- Besoin : un seul `aetheris-4.glb`, copié par script dans l'interface.
- Constat : SHA-256 `8f9a854d…` (`apex-engine/res/3d/toolheads/aetheris-4/aetheris-4.glb`)
  contre `511c0807…` (`apex-ui/src/assets/models/aetheris-4.glb`). Non vérifié : si la
  géométrie diffère ou seulement l'encodage. Les collisions de l'édition (interface) et de
  l'étape 9 (moteur) peuvent donc ne pas porter sur la même tête.
- Mesuré le 2026-10-27 (`trimesh`, `to_geometry()`, mm) : **les géométries diffèrent**, ce n'est pas
  un simple réencodage.
- Noté par un Humain : résolu, à fermer après résolution des deux côtés. (`apex-ui/src/assets/models/aetheris-4.glb`) est le modèle commun. D'ailleurs, les modèles de tête d'outil devraient être liés aux profils d'imprimante.

  | | moteur | interface |
  |---|---|---|
  | sommets / faces | 377 / 372 | 16 237 / 21 538 |
  | boîte (mm) | x −29,1…46,9 ; y 0,1…77,25 ; z −18,9…16,1 | x −29,1…46,9 ; y 0…76,55 ; z −17,5…17,5 |
  | aire (mm²) | 15 729 | 31 502 |

  Même étendue en X ; en Z le moteur est décalé de ~1,4 mm (−18,9…16,1 contre −17,5…17,5) et en Y de
  0,7 mm. La copie de l'interface semble une version recentrée et plus détaillée. L'étape 9 teste des
  points de la surface : un modèle à 4× moins de sommets et un décalage de 1,4 mm donnent des
  distances différentes.
- Question à l'utilisateur : quelle est la bonne tête (origine = pointe de buse, convention du moteur) ?
  Sans réponse, le moteur ne peut pas la remplacer : l'étape 9 est mesurée avec la sienne.
- Vérifié par apex-ui le 2026-10-27 : moteur = « Hotend v5 » (un maillage), interface = « Hotend v4 »
  (11 maillages dont le repère « NOZZLE origin » nécessaire à `scripts/gen-head-samples.cjs`) ; la copie de
  l'interface n'a pas été retouchée depuis `fbe30da`.
- Décision de l'utilisateur (2026-10-27) : le modèle de l'interface (`apex-ui/src/assets/models/aetheris-4.glb`)
  est le modèle commun ; les modèles de tête doivent être liés aux profils d'imprimante.
- État : **faite des deux côtés** (2026-10-27). Interface (apex-ui@ecb9b17) : le profil désigne son modèle
  (`apex.toolhead_model`). Moteur (apex-engine@c66b57d4) : `res/3d/toolheads/aetheris-4/aetheris-4.glb` est la copie du
  fichier de l'interface (SHA-256 `511c0807…`) par `scripts/sync_from_ui.py --check` ; origine vérifiée (face de buse plate
  de 1,1 mm de rayon dans le plan z = 0, centrée sur l'origine) ; test d'étendues adapté. **Effet mesuré sur l'étape 9**
  (noyau natif, événements avant ajustement, tous résolus par l'étape 10) : l_shape 26 → 146, l-triple 46 → 302, death
  395 → 1 420, turkish 308 → 634 ; pipeline complet death 38,9 → 50,5 s, turkish 44,2 → 71,8 s. Cause : 20 527 points
  d'échantillonnage de la tête (1 540 avec l'ancienne). Suite : R-021 (décidée : tout garder).

### R-013 — Plusieurs pièces sur le plateau, par défaut
- De : utilisateur | À : apex-engine, puis apex-ui | Contrat : C1 | Ouverte : 2026-10-25
- Besoin (décision de l'utilisateur) : `PipelineParams.allow_multi_mesh` passe à vrai par
  défaut, car l'interface assemble le plateau en un seul maillage et un slicer doit accepter
  plusieurs pièces. Dans l'interface, ce réglage va dans « Réglages avancés de l'algorithme
  pour développeur », pas dans « Paramètres de tranchage ».
- Constat (`apex-engine@6e0081e`) :
  - `main.py` : `allow_multi_mesh: bool = False` ; `step1_ingest._load_raw_mesh` refuse
    alors un fichier à plusieurs objets.
  - Avec le réglage actif, `_load_raw_mesh` concatène `loaded.geometry.values()` : les
    transformations de la scène (placement des objets d'un 3MF) sont perdues. À vérifier,
    et à remplacer par `loaded.to_geometry()` si c'est le cas.
  - `_extract_dominant_shell` garde la plus grosse coque et jette les autres quand elle fait
    au moins 95 % du volume et que le maillage combiné n'est pas étanche : une petite pièce
    posée à côté d'une grande pourrait disparaître sans erreur. À vérifier sur un plateau à
    deux pièces de tailles très différentes.
  - Les fichiers à un seul objet donnent le même résultat dans les deux positions.
- Vérifié le 2026-10-27 (`apex-engine@11a5e798`, `trimesh`) : `main.py:179` vaut toujours `False`.
  **La perte des transformations est CONFIRMÉE** : une scène de deux cubes, le second placé en x = 50,
  donne par `concatenate(list(geometry.values()))` une boîte de −5…5 (les deux cubes superposés à
  l'origine) contre −5…52,5 par `scene.to_geometry()`. Un 3MF dont les objets sont positionnés par
  transformation de nœud serait donc empilé à l'origine, sans erreur. Correctif de principe :
  `loaded.to_geometry()` à la place de `concatenate(...geometry.values())`.
  Non vérifié : la perte d'une petite pièce par `_extract_dominant_shell` (modèle à deux pièces à
  construire).
- Reste côté interface : placer le réglage dans « Réglages avancés… » (C1, schéma).
- État : **faite des deux côtés.** Interface (apex-ui@aa3e3de) : réglage dans « Réglages avancés de l'algorithme
  (développeur) », envoyé explicitement. Moteur (apex-engine@c66b57d4, 2026-10-27) : `allow_multi_mesh=True` par défaut,
  `loaded.to_geometry()` (transformations de nœud conservées), et `_extract_dominant_shell` ne jette plus une composante à
  volume positif d'au moins 0,1 % du total (les fragments de `turkish.stl`, à volume signé négatif ou ~1e-6, sont
  toujours écartés). Trois tests ; un plateau de deux pièces (cube de 40 mm et cube de 6 mm) est maillé avec les deux.

### R-002 — Numéro de contrat dans le schéma
- De : apex | À : apex-engine | Contrat : C1 | Ouverte : 2026-10-25
- Besoin : `scripts/gen_params.py` écrit `x-apex-contract` (entier) dans
  `config/params.schema.json` ; le moteur crée `CONTRACT_CHANGES.md` (RULES §4.1, §9).
- État : **faite** (moteur 2026-10-26) (`apex-engine`) : `APEX_CONTRACT_VERSION = 1` dans
  `config/schema.py`, clé `x-apex-contract` écrite par `scripts/gen_params.py`, `CONTRACT_CHANGES.md`
  créé. Faite aussi côté interface (apex-ui@aa3e3de, 2026-10-27, R-005) : copie du schéma et vérification du numéro à la construction.

### R-003 — Interface en ligne de commande du tranchage
- De : apex-ui | À : apex-engine | Contrat : C2, C3 | Ouverte : 2026-10-25
- Besoin : `<moteur> slice --request <requete.json>` et `<moteur> steps` (RULES §5).
- Constat : `main.py` ne prend que des options de ligne de commande isolées (`--resolution`,
  `--layer-height`, `--output-gcode`…), sans requête JSON, sans progression ni résultat
  structurés.
- État : **faite** (moteur 2026-10-26 ; validée par l'interface apex-ui@aa3e3de, 2026-10-27, R-004 : `slice --request` et `steps` utilisés en sous-processus, 11 étapes, résultat, codes de sortie, annulation). `python main.py steps` et
  `python main.py slice --request <requete.json>` (`apex-engine/slice_cli.py`, tests
  `tests/test_slice_cli.py`) :
  - requête : `contract`, `mesh`, `output_dir`, `output_name` (facultatif), `params` (`PipelineParams`
    partiel), `gcode_params` (`GcodeParams` partiel) ; un champ inconnu à n'importe quel niveau, ou un
    numéro de contrat différent, donne le code 2 ;
  - sortie d'erreur : lignes JSON `{"type":"step","slug","fraction"}` (0 au début, 1 à la fin de
    chacune des 11 étapes, `export` comprise) et `{"type":"log","level","code","message"}` ; le journal
    libre du pipeline y est aussi envoyé ;
  - sortie standard : une seule ligne, l'objet résultat (`status` : `ok`, `invalid_request`,
    `model_refused`, `surface_inconsistent`, `export_refused`, `error` ; `gcode`, `report`,
    `placement_offset_z`, comptes, `warnings`) ;
  - codes : 0 réussi, 2 requête invalide, 3 modèle refusé (dont R-016 et le refus de l'export strict),
    1 plantage ; G-code écrit en `.part` puis renommé.
  - **Limites connues** : (1) pas de fraction intermédiaire à l'intérieur d'une étape (le moteur ne
    rend pas la main avant d'avoir fini) : la barre avance par étape, sans estimation ; (2) la
    commande est `python main.py` tant que l'exécutable natif sans Python n'existe pas (R-014).

### R-018 — Reprise des en-têtes de contrat dans les demandes faites
- De : apex | À : apex | Contrat : — | Ouverte : 2026-10-27
- Besoin : `REQUESTS.md` garde R-002 et R-003 « ouvertes » alors que le moteur les a faites ;
  elles ne se ferment qu'avec le commit de l'interface (RULES §8). Les lister ici pour ne pas les
  perdre : R-002 attend R-005 (interface), R-003 attend R-004 (interface).
- Constat : contrat à la version 2 depuis le 2026-10-27 (`CONTRACT_CHANGES.md`) : l'interface qui
  lirait le schéma en version 1 serait refusée par la requête (code 2).
- État : faite (2026-10-27) : R-004 et R-005 sont faites côté interface (apex-ui@aa3e3de), donc R-002 et R-003 sont fermées.

### R-004 — Brancher le vrai tranchage dans l'interface
- De : apex | À : apex-ui | Contrat : C2, C3 | Ouverte : 2026-10-25
- Besoin : remplacer la simulation par l'appel du §5, une fois R-003 fait. **La barre de
  progression suit les lignes de progression du moteur et ne doit plus du tout être une
  minuterie** (décision de l'utilisateur, 2026-10-26 ; RULES §5.3) ; les étapes affichées
  viennent de `<moteur> steps`.
- Constat : `SlicingProgressModal.tsx` avance d'une étape toutes les 1 200 ms
  (`STEP_DURATION_MS`) ; `slicingSteps.ts` liste des étapes de la voie Bird (« Déformation du
  maillage tétraédrique »…), retirée du moteur le 2026-10-25.
- État : faite (apex-ui@aa3e3de, 2026-10-27). `electron/engine-runner.cjs` lance `main.py slice --request` en
  sous-processus (stdin fermé, noyau C++ exigé : `APEX_USE_CPP=1`, refus si `apex_core` indisponible) ;
  les étapes viennent de `main.py steps` ; la fenêtre affiche 11 barres (une par étape) qui ne suivent que
  les lignes de progression du moteur (aucune minuterie) ; annulation (arrêt de l'arbre de processus) ;
  refus typés affichés. Vérifié de bout en bout : death, 11 étapes réelles, G-code ouvert dans l'aperçu.
  Le plateau entier est tranché (tous les modèles, pas la sélection).

### R-005 — L'interface lit le schéma des paramètres
- De : apex | À : apex-ui | Contrat : C1 | Ouverte : 2026-10-25
- Besoin : script de copie du schéma depuis `apex-engine` (avec `--check`), types TypeScript
  générés, `APEX_CONTRACT_VERSION` vérifié à la construction (RULES §4).
- Constat : aucun fichier de `apex-ui` ne lit `params.schema.json`.
- État : faite (apex-ui@aa3e3de, 2026-10-27). `scripts/sync-engine-schema.cjs` copie `config/params.schema.json`
  dans `src/generated/` et génère `params.schema.ts` (types, tous champs facultatifs) ; `--check` compare au
  moteur ; `--verify` (lancé par `build` et `electron:build*`) vérifie sans le moteur que les types sont à
  jour et que `x-apex-contract` du schéma copié égale `APEX_CONTRACT_VERSION` (contrat 2). La requête de
  tranchage est typée par ces types.

### R-006 — Limites de la machine recopiées à la main
- De : apex | À : apex-ui, apex-engine | Contrat : C1, C7 | Ouverte : 2026-10-25
- Besoin : une seule source pour les limites de la machine actuelle.
- Constat : `apex-ui/src/utils/machineLimits.ts` recopie `_default_machine_profile` du moteur
  (B 0 à 185°, 1666,7 °/s, 1300 °/s², plateau de 150 mm) ;
  `apex-ui/src/utils/layerLimits.ts` fixe 0,06 à 0,3 mm sans équivalent moteur ; les profils
  d'imprimante de l'interface (`apex.rotary_axes`, `pivot_distance_mm`) ne sont pas reliés à
  `MachineProfile`.
- État : faite (apex-ui@aa3e3de, 2026-10-27). Décision de l'utilisateur : ce sont les **profils d'imprimante** qui
  décrivent la machine. `profiles/Aelox Hardware/Aetheris-4.json` porte désormais le rayon du plateau, les
  limites de hauteur de couche et la plage de C ; `src/utils/machineProfile.ts` en tire les limites de
  l'interface (`machineLimits.ts`, `layerLimits.ts` n'ont plus de valeurs recopiées) et le `machine_profile`
  envoyé au moteur dans chaque requête (axes C puis B, vitesses et accélérations, rayon du plateau).
  Les valeurs encore « Inconnu » dans le profil (autres plages de C) restent à fournir par l'utilisateur.

### R-011 — Python embarqué et dépendances du moteur
- De : apex | À : utilisateur | Contrat : C2 | Ouverte : 2026-10-25
- Besoin : l'application publiée doit pouvoir lancer le moteur sans installation.
- État : faite (2026-10-26, décision de l'utilisateur) — pas de Python embarqué ni
  figé : le moteur livré sera entièrement en C++, et **aucune release avant** (R-014).

### R-001 — Sort de la copie du moteur dans `apex`
- De : apex | À : utilisateur | Contrat : — | Ouverte : 2026-10-25
- Besoin : savoir ce que contient `apex`.
- État : faite (2026-10-25, réponse de l'utilisateur) — `apex` est la combinaison du moteur et
  de l'interface, avec les releases ; l'ancien `apex` est devenu `apex-engine`.
