# Catalogue des demandes : fonctions d’Orca Slicer à reprendre

Établi le 2027-01-02 d’après `src/shell/fidele/catalogue.json` d’`apex-ui`. Objectif : toutes les fonctions d’Orca dans Apex Studio. Une demande = un lot qui se développe et se vérifie ensemble ; le découpage et la colonne « Travail » sont une estimation, non validée par le moteur. Ces demandes ne sont **pas** déposées dans `apex/integration/REQUESTS.md`.

Couvre 136 fonctions et 371 réglages. Les 10 fonctions classées sans objet pour Aetheris-4 sont listées à la fin.

## Compte

| Priorité | Moteur + interface | Interface seule | Demandes |
|---|---|---|---|
| 1 | 15 | 5 | 20 |
| 2 | 17 | 8 | 25 |
| 3 | 13 | 8 | 21 |
| 4 | 4 | 4 | 8 |
| **Total** | **49** | **25** | **74** |

## Liste

| N° | Priorité | Travail | Demande | Éléments |
|---|---|---|---|---|
| D-001 | 1 | Moteur + interface | Réglages propres à chaque objet | 5 |
| D-002 | 1 | Interface | Préréglages de traitement : choisir, enregistrer, rétablir, supprimer | 6 |
| D-003 | 1 | Interface | Réglages de la machine : imprimante, buse, plateau | 4 |
| D-004 | 1 | Interface | Réparer les modèles | 2 |
| D-005 | 1 | Interface | Recharger et remplacer des fichiers | 4 |
| D-006 | 1 | Interface | Importer d’autres formats (STEP, SVG) | 1 |
| D-007 | 1 | Moteur + interface | Qualité : Hauteur de couche | 2 |
| D-008 | 1 | Moteur + interface | Qualité : Largeur de ligne | 9 |
| D-009 | 1 | Moteur + interface | Qualité : Couture | 20 |
| D-010 | 1 | Moteur + interface | Vitesse : Vitesse de couche initiale | 4 |
| D-011 | 1 | Moteur + interface | Vitesse : Autres couches | 13 |
| D-012 | 1 | Moteur + interface | Vitesse : Accélération | 12 |
| D-013 | 1 | Moteur + interface | Supports : Supports | 10 |
| D-014 | 1 | Moteur + interface | Supports : Radeau | 3 |
| D-015 | 1 | Moteur + interface | Supports : Filament de support | 3 |
| D-016 | 1 | Moteur + interface | Supports : Lissage des supports | 4 |
| D-017 | 1 | Moteur + interface | Supports : Avancé | 17 |
| D-018 | 1 | Moteur + interface | Supports : Supports arborescents | 12 |
| D-019 | 1 | Moteur + interface | Autres : Jupe | 9 |
| D-020 | 1 | Moteur + interface | Autres : Bordure | 11 |
| D-021 | 2 | Interface | Comparer, importer, exporter et grouper les préréglages | 4 |
| D-022 | 2 | Moteur + interface | Calibrations d’extrusion (température, débit, pression, rétraction) | 5 |
| D-023 | 2 | Moteur + interface | Calibrations de mouvement (angles, résonances, artefacts) | 4 |
| D-024 | 2 | Interface | Guide de calibration | 1 |
| D-025 | 2 | Interface | Prévisualisation : lecture du tracé | 5 |
| D-026 | 2 | Interface | Prévisualisation : G-code, mesure, couleurs et durées | 7 |
| D-027 | 2 | Interface | Instances d’un objet | 4 |
| D-028 | 2 | Interface | Transformer et trier les objets | 4 |
| D-029 | 2 | Interface | Formes primitives | 5 |
| D-030 | 2 | Interface | Pièces d’un objet et assemblage | 4 |
| D-031 | 2 | Moteur + interface | Volumes modificateurs, négatifs et de support | 5 |
| D-032 | 2 | Moteur + interface | Plages de hauteur | 1 |
| D-033 | 2 | Moteur + interface | Hauteur de couche variable | 1 |
| D-034 | 2 | Moteur + interface | Qualité : Précision | 14 |
| D-035 | 2 | Moteur + interface | Qualité : Parois et surfaces | 23 |
| D-036 | 2 | Moteur + interface | Qualité : Ponts | 9 |
| D-037 | 2 | Moteur + interface | Qualité : Surplombs | 9 |
| D-038 | 2 | Moteur + interface | Solidité : Parois | 2 |
| D-039 | 2 | Moteur + interface | Solidité : Coques supérieures/inférieures | 17 |
| D-040 | 2 | Moteur + interface | Vitesse : Vitesse de surplomb | 8 |
| D-041 | 2 | Moteur + interface | Vitesse : Déviation de jonction | 1 |
| D-042 | 2 | Moteur + interface | Vitesse : Jerk (X-Y) | 8 |
| D-043 | 2 | Moteur + interface | Vitesse : Avancé | 3 |
| D-044 | 2 | Moteur + interface | Autres : Mode spécial | 11 |
| D-045 | 2 | Moteur + interface | Autres : Sortie G-code | 8 |
| D-046 | 3 | Moteur + interface | Peinture sur le modèle (couleur, supports, couture, rugosité, oreilles) | 5 |
| D-047 | 3 | Moteur + interface | Filaments : purge, mélange, attribution aux objets | 6 |
| D-048 | 3 | Interface | Filaments : actions de la liste | 2 |
| D-049 | 3 | Interface | Plusieurs plaques : gérer | 5 |
| D-050 | 3 | Moteur + interface | Plusieurs plaques : trancher et exporter | 4 |
| D-051 | 3 | Interface | Machine : connexion et synchronisation | 3 |
| D-052 | 3 | Interface | Envoyer et imprimer | 6 |
| D-053 | 3 | Interface | Suivre la machine (état, caméra, températures, alertes) | 5 |
| D-054 | 3 | Interface | Piloter la machine | 5 |
| D-055 | 3 | Interface | Fichiers, mise à jour, web et plusieurs machines | 5 |
| D-056 | 3 | Interface | Vue 3D : coupe, rendu réaliste, collisions, capture, souris 3D | 5 |
| D-057 | 3 | Moteur + interface | Qualité : Lissage | 7 |
| D-058 | 3 | Moteur + interface | Qualité : Contournage en Z | 4 |
| D-059 | 3 | Moteur + interface | Qualité : Générateur de paroi | 11 |
| D-060 | 3 | Moteur + interface | Solidité : Remplissage | 32 |
| D-061 | 3 | Moteur + interface | Solidité : Avancé | 10 |
| D-062 | 3 | Moteur + interface | Multi-matériaux : Tour d’amorçage | 23 |
| D-063 | 3 | Moteur + interface | Multi-matériaux : Filament pour les caractéristiques | 7 |
| D-064 | 3 | Moteur + interface | Multi-matériaux : Prévention des suintements | 4 |
| D-065 | 3 | Moteur + interface | Multi-matériaux : Options de purge | 3 |
| D-066 | 3 | Moteur + interface | Multi-matériaux : Avancé | 12 |
| D-067 | 4 | Interface | Exports annexes (DRC, OBJ, 3MF) | 6 |
| D-068 | 4 | Interface | Nouvelle fenêtre et modules | 2 |
| D-069 | 4 | Interface | Aide : premier lancement, dépannage, tests, astuces | 5 |
| D-070 | 4 | Moteur + interface | Autres : Surface irrégulière | 12 |
| D-071 | 4 | Moteur + interface | Autres : G-code de changement du rôle de l’extrusion | 1 |
| D-072 | 4 | Moteur + interface | Autres : Scripts de post-traitement | 1 |
| D-073 | 4 | Moteur + interface | Autres : Plugin de pipeline de découpe | 1 |
| D-074 | 4 | Interface | Autres : Notes | 1 |

