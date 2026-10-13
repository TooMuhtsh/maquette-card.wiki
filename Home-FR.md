🇬🇧 [English version](Home)

# Maquette

**Un plan vivant de la maison pour Home Assistant.**

Maquette est une carte Lovelace personnalisée (`custom:maquette-card`) qui montre la maison vue du dessus, en direct :
les lumières allumées dans leur pièce, les fenêtres ouvertes en rouge, les volets à leur vraie position, chaque pièce
teintée selon sa température, l'énergie qui circule vers les appareils qui la consomment. Le plan se dessine directement
dans le tableau de bord avec un éditeur intégré : pas d'image de plan à préparer, pas d'outil externe, pas de YAML à
écrire (mais tout reste du YAML lisible si vous le souhaitez).

![L'appartement de démonstration en thème sombre : pièces teintées, lumières, baie ouverte, flux d'énergie, panneaux](images/plan-pc-dark.png)

## Ce que fait Maquette

| | |
|---|---|
| **Plan en direct** | Pièces teintées selon la température, ouvertures rouges quand elles sont ouvertes, volets dessinés selon leur position, halos des lumières limités à leur pièce, pastilles de puissance, meubles connectés (borne, frigo, TV…). |
| **Vue de pièce** | Un appui sur une pièce : elle s'agrandit avec ses appareils, ses ouvertures, ses boutons automatiques, vos propres boutons, ses scènes et ses automatisations. |
| **Fiches** | Toute ouverture, pastille ou meuble peut ouvrir sa propre fiche faite de widgets (commande de volet ou de portail, courbes, compteurs, VE…). |
| **Panneaux latéraux** | 11 types de widgets et 65 widgets prêts à l'emploi : tarif en direct, VE, jauge, tuile avec courbe, thermostat, serrure, climat des pièces, tableaux jour / semaine / mois / année tirés des statistiques de HA… |
| **Ambiance** | Facultative : jour et nuit d'après `sun.sun`, vraie météo sur les espaces extérieurs, traces de ce qui vient de changer, flux d'énergie, personnes à la maison ou absentes dans leur vraie direction, et [lumière](Light-FR) : soleil et ciel par les fenêtres, lune, halos colorés des lampes. |
| **Alertes et replay** | Alertes plein plan (fumée, fuite, ouverture alors que la maison est vide…) et rejeu des dernières heures de tout le plan. |
| **Éditeur** | Murs, pièces, ouvertures, 47 meubles vus du dessus et les vôtres, barre flottante et fenêtres d'édition avec aperçu en direct, calques, groupes, magnétisme, annulation, modèles, import des pièces Home Assistant, *Nettoyer le plan*, export et import YAML / JSON. Réservé aux administrateurs. |
| **Sécurité** | Actions sensibles (déverrouiller, ouvrir un garage, désarmer, lancer un script…) toujours confirmées dans un dialogue qui nomme le vrai service ; imports vérifiés avant d'être appliqués. Voir [Sécurité](Security-FR). |
| **Partout** | Material Design 3 sur votre thème HA, clair et sombre, ordinateur et téléphone, français et anglais. |

| Vue de pièce | Fiche au toucher | Éditeur | Téléphone |
|---|---|---|---|
| ![Vue de pièce](images/room-view-pc-dark.png) | ![Fiche de la borne](images/card-ev-pc-light.png) | ![Éditeur](images/editor-pc-dark.png) | ![Téléphone, thème clair](images/plan-phone-light.png) |

> Les captures viennent de la démo ; celles de la 0.2.0 montrent l'interface en français, les plus anciennes l'interface en anglais.

- [Historique des versions](Changelog-FR) : ce qui change à chaque version.

## Nouveautés des 0.2.1 et 0.2.2

