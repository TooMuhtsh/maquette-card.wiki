🇬🇧 [English version](Clean-up-the-plan)

# Nettoyer le plan

Un plan dessiné à la main, importé ou décalqué d'une image a souvent de petits défauts : des murs qui s'arrêtent à 5 cm
d'un angle, un mur tracé deux fois, un bout qui dépasse, des murs restés sous une porte. **Nettoyer le plan** les trouve,
les montre, et corrige ce que vous cochez, en une seule étape annulable.

Les contours des pièces servent de référence : murs et ouvertures sont vérifiés par rapport à eux. Aucune clé de
configuration n'est ajoutée : le résultat, ce sont de simples `rooms`, `walls` et `openings`. *Nouveau en 0.2.0* : il
signale aussi les fenêtres sans côté dehors et les volets reliés à rien.

![Nettoyer le plan : défauts entourés à gauche, corrections à cocher à droite](images/cleanup-pc-dark.png)

## L'ouvrir

Dans l'éditeur, le bouton **Nettoyer le plan** (baguette magique) de la barre d'outils ; au téléphone, ⋮ **Plus d'outils ›
Nettoyer le plan**. S'il n'y a rien à corriger ni rien de facultatif à proposer, le dialogue indique simplement **Plan
propre**.

## Lire l'aperçu