## Détail

### D-001 — Réglages propres à chaque objet

Priorité 1 · Moteur + interface

- Par objet
- Tableau des objets
- Modifier les paramètres du traitement
- Copier les paramètres du traitement
- Coller les paramètres du traitement

### D-002 — Préréglages de traitement : choisir, enregistrer, rétablir, supprimer

Priorité 1 · Interface

- Préréglage de traitement
- Enregistrer le préréglage
- Rétablir le préréglage
- Supprimer le préréglage
- 0,20 mm standard
- 0,12 mm fin

### D-003 — Réglages de la machine : imprimante, buse, plateau

Priorité 1 · Interface

- Modifier l'imprimante
- Diamètre de buse
- Type de buse
- Type de plateau

### D-004 — Réparer les modèles

Priorité 1 · Interface

- Réparer le modèle
- Tout réparer

### D-005 — Recharger et remplacer des fichiers

Priorité 1 · Interface

- Recharger à partir du disque
- Remplacer le fichier 3D…
- Tout recharger à partir du disque
- Tout remplacer par des fichiers 3D…

### D-006 — Importer d’autres formats (STEP, SVG)

Priorité 1 · Interface

- Autres formats : STEP, SVG

### D-007 — Qualité : Hauteur de couche

Priorité 1 · Moteur + interface

