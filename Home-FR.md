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
| **Éditeur** | Murs, pièces, ouvertures, 48 meubles vus du dessus et les vôtres, barre flottante et fenêtres d'édition avec aperçu en direct, calques, groupes, magnétisme, annulation, modèles, import des pièces Home Assistant, *Nettoyer le plan*, export et import YAML / JSON. Réservé aux administrateurs. |
| **Sécurité** | Actions sensibles (déverrouiller, ouvrir un garage, désarmer, lancer un script…) toujours confirmées dans un dialogue qui nomme le vrai service ; imports vérifiés avant d'être appliqués. Voir [Sécurité](Security-FR). |
| **Partout** | Material Design 3 sur votre thème HA ou l'un des sept [thèmes](Themes-and-languages-FR#thèmes), clair et sombre, ordinateur et téléphone, français et anglais. |

| Vue de pièce | Fiche au toucher | Éditeur | Téléphone |
|---|---|---|---|
| ![Vue de pièce](images/room-view-pc-dark.png) | ![Fiche de la borne](images/card-ev-pc-light.png) | ![Éditeur](images/editor-pc-dark.png) | ![Téléphone, thème clair](images/plan-phone-light.png) |

> Les captures viennent de la démo ; celles de la 0.2.0 montrent l'interface en français, les plus anciennes l'interface en anglais.

- [Historique des versions](Changelog-FR) : ce qui change à chaque version.
- [Démo en ligne](https://toomuhtsh.github.io/maquette-card/) : l'appartement de démo dans votre navigateur, sans rien installer.

## Nouveautés de la 0.4.0

| | |
|---|---|
| **[Thèmes et CSS](Themes-and-languages-FR#thèmes)** | Sept thèmes (`theme:`) : `ha` (le **nouveau défaut**, se fond comme une carte Lovelace classique), `material` (le rendu jusqu'ici), et `ocean`, `slate`, `sand`, `forest`, `night`. Des retouches par-dessus un thème, des variables CSS publiques `--maquette-*` (depuis un thème Home Assistant, card-mod ou la carte), et un CSS personnalisé contrôlé avant d'être appliqué. Éditeur : ⚙ Paramètres › Apparence. |
| **Icônes d'après l'unité** | Dans l'éditeur, un capteur sans classe d'appareil (template, MQTT…) prend une icône d'après son unité (W, kWh, °C, lx, ppm, V, A) au lieu d'un thermomètre. |
| **[Plus légère au repos](Privacy-security-and-performance-FR#performances)** | Surtout sur téléphone : à chaque mise à jour de Home Assistant, seuls les widgets dont le contenu a changé sont reconstruits, et les réponses de statistiques et d'historique les redessinent une seule fois. Rien ne change à l'écran. |
| **[Boutons du plan](Using-the-card-FR#zoom-et-déplacement)** | À la souris, les boutons du plan s'estompent 5 s après que le pointeur a quitté le plan et reviennent quand il y revient. + et − gardent leur place. |
| **[Fiches](Using-the-card-FR#fiches)** | Les widgets côte à côte dans une fiche ont la même hauteur, titre en haut à gauche, contenu centré. |
| **[Avis de nouvelle version](Reference-FR#avis-de-nouvelle-version)** | Avec HACS, les administrateurs voient une petite fenêtre quand une version plus récente sort : le début des notes de version, **Mettre à jour** (par HACS) ou **Voir sur GitHub**. ⚙ *Paramètres › À propos* réunit la version et les liens du projet. |
| **Corrections** | Préréglages et actions des thermostats traduits, pastilles près du bord du plan plus coupées, pastilles des petits meubles compactées au lieu d'être masquées, bandeau d'alerte sans le nom répété, marge de l'éditeur à la taille du plan. |

![Les sept thèmes, en clair et en sombre](images/themes-pc.png)

Essayez dans votre navigateur, sans rien installer : **[démo en ligne](https://toomuhtsh.github.io/maquette-card/)**.

## Nouveautés de la 0.3.0

| | |
|---|---|
| **[Vitesse](Privacy-security-and-performance-FR#performances)** | L'éditeur est un fichier à part, chargé seulement quand vous l'ouvrez : la carte fait environ un tiers de sa taille d'avant. Un plan au repos n'occupe presque plus le processeur (billes des flux à 10 pas par seconde, pluie et neige sur le compositeur, page cachée = pause). Nouveau réglage `effects` : `light` par défaut sur téléphone et tablette. |
| **[Bibliothèque de widgets](Editor-guide-FR#bibliothèque-de-widgets)** | Tous les modèles de widgets dans une fenêtre, avec un vrai aperçu ; copies liées (`template`) mises à jour en un clic. |
| **[Partage](Editor-guide-FR#partager-et-importer-un-partage)** | Partager modèles, widgets et objets en YAML ou en code compact (`MAQ1:`), vos entités remplacées par des espaces réservés ; l'import montre tout et demande avant d'appliquer. |
| **[Nettoyer le plan](Clean-up-the-plan-FR#entités-introuvables)** | *Entités introuvables* : où chacune sert, remplacée partout en un seul pas. |
| **[Versions](Editor-guide-FR#annuler-brouillon-enregistrement-et-versions)** | Les versions enregistrées suivent votre compte Home Assistant, sur tous vos appareils. |
| **[Sécurité](Security-FR)** | Un `switch.*` donné à un élément demande s'il faut confirmer chaque appui ; les éléments ignorés sont listés avant l'enregistrement ; coordonnées bornées à ± 1 km. |
| **[Image de fond](Floors-FR#image-de-fond)** | Le sol des pièces est translucide au-dessus de l'image (`background.room_opacity`, 60 % par défaut) ; les couleurs de température restent. |
| **[Éditeur](Editor-guide-FR#sur-téléphone-ou-tablette)** | Sur téléphone, les boutons de zoom sont dans l'en-tête de la carte, pas sur le plan. |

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

Les nouvelles pages et sections sont marquées *Nouveau en 0.2.0* ; ce qui est venu après la 0.2.2 est marqué *Nouveau en 0.3.0*, et ce qui est venu après la 0.3.1 *Nouveau en 0.4.0*.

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

Ou ouvrez la **[démo en ligne](https://toomuhtsh.github.io/maquette-card/)** : le même appartement dans votre navigateur, sans Home Assistant.

## À propos de ce wiki

Les clés de configuration sont en anglais ; l'interface de la carte suit la langue de votre profil Home Assistant
(français ou anglais). Ce wiki décrit la version 0.4.0 ; les changements d'une version à l'autre sont listés dans le
[CHANGELOG.md](https://github.com/TooMuhtsh/maquette-card/blob/main/CHANGELOG.md) du dépôt. La version installée
s'affiche en haut de ⚙ Paramètres dans l'éditeur.

Maquette est développée avec [Claude Code](https://claude.com/claude-code) sous la direction de l'auteur (voir le
README). Licence : MIT.
