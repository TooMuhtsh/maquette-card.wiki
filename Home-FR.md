🇬🇧 [English version](Home)

# Maquette

**Un plan vivant de la maison pour Home Assistant.**
Votre maison vue du dessus, en direct, dessinée directement dans votre tableau de bord : pas d'image de plan, pas
d'outil externe, pas de YAML (mais tout reste du YAML lisible si vous le souhaitez).

![L'appartement de démonstration en thème sombre : pièces teintées, lumières, baie ouverte, flux d'énergie, panneaux](images/plan-pc-dark.png)

**[Essayer en ligne](https://toomuhtsh.github.io/maquette-card/)** (sans rien installer) · [Installation](Installation-FR) ·
[Premiers pas](Getting-started-FR) · [Historique des versions](Changelog-FR)

## Ce que fait Maquette

| | |
|---|---|
| **Plan en direct** | Pièces teintées selon la température, ouvertures rouges quand elles sont ouvertes, volets à leur vraie position, halos des lumières dans leur pièce, pastilles de puissance, meubles connectés (borne, frigo, TV…). |
| **Vue de pièce** | Un appui sur une pièce : elle s'agrandit avec ses appareils, ses ouvertures, ses boutons automatiques et les vôtres, ses scènes et ses automatisations. |
| **Fiches** | Ouvertures, pastilles et meubles ouvrent leur propre fiche de widgets (commande de volet ou de portail, courbes, compteurs, VE…). |
| **Widgets** | 11 types et 65 widgets prêts à l'emploi pour les panneaux latéraux et les fiches : tarif en direct, VE, jauge, thermostat, serrure, tableaux jour / semaine / mois / année tirés des statistiques de HA… |
| **Étages** | Un plan par étage, des escaliers vers l'étage voisin, des alertes pour toute la maison. |
| **Ambiance** | Facultative : jour et nuit, vraie météo sur les extérieurs, flux d'énergie, personnes absentes dans leur vraie direction, et [lumière](Light-FR) : soleil, ciel et lune par les fenêtres, halos colorés des lampes. |
| **Alertes et replay** | Alertes plein plan (fumée, fuite, ouverture alors que la maison est vide…) et rejeu des 1 à 72 dernières heures. |
| **Éditeur** | Réservé aux administrateurs. Murs, pièces, ouvertures, 48 meubles vus du dessus et vos propres formes, vos pièces Home Assistant en un clic, calques, annulation, bibliothèque de widgets et partage, *Nettoyer le plan*, export YAML / JSON. |
| **Sécurité** | Actions sensibles (déverrouiller, ouvrir un garage, désarmer, lancer un script…) toujours confirmées dans un dialogue qui nomme le vrai service ; imports vérifiés d'abord. Voir [Sécurité](Security-FR). |
| **Partout** | Sept [thèmes](Themes-and-languages-FR#thèmes), clair et sombre, ordinateur et téléphone, français et anglais. |

| Vue de pièce | Fiche au toucher | Éditeur | Téléphone |
|---|---|---|---|
| ![Vue de pièce](images/room-view-pc-dark.png) | ![Fiche de la borne](images/card-ev-pc-light.png) | ![Éditeur](images/editor-pc-dark.png) | ![Téléphone, thème clair](images/plan-phone-light.png) |

## Nouveautés de la 0.4.0

- **[Thèmes](Themes-and-languages-FR#thèmes)** : sept thèmes (`theme:`). `ha`, le **nouveau défaut**, se fond comme une
  carte Lovelace classique ; `material` garde le rendu d'avant ; et `ocean`, `slate`, `sand`, `forest`, `night`.
  Retouches, variables CSS publiques `--maquette-*` et CSS personnalisé contrôlé, dans ⚙ Paramètres › Apparence.
- **Icônes d'après l'unité** : dans l'éditeur, un capteur sans classe d'appareil (template, MQTT…) prend une icône
  d'après son unité (W, kWh, °C, lx, ppm, V, A) au lieu d'un thermomètre.
- **[Plus légère au repos](Privacy-security-and-performance-FR#performances)**, surtout sur téléphone : seuls les
  widgets dont le contenu a changé sont reconstruits. Rien ne change à l'écran.
- **[Boutons du plan](Using-the-card-FR#zoom-et-déplacement)** : à la souris, ils s'estompent 5 s après que le pointeur
  a quitté le plan ; + et − gardent leur place.
- **[Fiches](Using-the-card-FR#fiches)** : les widgets côte à côte ont la même hauteur.
- **[Avis de nouvelle version](Reference-FR#avis-de-nouvelle-version)** : avec HACS, les administrateurs sont prévenus
  quand une version plus récente sort (**Mettre à jour** par HACS, ou **Voir sur GitHub**). ⚙ *Paramètres › À propos*
  réunit la version et les liens du projet.
- **Corrections** : préréglages des thermostats traduits, pastilles près du bord ou sur les petits meubles plus coupées
  ni masquées, et d'autres (voir l'[historique](Changelog-FR)).

![Les sept thèmes sur les widgets de la démo, en clair (à gauche) et en sombre (à droite) ; night est toujours sombre](images/themes-pc.png)

Versions précédentes : 0.3.0 (éditeur dans un fichier à part, bibliothèque de widgets, partage, versions dans votre
compte HA), 0.2.x (lumière, étages, barre flottante). Détails dans l'[historique des versions](Changelog-FR). Dans les
pages, les nouveautés sont marquées *Nouveau en 0.2.0*, *Nouveau en 0.3.0* ou *Nouveau en 0.4.0*.

## Par où commencer

1. [Installation](Installation-FR) : HACS ou manuelle, prérequis.
2. [Premiers pas](Getting-started-FR) : votre premier plan, pas à pas.
3. [Guide de l'éditeur](Editor-guide-FR) : chaque outil, raccourci et dialogue.

## S'y retrouver

- **Dessin** : [Dessiner le plan](Drawing-the-plan-FR) · [Meubles](Furniture-FR) · [Nettoyer le plan](Clean-up-the-plan-FR)
- **Home Assistant** : [Entités](Entities-FR) (ce que chaque domaine fait sur le plan) · [Widgets](Widgets-FR) (panneaux et fiches)
- **Utilisation** : [Utiliser la carte](Using-the-card-FR) (vue de pièce, fiches, panneaux, tablette murale) ·
  [Puces du résumé et alertes](Summary-chips-and-alerts-FR) · [Ambiance](Ambience-FR) · [Lumière](Light-FR) ·
  [Revoir la journée et exemples](Replay-and-showcase-FR) · [Thèmes et langues](Themes-and-languages-FR)
- **Pratique** : [Recettes](Recipes-FR) · [Dépannage et FAQ](Troubleshooting-and-FAQ-FR) · [Sécurité](Security-FR) ·
  [Vie privée, sécurité et performances](Privacy-security-and-performance-FR)
- **Référence** : [Référence de configuration](Reference-FR) (chaque clé, valeur et défaut) · 🇬🇧 [Reference](Reference)

## Essayer sans toucher à la maison

Ajoutez la carte (ou le tableau de bord) **Maquette — démo** : un appartement simulé où tout fonctionne et où rien n'est
jamais envoyé à vos appareils ([Premiers pas › La démo](Getting-started-FR#la-démo)). Ou ouvrez la
**[démo en ligne](https://toomuhtsh.github.io/maquette-card/)**, sans Home Assistant.

## À propos de ce wiki

Ce wiki décrit la version 0.4.0 (la version installée s'affiche en haut de ⚙ Paramètres). Les captures viennent de
l'appartement de démo, le plus souvent en anglais. Les clés de configuration sont en anglais ; l'interface suit la
langue de votre profil Home Assistant (français ou anglais).

Maquette est développée avec [Claude Code](https://claude.com/claude-code) sous la direction de l'auteur (voir le
README). Licence : MIT.