- Hauteur de couche initiale
- Sous-couche de couleur mixte

### D-008 — Qualité : Largeur de ligne

Priorité 1 · Moteur + interface

- Défaut
- Couche initiale
- Paroi extérieure
- Paroi intérieure
- Surface supérieure
- Remplissage
- Remplissage plein interne
- Supports
- Pont

### D-009 — Qualité : Couture

Priorité 1 · Moteur + interface

- Position de la couture
- Coutures intérieures décalées
- Écart de couture
- Couture en biseau (beta)
- Couture en biseau conditionnelle
- Seuil d’angle conditionnel
- Seuil de surplomb conditionnel
- Vitesse de la couture en biseau
- Hauteur de départ du biseau
- Biseau sur toute la paroi
- Longueur du biseau
- Étapes du biseau
- Rapport de débit de la couture en biseau
- Couture en biseau pour les parois intérieures
- Vitesse d’essuyage en fonction de la vitesse d’extrusion
- Vitesse d’essuyage
- Essuyer sur les boucles
- Essuyage vers l'intérieur
- Distance d'essuyage vers l'intérieur
- Essuyer avant la boucle externe

### D-010 — Vitesse : Vitesse de couche initiale

Priorité 1 · Moteur + interface

- Couche initiale
- Remplissage de la couche initiale
- Déplacements
- Nombre de couches lentes

### D-011 — Vitesse : Autres couches

Priorité 1 · Moteur + interface

- Paroi extérieure
- Paroi intérieure
- Petits périmètres
- Seuil des petits périmètres
- Remplissage
- Remplissage plein interne
- Surface supérieure
- Remplissage d'espace
- Vitesse de lissage
- Supports
- Interface de support
- Petits périmètres de support
- Seuil des petits périmètres de support

### D-012 — Vitesse : Accélération

Priorité 1 · Moteur + interface

- Impression normale
- Paroi extérieure
- Paroi intérieure
- Pont
- Remplissage
- Remplissage plein interne
- Couche initiale
- Déplacement de la première couche
- Surface supérieure
- Déplacement
- Activer l’accélération à la décélération
- ajuster l’accélération à la décélération

### D-013 — Supports : Supports

Priorité 1 · Moteur + interface

- Activer les supports
- Type
- Style
- Angle de seuil
- Chevauchement du seuil
- Densité de couche initiale
- Extension de la couche initiale
- Sur plateau uniquement
- Ne créer des supports que pour les régions critiques
- Ignorer les petits surplombs

### D-014 — Supports : Radeau

Priorité 1 · Moteur + interface

- Couches du radeau
- Distance Z de contact du radeau
- Agrandissement du radeau

### D-015 — Supports : Filament de support

