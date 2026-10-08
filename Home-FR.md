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
| **Ambiance** | Facultative : jour et nuit d'après `sun.sun`, vraie météo sur les espaces extérieurs, traces de ce qui vient de changer, flux d'énergie, personnes à la maison ou absentes dans leur vraie direction. |
| **Alertes et replay** | Alertes plein plan (fumée, fuite, ouverture alors que la maison est vide…) et rejeu des dernières heures de tout le plan. |
| **Éditeur** | Murs, pièces, ouvertures, 45 meubles vus du dessus et les vôtres, calques, groupes, magnétisme, annulation, modèles, import des pièces Home Assistant, *Nettoyer le plan*, export et import YAML / JSON. Réservé aux administrateurs. |
| **Sécurité** | Actions sensibles (déverrouiller, ouvrir un garage, désarmer, lancer un script…) toujours confirmées dans un dialogue qui nomme le vrai service ; imports vérifiés avant d'être appliqués. Voir [Sécurité](Security-FR). |
| **Partout** | Material Design 3 sur votre thème HA, clair et sombre, ordinateur et téléphone, français et anglais. |

| Vue de pièce | Fiche au toucher | Éditeur | Téléphone |
|---|---|---|---|
| ![Vue de pièce](images/room-view-pc-dark.png) | ![Fiche de la borne](images/card-ev-pc-light.png) | ![Éditeur](images/editor-pc-dark.png) | ![Téléphone, thème clair](images/plan-phone-light.png) |

> Les captures viennent de la démo, avec l'interface en anglais ; l'interface de la carte est aussi en français.

## Par où commencer

1. [Installation](Installation-FR) : HACS ou manuelle, prérequis.
2. [Premiers pas](Getting-started-FR) : votre premier plan, pas à pas.
3. [Guide de l'éditeur](Editor-guide-FR) : chaque outil, raccourci et dialogue.

## S'y retrouver

- **Dessin** : [Dessiner le plan](Drawing-the-plan-FR) (pièces, murs, ouvertures, textes, calques) · [Meubles](Furniture-FR) ·
  [Nettoyer le plan](Clean-up-the-plan-FR)
- **Home Assistant** : [Entités](Entities-FR) (ce que chaque domaine fait sur le plan) · [Widgets](Widgets-FR) (panneaux et fiches)
- **Utilisation** : [Utiliser la carte](Using-the-card-FR) (vue de pièce, fiches, panneaux, tablette murale) ·
  [Puces du résumé et alertes](Summary-chips-and-alerts-FR) · [Ambiance](Ambience-FR) ·
  [Revoir la journée et exemples](Replay-and-showcase-FR) · [Thèmes et langues](Themes-and-languages-FR)
- **Pratique** : [Recettes](Recipes-FR) · [Dépannage et FAQ](Troubleshooting-and-FAQ-FR) · [Sécurité](Security-FR) ·
  [Vie privée, sécurité et performances](Privacy-security-and-performance-FR)
- **Référence** : [Référence de configuration](Reference-FR) (chaque clé, valeur et défaut) · 🇬🇧 [Reference](Reference)

## Essayer sans toucher à la maison

Ajoutez la carte **Maquette — démo** (ou le tableau de bord **Maquette — démo**) : un appartement simulé où tout
fonctionne et où rien n'est jamais envoyé à vos appareils. Voir [Premiers pas › La démo](Getting-started-FR#la-démo).

## À propos de ce wiki

Les clés de configuration sont en anglais ; l'interface de la carte suit la langue de votre profil Home Assistant
(français ou anglais). Ce wiki décrit la version 0.1.0 ; les changements d'une version à l'autre sont listés dans le
[CHANGELOG.md](https://github.com/TooMuhtsh/maquette-card/blob/main/CHANGELOG.md) du dépôt. La version installée
s'affiche en haut de ⚙ Paramètres dans l'éditeur.

Maquette est développée avec [Claude Code](https://claude.com/claude-code) sous la direction de l'auteur (voir le
README). Licence : MIT.