| | |
|---|---|
| **[Lumière](Light-FR)** | Les halos des lampes et la lumière des fenêtres s'étendent aux pièces ouvertes l'une sur l'autre (bord commun sans mur ni ouverture) et s'arrêtent toujours aux murs. `room: false` donne un halo libre. |
| **[Boutons de zoom](Using-the-card-FR#zoom-et-déplacement)** | `interaction.zoom_buttons` : sur le plan, dans l'en-tête ou cachés ; dans l'en-tête par défaut sur téléphone. |
| **[Éditeur](Editor-guide-FR)** | Boutons Copier / Coller sur téléphone et tablette ; Sélection et Main partagent un bouton (V / H) ; Espace + glisser marche après un clic sur un bouton de zoom. |
| **[Meubles](Furniture-FR) et [Étages](Floors-FR)** | Pergola dont les lames suivent un cover, abri de jardin, et un étage *Extérieur* en un clic. |

## Nouveautés de la 0.2.0

| | |
|---|---|
| **[Lumière](Light-FR)** | Soleil par les fenêtres, lumière du ciel en faisceau diffus (`sky_diffusion`), lumière rediffusée, lumière entre pièces par les portes ouvertes et les verrières, lune d'après sa vraie position et sa phase, halos de lampes colorés qui se mélangent ; intensités et teintes en kelvins ; les nuages graduent le soleil, la météo n'est plus peinte à l'intérieur. |
| **Étages** | Un plan par étage avec un sélecteur en « ascenseur », des escaliers qui mènent à un autre étage, puces et alertes pour toute la maison, fenêtres de toit (`skylight`), image de fond à décalquer avec calibrage en 2 points. Voir [Étages](Floors-FR). |
| **[Ouvertures](Drawing-the-plan-FR#ouvertures)** | Plusieurs capteurs sur une ouverture (`contact` en liste), `bay` ; pour la lumière : `sill` / `height`, portes vitrées (`glazed`), avancées de toit, lames des volets. |
| **[Éditeur](Editor-guide-FR#barre-flottante-et-fenêtres-dédition)** | Plus de panneau latéral : barre flottante, puis fenêtre d'édition à onglets avec aperçu en direct pour tous les éléments ; sélection multiple ; *Calques* et *Ambiance* en fenêtres (6 onglets, pièce fictive) ; verrou, **Appliquer** (Ctrl+S), couleurs nommées, pastilles seulement dans la vue de leur pièce. |
| **[Nettoyer le plan](Clean-up-the-plan-FR)** | Contrôles facultatifs : côté dehors des fenêtres, volets reliés à rien. |

| Lumière du jour | Fenêtre d'édition |
|---|---|
| ![Lumière du jour dans l'appartement de démo](images/light-day-pc-dark-fr.png) | ![Fenêtre d'édition d'une pièce](images/editor-room-dialog-pc-dark-fr.png) |

Les nouvelles pages et sections sont marquées *Nouveau en 0.2.0*.

## Par où commencer

1. [Installation](Installation-FR) : HACS ou manuelle, prérequis.
2. [Premiers pas](Getting-started-FR) : votre premier plan, pas à pas.
3. [Guide de l'éditeur](Editor-guide-FR) : chaque outil, raccourci et dialogue.

## S'y retrouver

- **Dessin** : [Dessiner le plan](Drawing-the-plan-FR) (pièces, murs, ouvertures, textes, calques) · [Meubles](Furniture-FR) ·
  [Nettoyer le plan](Clean-up-the-plan-FR)
- **Home Assistant** : [Entités](Entities-FR) (ce que chaque domaine fait sur le plan) · [Widgets](Widgets-FR) (panneaux et fiches)
- **Utilisation** : [Utiliser la carte](Using-the-card-FR) (vue de pièce, fiches, panneaux, tablette murale) ·
  [Puces du résumé et alertes](Summary-chips-and-alerts-FR) · [Ambiance](Ambience-FR) · [Lumière](Light-FR) ·
  [Revoir la journée et exemples](Replay-and-showcase-FR) · [Thèmes et langues](Themes-and-languages-FR)
- **Pratique** : [Recettes](Recipes-FR) · [Dépannage et FAQ](Troubleshooting-and-FAQ-FR) · [Sécurité](Security-FR) ·
  [Vie privée, sécurité et performances](Privacy-security-and-performance-FR)
- **Référence** : [Référence de configuration](Reference-FR) (chaque clé, valeur et défaut) · 🇬🇧 [Reference](Reference)

## Essayer sans toucher à la maison

Ajoutez la carte **Maquette — démo** (ou le tableau de bord **Maquette — démo**) : un appartement simulé où tout
fonctionne et où rien n'est jamais envoyé à vos appareils. Voir [Premiers pas › La démo](Getting-started-FR#la-démo).

## À propos de ce wiki

Les clés de configuration sont en anglais ; l'interface de la carte suit la langue de votre profil Home Assistant
(français ou anglais). Ce wiki décrit la version 0.2.0 ; les changements d'une version à l'autre sont listés dans le
[CHANGELOG.md](https://github.com/TooMuhtsh/maquette-card/blob/main/CHANGELOG.md) du dépôt. La version installée
s'affiche en haut de ⚙ Paramètres dans l'éditeur.

Maquette est développée avec [Claude Code](https://claude.com/claude-code) sous la direction de l'auteur (voir le
README). Licence : MIT.