Priorité 1 · Moteur + interface

- Support/base du radeau
- Support/base d'interface
- Réduire le filament d’interface pour la base

### D-016 — Supports : Lissage des supports

Priorité 1 · Moteur + interface

- Lissage de l'interface de support
- Motif de lissage des supports
- Débit de lissage des supports
- Espacement des lignes de lissage des supports

### D-017 — Supports : Avancé

Priorité 1 · Moteur + interface

- Distance Z supérieure
- Distance Z inférieure
- Boucles de paroi de support
- Motif de base
- Espacement du motif de base
- Angle du motif
- Couches d'interface supérieures
- Couches d'interface inférieures
- Motif d'interface
- Espacement de l'interface supérieure
- Espacement de l'interface inférieure
- Expansion normale du support
- Distance support/objet xy
- Écart de première couche support/objet
- Ne pas créer de supports sous les ponts
- Longueur max des ponts
- Hauteur de la couche de support indépendante

### D-018 — Supports : Supports arborescents

Priorité 1 · Moteur + interface

- Diamètre de la pointe
- Distance de branche de support arborescent
- Distance de branche de support arborescent
- Densité des branches
- Diamètre de branche de support arborescent
- Diamètre de branche de support arborescent
- Angle du diamètre des branches
- Angle de branche support arborescent
- Angle de branche support arborescent
- Angle des branches préféré
- Largeur de la bordure automatique
- Largeur de bordure du support arborescent

### D-019 — Autres : Jupe

Priorité 1 · Moteur + interface

- Boucles de la jupe
- Type de jupe
- Longueur minimale d’extrusion de la jupe
- Distance de la jupe
- Point de départ de la jupe
- Vitesse de la jupe
- Hauteur de la jupe
- Paravent
- Boucle unique après la première couche

### D-020 — Autres : Bordure

Priorité 1 · Moteur + interface

- Type de bordure
- Largeur de la bordure
- Longueur de bordure d'attaque
- Largeur de bordure supplémentaire
- Écart bord-objet
- Rapport de débit de la bordure
- Bordure suit le contour compensé
- Combiner les bordures
- Angle maximum de la bordure à oreilles
- Rayon de détection de la bordure à oreilles
- Bordure à oreilles sur le contour extérieur uniquement

### D-021 — Comparer, importer, exporter et grouper les préréglages

Priorité 2 · Interface

- Comparer les préréglages
- Réglages…
- Ensemble des préréglages…
- Paquet de préréglages…

### D-022 — Calibrations d’extrusion (température, débit, pression, rétraction)

Priorité 2 · Moteur + interface

- Température
- Débit maximal
- Avance de pression
- Rapport de débit
- Rétraction

### D-023 — Calibrations de mouvement (angles, résonances, artefacts)

Priorité 2 · Moteur + interface

- Virage
- Résonance : fréquence
- Résonance : amortissement
- Artefacts verticaux

### D-024 — Guide de calibration

Priorité 2 · Interface

- Guide de calibration

### D-025 — Prévisualisation : lecture du tracé

Priorité 2 · Interface

- Pas à pas précédent
- Pas à pas suivant
- Revenir au début du tracé
- Curseur d'ordre d'impression
- Une seule couche

### D-026 — Prévisualisation : G-code, mesure, couleurs et durées

Priorité 2 · Interface

- Fenêtre du G-code
- Fenêtre du G-code
- Masquer les déplacements à vide
- Mesurer une distance
- Coloration par vitesse
- Afficher les temps d’impression
- Mode de temps normal / silencieux

### D-027 — Instances d’un objet

Priorité 2 · Interface

- Nombre d’instances…
- Remplir la plaque d’instances…
- En faire un objet individuel
- Instance

### D-028 — Transformer et trier les objets

Priorité 2 · Interface

- Pose automatique
- Adapter au volume d’impression
- Subdiviser le maillage
- Trier les objets…

### D-029 — Formes primitives

Priorité 2 · Interface