- À gauche, le plan avec chaque problème entouré : les cercles rouges sont des **défauts**, les cercles gris des
  **retouches de dessin** (un choix de style plutôt qu'une erreur), les pointillés rouges des bords de pièce **sans mur**.
- **Avant / Après** bascule entre le plan actuel et le résultat des corrections cochées (« 16 corrections »).
- Un clic sur un cercle, ou sur une ligne de **Voir où**, zoome sur cet endroit ; **Tout voir** (ou un clic sur l'aperçu)
  dézoome.
- Rien ne change avant **Appliquer**.

| Zoom sur un défaut | Après |
|---|---|
| ![Zoom sur un défaut](images/cleanup-zoom-pc-light.png) | ![Après](images/cleanup-after-pc-dark.png) |

## Choisir les corrections

Chaque correction indique combien d'endroits elle touche. Les quatre premières sont cochées par défaut (sur un plan à étages, la correction des escaliers ci-dessous l'est aussi) :

| Correction | Ce qu'elle fait |
|---|---|
| **Aimanter murs et ouvertures aux pièces** | Écarts et décalages jusqu'à 12 cm, extrémités de murs qui dépassent un angle |
| **Couper les murs sous les ouvertures** | Une façon de dessiner courante, pas comptée comme un défaut : le mur est coupé là où est l'ouverture |
| **Retirer les bouts de mur qui dépassent** | Morceaux de mur de moins de 35 cm à l'intérieur d'une pièce |
| **Fusionner les murs alignés et les doublons** | Murs coupés à chaque angle, tracés deux fois, ou dessinés épais avec deux lignes parallèles (25 cm d'écart au plus, sans bord de pièce entre elles) |

Sous **Facultatif**, décochées par défaut :

| Correction | Ce qu'elle fait |
|---|---|
| **Ajouter les murs manquants** | Côté extérieur, d'après les contours des pièces ; crée aussi les murs d'une pièce intérieure qui n'en a aucun. **Pièce par pièce** : une puce par pièce (« Chambre · 1 ») permet de n'en choisir que certaines |
| **Fermer les passages entre pièces** | Bords communs sans mur, aussi **pièce par pièce** (laissez ouverts les espaces décloisonnés) |
| **Aimanter les sommets presque confondus** | Sommets de pièces à moins de 6 cm l'un de l'autre. Avec l'arrondi, la seule correction qui change la forme des pièces |
| **Arrondir à 5 cm** | Sommets, murs et ouvertures. Proposé seulement quand au moins 30 % des coordonnées sont hors de la grille de 5 cm, ce qui est typique d'un plan décalqué d'une image |
| **Poser le côté dehors des fenêtres** *(nouveau en 0.2.0)* | Une fenêtre ou une porte vitrée sans `outside` (une pièce intérieure d'un seul côté) ne reçoit pas de [lumière du jour](Light-FR) : pose `outside` vers l'extérieur. Une verrière entre deux pièces n'est pas touchée |
| **Retirer les volets reliés à rien** *(nouveau en 0.2.0)* | Un `shutter` qui pointe vers une entité qui n'existe pas, ou `shutter_only` sans `shutter` : le lien est retiré |
| **Retirer le côté dehors des fenêtres intérieures** | Une fenêtre entre deux pièces qui a un côté `outside` : sans lui, la lumière passe comme par une verrière. Pour une terrasse, marquez plutôt la pièce comme extérieure |
| **Retirer les liens d'escalier vers un étage absent** *(cochée par défaut, seulement avec des étages)* | Un escalier dont `floor` pointe vers un étage qui n'existe plus : le lien est retiré. Les escaliers sans escalier de retour sur l'étage visé sont seulement listés, à titre d'information |

![Corrections facultatives, pièce par pièce](images/cleanup-options-pc-dark.png)

**Appliquer · n** exécute les corrections cochées. Le résultat est le même quelle que soit la façon dont les murs ont été
tracés et quelle que soit l'orientation du plan ; relancé aussitôt, il ne trouve plus rien.

> **Astuce : marquez les espaces extérieurs.** Réglez `outside: true` sur les carports, terrasses, balcons et jardins
> (**Extérieur** dans la fenêtre d'édition de la pièce) : *Ajouter les murs manquants* n'ajoute jamais de mur autour d'eux.

## Annuler, de trois façons

1. **Annuler** : *Appliquer* est une seule action. Ctrl+Z, ou **Annuler** dans le message « 16 corrections », remet tout
   comme avant.
2. **Plans d'avant nettoyage** : avant d'appliquer, une copie de `rooms`, `walls` et `openings` est gardée (les trois
   dernières, à côté des versions enregistrées ; *depuis la 0.3.0* dans votre compte Home Assistant, dans ce navigateur
   seulement si le compte n'est pas disponible). Ouvrez-les avec le lien **Plans d'avant nettoyage
   (n)** du dialogue, ou ⋮ **Plus d'outils › Restaurer un plan d'avant nettoyage** au téléphone : prévisualisez chacune et
   **Restaurer** (annulable aussi). Les copies suivent la carte si elle reçoit un `id` à son premier enregistrement.
3. **Copier le plan d'avant (YAML)** : copie les `rooms`, `walls` et `openings` de la copie choisie, pour les coller sur un
   autre appareil ou les garder de côté (par exemple dans le dialogue [Exporter / importer](Editor-guide-FR#export-et-import)
   après avoir ajouté le reste du plan).

![Plans d'avant nettoyage](images/cleanup-copies-pc-dark.png)

Sur un plan à étages, le dialogue porte le nom de l'étage nettoyé (*Nettoyer le plan — Premier étage*), ne touche que cet
étage, et une copie est restaurée sur son seul étage.

Le nettoyage n'enregistre jamais tout seul : après avoir appliqué, vérifiez le plan et **Enregistrer** comme d'habitude.

## Entités introuvables

*Nouveau en 0.3.0.* Quand des entités du plan n'existent plus dans Home Assistant (renommées, supprimées), le dialogue
affiche **Entités introuvables (N)** : où chacune sert (pièces, boutons, pastilles, ouvertures, meubles, fiches,
widgets, puces, ambiance, modèles) et **Choisir…** pour la remplacer partout, en un seul pas d'annulation.

## Au téléphone

Le dialogue est en plein écran ; l'aperçu en haut et les corrections en dessous.

| Avant | Corrections |
|---|---|
| ![Nettoyer au téléphone](images/cleanup-phone-light.png) | ![Options au téléphone](images/cleanup-options-phone-dark.png) |