- Cylindre
- Sphère
- Cône
- Disque
- Tore

### D-030 — Pièces d’un objet et assemblage

Priorité 2 · Interface

- Scinder en pièces
- Vue de l'assemblage
- Pièce, modificateur
- Ajouter une pièce

### D-031 — Volumes modificateurs, négatifs et de support

Priorité 2 · Moteur + interface

- Ajouter une partie négative
- Ajouter un modificateur
- Ajouter un bloqueur de support
- Ajouter un générateur de supports
- Ajouter une couture précise

### D-032 — Plages de hauteur

Priorité 2 · Moteur + interface

- Plage de hauteur

### D-033 — Hauteur de couche variable

Priorité 2 · Moteur + interface

- Hauteur de couche variable

### D-034 — Qualité : Précision

Priorité 2 · Moteur + interface

- Rayon de fermeture de l’écart des tranches
- Résolution
- Tracer des arcs
- Compensation de trou X-Y
- Compensation de contour X-Y
- Compensation de l'effet patte d'éléphant
- Densité des couches de patte d’éléphant
- Couches de compensation de la patte d'éléphant
- Parois précises
- Hauteur précise du Z
- Convertir les trous en trous polygones
- Marge de détection des trous polygones
- Torsion des trous polygones
- Nombre maximal d’arêtes de polyhole

### D-035 — Qualité : Parois et surfaces

Priorité 2 · Moteur + interface

- Ordre d’impression des parois
- Imprimer d’abord le remplissage
- Direction de la paroi
- Rapport de débit
- Ratio du débit des surfaces supérieures
- Ratio du débit des surfaces inférieures
- Définir d'autres rapports de débit
- Rapport de débit de la première couche
- Rapport de débit de la paroi extérieure
- Rapport de débit de la paroi intérieure
- Rapport de débit de surplomb
- Rapport de débit du remplissage clairsemé
- Rapport de débit du remplissage solide interne
- Rapport de débit du remplissage des espaces
- Rapport de débit des supports
- Rapport de débit de l'interface de support
- Une seule paroi sur la première couche
- Une seule paroi sur les surfaces supérieures
- Seuil de paroi unique
- Évitez de traverser les parois
- Évitez de traverser les parois - Longueur maximale du détour
- Compensation du débit des petites zones (beta)
- Modèle de compensation de débit

### D-036 — Qualité : Ponts

Priorité 2 · Moteur + interface

- Rapport de débit du pont
- Rapport de débit du pont interne
- Densité du pont externe
- Densité du pont interne
- Ponts extérieurs épais
- Ponts internes épais
- Couches de pont supplémentaires (beta)
- Filtrer les petits ponts internes
- Trous d'alésage pour le pont

### D-037 — Qualité : Surplombs

Priorité 2 · Moteur + interface

- Détecter les parois en surplomb
- Imprimer les parois sans support en dernier
- Rendre les surplombs imprimables
- Rendre les surplombs imprimables - Angle maximal
- Rendre les surplombs imprimables - Zone de trous
- Parois supplémentaires sur les surplombs
- Inverser lors du passage pair
- Inverser uniquement les périmètres internes
- Seuil d’inversion

### D-038 — Solidité : Parois

Priorité 2 · Moteur + interface

- Paroi supplémentaire alternée
- Détecter les parois fines

### D-039 — Solidité : Coques supérieures/inférieures

Priorité 2 · Moteur + interface

- Épaisseur de la coque supérieure
- Couches supérieures de pénétration de la peinture
- Densité de la surface supérieure
- Motif de la surface supérieure
- Ordre de remplissage de la surface supérieure
- Direction de la couche supérieure
- Expansion de la surface supérieure
- Marge de paroi de l'expansion supérieure
- Direction de l'expansion supérieure
- Épaisseur de la coque inférieure
- Couches inférieures de pénétration de la peinture
- Densité de la surface inférieure
- Motif de surface inférieure
- Ordre de remplissage de la surface inférieure
- Direction de la couche inférieure
- Centrer le motif de surface sur
- Chevauchement du remplissage ou de la paroi supérieur(e)/inférieur(e)

### D-040 — Vitesse : Vitesse de surplomb

Priorité 2 · Moteur + interface

- Ralentir pour le surplomb
- Ralentir lors des périmètres courbés
- 10%
- 25%
- 50%
- 75%
- Externe
- Interne

### D-041 — Vitesse : Déviation de jonction

Priorité 2 · Moteur + interface

- Déviation de jonction

### D-042 — Vitesse : Jerk (X-Y)

Priorité 2 · Moteur + interface

- Défaut
- Paroi extérieure
- Paroi intérieure
- Remplissage
- Surface supérieure
- Couche initiale
- Déplacement de la première couche
- Déplacement

### D-043 — Vitesse : Avancé

Priorité 2 · Moteur + interface

- Lissage du taux d’extrusion
- Longueur du segment de lissage
- Ne s’applique qu’aux parties extérieures

### D-044 — Autres : Mode spécial

Priorité 2 · Moteur + interface

- Mode de découpe
- Séquence d'impression
- Ordre intra-couche
- Vase spirale
- Spirale lisse
- Lissage Max XY
- Rapport de débit de départ de la spirale
- Taux de débit de la finition en spirale
- Timelapse
- Activer la détection d'agglomération
- Stratégie de ventilation fine

### D-045 — Autres : Sortie G-code

Priorité 2 · Moteur + interface

- Réduire la rétraction du remplissage
- Ajouter un numéro de ligne
- G-code commenté
- G-code haute précision (expérimental)
- Étiqueter les objets
- Exclure des objets
- Tolérance du contour
- Format du nom de fichier

### D-046 — Peinture sur le modèle (couleur, supports, couture, rugosité, oreilles)

Priorité 3 · Moteur + interface

- Mettre en couleur
- Peindre les supports
- Peindre la couture
- Surface irrégulière peinte
- Bordure à oreilles

### D-047 — Filaments : purge, mélange, attribution aux objets

Priorité 3 · Moteur + interface

- Volumes de purge
- Mode de purge
- Filament mixte
- Décomposer la couleur
- Filament de l'objet
- Options de purge

### D-048 — Filaments : actions de la liste

Priorité 3 · Interface

- Actions sur le filament
- Fusionner avec

### D-049 — Plusieurs plaques : gérer

Priorité 3 · Interface

- Réglages de la plaque
- Déplacer la plaque vers l'avant
- Plaque 1
- Modifier le nom de la plaque
- Statistiques de toutes les plaques

### D-050 — Plusieurs plaques : trancher et exporter

Priorité 3 · Moteur + interface

- Tout découper
- Choix du tranchage
- Exporter tous les fichiers tranchés
- Fichiers tranchés de toutes les plaques…

### D-051 — Machine : connexion et synchronisation

Priorité 3 · Interface

- Connexion
- Synchroniser la buse et les filaments
- Synchroniser depuis la machine

### D-052 — Envoyer et imprimer

Priorité 3 · Interface

- Choix de la sortie
- Imprimer la plaque
- Tout imprimer
- Envoyer
- Tout envoyer
- File d'envoi…

### D-053 — Suivre la machine (état, caméra, températures, alertes)

Priorité 3 · Interface

- Appareil
- État de la machine
- Caméra de la machine
- Températures de buse, plateau et caisson
- Journal des alertes

### D-054 — Piloter la machine

Priorité 3 · Interface

- Déplacement manuel des axes
- Ventilateurs, vitesse et éclairage
- Pause, reprise, arrêt
- Ignorer un objet en cours d'impression
- Options d'impression de la machine

### D-055 — Fichiers, mise à jour, web et plusieurs machines

Priorité 3 · Interface

- Fichiers de la machine
- Mise à jour de la machine
- Interface web de la machine
- Plusieurs machines
- Envoyer à plusieurs appareils

### D-056 — Vue 3D : coupe, rendu réaliste, collisions, capture, souris 3D

Priorité 3 · Interface

- Vue en coupe
- Vue réaliste
- Volumes de collision
- Réglages de la souris 3D
- Exporter une capture d’écran

### D-057 — Qualité : Lissage

Priorité 3 · Moteur + interface

- Type de lissage
- Motif de lissage
- Débit de lissage
- Espacement des lignes de lissage
- Encastrement du repassage
- Décalage de l'angle de lissage
- Angle de lissage fixe

### D-058 — Qualité : Contournage en Z

Priorité 3 · Moteur + interface

- Contournage en Z activé
- Angle de minimisation de la hauteur des parois
- Hauteur Z minimale
- Ne pas alterner le sens de remplissage

### D-059 — Qualité : Générateur de paroi

Priorité 3 · Moteur + interface

- Générateur de paroi
- Angle du seuil de transition de la paroi
- Marge du filtre de transition de paroi
- Longueur de la paroi de transition
- Nombre de parois distribuées
- Largeur minimale de la paroi de la première couche
- Largeur minimale de la paroi
- Taille minimale de l'élément
- Longueur minimale de la paroi
- Résolution maximale des parois
- Écart maximal des parois

### D-060 — Solidité : Remplissage

Priorité 3 · Moteur + interface

- Remplissage multiligne
- Densité adaptative (expérimental)
- Densité intérieure
- Dégradé adaptatif
- Optimisation du biais de flambage en Z (expérimental)
- Facteur de lissage du remplissage
- Direction du remplissage
- Modèle de rotation du remplissage clairsemé
- Densité du remplissage de la peau
- Densité du remplissage squelette
- Profondeur de verrouillage du remplissage
- Profondeur du remplissage de la peau
- Largeur de ligne de la peau
- Largeur de ligne du squelette
- Axe Y de remplissage symétrique
- Remplir les dessus du motif
- Pas de décalage du remplissage
- Angle de treillis 1
- Angle de treillis 2
- Angle de surplomb du remplissage
- Angle de surplomb Lightning
- Angle d’élagage
- Angle de redressement
- Longueur maximale de l’ancrage de remplissage
- Longueur de l’ancrage de remplissage interne
- Motif de remplissage plein interne
- Direction du remplissage
- Modèle de rotation du remplissage solide
- Remplissage des trous
- Filtrer les petits espaces
- Remplissages séparés
- Chevauchement de remplissage/paroi

### D-061 — Solidité : Avancé

Priorité 3 · Moteur + interface

- Aligner les directions sur le modèle
- Insérer des couches solides
- Direction du remplissage du pont extérieur
- Direction du remplissage du pont interne
- Angle de pont relatif
- Seuil minimum de remplissage
- Combinaison de remplissage
- Combinaison de remplissage - Hauteur maximale de la couche
- Détecter les remplissages solides internes étroits
- Assurer l’épaisseur de la coque verticale

### D-062 — Multi-matériaux : Tour d’amorçage

Priorité 3 · Moteur + interface

- Activer
- Sauter des points
- Activer les fonctionnalités d'interface de la tour
- Refroidissement depuis l'augmentation de température d'interface pendant la tour d'amorçage
- Nervures internes
- Largeur
- Largeur de la tour de purge du tapis
- Volume d’amorçage
- Largeur de la bordure
- Écart de remplissage
- Angle de rotation de la tour d’amorçage
- Distance de pont maximale
- Espacement des lignes de purge de la tour d’amorçage
- Débit supplémentaire pour purger
- Vitesse maximale d’impression de la tour d’amorçage
- Type de paroi
- Angle au sommet du cône de stabilisation
- Longueur supplémentaire de la nervure
- Largeur de la nervure
- Paroi avec congé
- Pas de couches éparses (beta)
- Combiner les couches éparses
- Amorcer tous les extrudeurs d’impression

### D-063 — Multi-matériaux : Filament pour les caractéristiques

Priorité 3 · Moteur + interface

- Parois extérieures
- Parois intérieures
- Remplissage
- Remplissage plein interne
- Surface supérieure
- Surface inférieure
- Tour d’amorçage

### D-064 — Multi-matériaux : Prévention des suintements

Priorité 3 · Moteur + interface

- Activer
- Variation de température
- Durée du préchauffage
- Étapes de préchauffage

### D-065 — Multi-matériaux : Options de purge

Priorité 3 · Moteur + interface

- Purger dans le remplissage d'objet
- Purger dans cet objet
- Purger dans les supports de l'objet

### D-066 — Multi-matériaux : Avancé

Priorité 3 · Moteur + interface

- Utiliser l’emboîtement des poutres
- Ordre des changements d'outil
- Ordre cyclique
- Appliquer l'ordre cyclique à la couche initiale
- Coque des interfaces
- Largeur maximale d’une région segmentée
- Profondeur d’emboîtement d’une région segmentée
- Largeur du faisceau d’emboîtement
- Sens d’emboîtement
- Couches de poutres emboîtées
- Profondeur d’emboîtement
- Évitement des limites de l’imbrication

### D-067 — Exports annexes (DRC, OBJ, 3MF)

Priorité 4 · Interface

- Tous les objets en un seul DRC…
- Tous les objets en plusieurs DRC…
- Parcours d'outil en OBJ…
- Fichier tranché de la plaque…
- Exporter le fichier tranché de la plaque
- Publier 3MF…

### D-068 — Nouvelle fenêtre et modules

Priorité 4 · Interface

- Nouvelle fenêtre
- Modules…

### D-069 — Aide : premier lancement, dépannage, tests, astuces

Priorité 4 · Interface

- Assistant de configuration
- Centre de dépannage…
- Test du réseau…
- Test de performances de la vue 3D
- Astuce du jour

### D-070 — Autres : Surface irrégulière

Priorité 4 · Moteur + interface

- Surface irrégulière
- Mode du générateur de surface irrégulière
- Type de bruit de surface irrégulière
- Distance de point de la surface irrégulière
- Épaisseur de la surface Irrégulière
- Taille des caractéristiques de la surface irrégulière
- Octaves de bruits de surface irrégulière
- Persistance du bruit de la surface irrégulière
- Nombre d’ondulations par couche
- Décalage des ondulations
- Couches entre deux décalages d’ondulation
- Appliquer la surface irrégulière sur la première couche

### D-071 — Autres : G-code de changement du rôle de l’extrusion

Priorité 4 · Moteur + interface

- G-code de changement du rôle de l’extrusion (traitement)

### D-072 — Autres : Scripts de post-traitement

Priorité 4 · Moteur + interface

- Scripts de post-traitement

### D-073 — Autres : Plugin de pipeline de découpe

Priorité 4 · Moteur + interface

- Plugin de pipeline de découpe

### D-074 — Autres : Notes

Priorité 4 · Interface

- Notes de la configuration

## Sans objet pour Aetheris-4 (à reprendre pour d’autres machines ou un service en ligne)

- Têtes doubles : Concerne les machines à plusieurs têtes indépendantes.
- Synchroniser les préréglages : Demande un compte en ligne, qu'Apex Studio n'a pas.
- Migrer les préréglages de filament : Répare d'anciens préréglages d'un autre format.
- Regroupement des filaments : Répartit les filaments entre deux buses.
- Réglages des bobines du changeur : Propre à une marque : sans équivalent pour Aetheris-4.
- Séchage des bobines : Propre à une marque : sans équivalent pour Aetheris-4.
- Bobine de secours : Propre à une marque : sans équivalent pour Aetheris-4.
- Lier ou délier une machine à un compte : Demande un service en ligne, qu'Apex Studio n'a pas.
- Module réseau d'un fabricant : Propre à une marque.
- Historique de calibration : Résultats conservés par la machine, propres à une marque.
