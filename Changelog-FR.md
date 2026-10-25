🇬🇧 [English version](Changelog)

# Historique des versions

Ce qui change à chaque version de Maquette. La liste technique complète est dans le [CHANGELOG.md](https://github.com/TooMuhtsh/maquette-card/blob/main/CHANGELOG.md) (en anglais) ; l'installation dans [Installation](Installation-FR).

| Version | Date | Canal |
|---|---|---|
| [0.4.1](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.4.1) | 25/10/2026 | stable |
| [0.4.0](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.4.0) | 17/10/2026 | stable |
| [0.3.1](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.3.1) | 14/10/2026 | stable |
| [0.3.0](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.3.0) | 14/10/2026 | stable |
| [0.2.2](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.2.2) | 13/10/2026 | stable |
| [0.2.1](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.2.1) | 13/10/2026 | stable |
| [0.2.0](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.2.0) | 09/10/2026 | stable |
| [0.2.0-beta.1](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.2.0-beta.1) | 09/10/2026 | bêta, reprise dans la 0.2.0 |
| [0.1.0](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.1.0) | 08/10/2026 | stable |

## 0.4.1 - 25/10/2026

Les plans faits avec la 0.4.0 fonctionnent tels quels.

- Corrigé : sur une tablette, on ne pouvait pas atteindre le bas de ⚙ Paramètres. Quand un élément au-dessus de la carte a un `transform`, un `filter`, un `backdrop-filter` ou un `contain` (par exemple un thème Home Assistant à effet verre dépoli sur les cartes), les fenêtres de l'éditeur (Paramètres, Ambiance, édition d'un élément, Calques, boîtes de dialogue) suivaient la carte au lieu de l'écran et dépassaient de son bord inférieur. Elles restent maintenant sur l'écran, y compris après un redimensionnement ou un défilement ([#2](https://github.com/TooMuhtsh/maquette-card/issues/2)).
- Corrigé : dans l'[Ambiance](Ambience-FR), la lumière du jour qui passe par une porte ouverte n'éclaire plus seulement la petite pièce dessinée juste derrière (un triangle clair sous la porte). Elle se répand dans tout l'espace ouvert de la pièce voisine, avec une intensité qui dépend de la surface de cet espace, comme la lumière d'une fenêtre ([#2](https://github.com/TooMuhtsh/maquette-card/issues/2)).

## 0.4.0 — 17/10/2026

Les plans faits avec la 0.3.x fonctionnent tels quels. **Nouveau thème par défaut : `ha`** (la carte ressemble à une carte Lovelace classique) ; `theme: material` garde l'ancien rendu. À essayer en ligne : [démo](https://toomuhtsh.github.io/maquette-card/).

- Fenêtre **Quoi de neuf** : au premier affichage d'une nouvelle version, les administrateurs voient ses nouveautés une fois (avec *Choisir un thème* et *Toutes les nouveautés*) ; une nouvelle installation au plan vide ne la voit pas.
- **Avis de nouvelle version** (administrateurs, installations HACS) : les premières lignes des notes de version, *Mettre à jour* par HACS puis *Recharger*, *Voir sur GitHub*, une invitation à mettre une étoile, *Plus tard* jusqu'à la version suivante. Lu dans Home Assistant, aucune requête en ligne ; `update_notice: false` le coupe.
- **Éditeur : ⚙ Paramètres › À propos** : version, état et bouton de mise à jour, liens du projet (dépôt, wiki, démo en ligne, notes de version, problèmes, discussions), invitation à l'étoile, interrupteur de l'avis de nouvelle version.
- **Thèmes** : `theme: material | ha | ocean | slate | sand | forest | night`. `ha` (le nouveau défaut) se fond comme une carte Lovelace classique ; `material` garde l'ancien rendu (fond, bordure, ombre et rayon de votre thème HA) ; Océan, Ardoise, Sable et Forêt suivent le mode clair ou sombre de HA, Nuit est toujours sombre. Un objet `{base: ocean, accent: "#e8710a", radius: 8, …}` retouche n'importe quel thème ([Thèmes et langues](Themes-and-languages-FR#thèmes)).
- **Variables CSS** `--maquette-*` (accent, surface, texte, murs, sol des pièces, portes, volets, meubles, puces, rayon, police…), plus fortes que le thème : à définir dans un thème Home Assistant (`themes.yaml`), avec card-mod ou dans le `css:` de la carte. La liste complète est dans la [Référence](Reference-FR#variables-css), générée depuis le code.
- **CSS personnalisé** : `css:` est ajouté en dernier dans la carte et dans l'aperçu de l'éditeur. Refusé en entier, avec un avertissement dans la console, au-delà de 20 Kio ou avec `@import`, `url()` autre qu'une `data:image`, `expression()`, `javascript:`, `</style` ou des échappements par barre oblique inverse.
- **Éditeur : ⚙ Paramètres › Apparence** : choix du thème avec aperçus clair et sombre, retouches avec *Réinitialiser*, champ de CSS personnalisé et liste cliquable de toutes les variables `--maquette-*` avec leur valeur actuelle.
- **Carte plus légère au repos**, surtout sur téléphone : à chaque mise à jour de Home Assistant, seuls les widgets dont le contenu a changé sont reconstruits, les réponses groupées de statistiques et d'historique redessinent les widgets une seule fois, les formateurs de nombres sont gardés en cache. Rien ne change à l'écran.
- **Boutons du plan** (calques, +, −, Toute la maison) à la souris : ils s'estompent 5 s après que le curseur a quitté le plan et reviennent quand il y revient, au clavier ou d'un appui (un appui sur un bouton estompé ne fait que le faire revenir). + et − gardent leur place ; *Toute la maison* apparaît au-dessus d'eux, en consultation comme dans l'éditeur ([Utiliser la carte](Using-the-card-FR#zoom-et-déplacement)).
- **Fiche d'un élément** : les widgets côte à côte ont la même hauteur, avec le titre en haut à gauche et le contenu centré dans l'espace restant.
- Pastille des petits meubles (moins de 24 px à l'écran) : compactée au lieu d'être masquée.
- Éditeur : la marge de la zone de dessin vaut 8 % du plan (entre 80 cm et 5 m) au lieu de 5 m, le plan garde donc presque sa taille de consultation.
- Corrigé : un capteur sans classe d'appareil (template, MQTT…) avait un thermomètre à côté de son nom dans l'éditeur, même pour une puissance en W ; son icône suit maintenant son unité (W → éclair, kWh, °C, lx, ppm, V, A), et un capteur inconnu prend l'icône par défaut de Home Assistant.
- Corrigé : le widget thermostat et les attributs texte des pastilles affichent le préréglage et l'action traduits par Home Assistant, avec une traduction intégrée des préréglages courants (`manual`, `eco`, `comfort`, `away`…) quand l'intégration n'en fournit pas.
- Corrigé : les pastilles près du bord du plan ne sont plus coupées (halo compris) ; le bandeau d'alerte ne répète plus le nom de l'élément sous le titre de l'alerte ; dans l'éditeur, le bouton *Ajouter un widget* sous le dernier widget ne chevauche plus le contour de sélection de ce widget.

## 0.3.1 — 14/10/2026

- Corrigé : l'enregistrement échouait (« Assignment to constant variable ») dans un tableau de bord créé par *Ajouter un tableau de bord › Maquette*.

## 0.3.0 — 14/10/2026

- **Plus rapide** : l'éditeur est un fichier à part (`maquette-editeur.js`) chargé seulement quand vous l'ouvrez ; la carte fait environ un tiers de sa taille d'avant. L'installation manuelle demande les deux fichiers ([Installation](Installation-FR)).
- **Plus légère au repos** : billes des flux à 10 pas par seconde, aube et crépuscule par paliers, pluie et neige sans SMIL, tout en pause quand la page est cachée, une vingtaine de fois moins d'écritures dans le DOM à chaque mise à jour au repos. Nouveau réglage `effects` (`auto`, `full`, `light` ; `light` par défaut sur écran tactile).
- **Bibliothèque de widgets** avec copies liées, et **partage** de modèles, widgets et objets en YAML ou en code compact, avec des espaces réservés pour vos entités ([Guide de l'éditeur](Editor-guide-FR#bibliothèque-de-widgets)).
- **Image de fond** : le sol des pièces est translucide par-dessus (`room_opacity`, 0,6 par défaut), la teinte des températures reste ([Étages](Floors-FR#image-de-fond)).
- **Barre de l'éditeur sur deux lignes** sur ordinateur, les commandes de panneaux avec leur nom (le bouton Raccourcis clavier était coupé à 1440 px).
- **Entités introuvables** dans *Nettoyer le plan*, remplacées partout en un seul pas.
- **Versions** rangées dans votre compte Home Assistant.
- **Sécurité** : une entité `switch.*` demande s'il faut confirmer chaque appui, les éléments ignorés sont listés avant l'enregistrement, les coordonnées sont bornées à ± 1 km, toute commande importée d'un partage est confirmée.
- Corrigé : un meuble sur un thermostat affiche sa consigne, les meubles fins gardent leur badge de valeur, boutons de zoom dans l'en-tête de l'éditeur sur téléphone, billes des flux de la vitrine de nouveau en mouvement, un `level` invalide signalé comme les autres valeurs retirées, plus de boutons de zoom au survol d'un plan vide.

## 0.2.2 — 13/10/2026

- **Sélection** et **Main** partagent un seul bouton dans l'éditeur, sur tous les écrans : touchez à nouveau le bouton actif pour passer de la sélection au déplacement de la vue (V / H).
- Corrigé : Espace + glisser ne déplaçait pas la vue après un clic sur un bouton de zoom (Espace appuyait à nouveau sur le bouton). Un bouton atteint avec Tab s'active toujours avec Espace.

## 0.2.1 — 13/10/2026

**Lumière** ([Lumière](Light-FR))
- Les halos des lampes et la lumière des fenêtres s'étendent maintenant aux pièces ouvertes l'une sur l'autre (bord commun sans mur ni ouverture, comme un salon et une cuisine ouverte dessinés en deux pièces), et s'arrêtent toujours aux murs.
- *Halo limité à une pièce* propose *Automatique (pièce où elle est posée)* et *Aucune : halo libre* (`room: false`).

**Interaction**
- `interaction.zoom_buttons` (`auto`, `map`, `header`, `hidden`), séparé de *Vue figée*. Par défaut, les boutons sont dans l'en-tête sur téléphone pour ne plus cacher le plan ([Utiliser la carte](Using-the-card-FR#zoom-et-déplacement)).

**Éditeur**
- Boutons **Copier** et **Coller** sur téléphone et tablette ([Guide de l'éditeur](Editor-guide-FR)).
- Outil Main sur écran tactile (H) pour déplacer la vue sans rien sélectionner.

**Meubles et étages**
- Pergola (les lames s'affinent quand le cover lié s'ouvre) et abri de jardin, catégorie *Extérieur* ([Meubles](Furniture-FR)).
- Étage *Extérieur* en un clic dans la gestion des étages ([Étages](Floors-FR)).

## 0.2.0 — 09/10/2026

Les plans faits en 0.1.0 marchent tels quels. Un seul changement à connaître : **Enregistrer** quitte maintenant l'éditeur (**Appliquer** ou Ctrl+S pour continuer à modifier).

**Lumière** ([Lumière](Light-FR))
- Taches de soleil au sol derrière les fenêtres qui voient le soleil, coupées par les volets ; lumière douce du ciel par toutes les fenêtres, même à l'ombre ; la lune dans sa vraie direction la nuit ; halos des lampes à la couleur de l'ampoule, qui se mélangent.
- Les nuages adoucissent le soleil direct, les avancées de toit coupent le soleil haut de l'été, la météo reste dehors, la lumière du jour passe dans la pièce voisine par une porte ouverte ou une verrière.
- Curseurs pour la lumière du ciel, rediffusée et directe, leur teinte en kelvin et la diffusion de la lumière du ciel, avec aperçu en direct.

**Étages**
- Un plan par étage (`floors`), à la même échelle. Un petit « ascenseur » en haut à droite du plan change d'étage (ou des onglets en haut, `floor_selector: tabs`). La carte se souvient du dernier étage vu ; `default_floor` l'emporte s'il est indiqué. Un plan sans `floors` ne change pas.
- Les puces du résumé et les alertes comptent tous les étages ; une pastille sur le bouton d'un étage signale une ouverture ou une alerte ; toucher un élément d'un autre étage y emmène.
- Escaliers (`floor:` sur un escalier) : un appui fait changer d'étage.
- Fenêtres de toit (`skylight`) : pente et hauteur, tache de soleil qui suit le soleil, la lune la nuit, store relié.
- Panneaux latéraux communs à la maison ou propres à un étage ; *Revoir la journée* sur tous les étages ; démo à deux niveaux.

**Ouvertures**
- Plusieurs capteurs sur une ouverture (`contact` en liste) : ouverte dès que l'un l'est.
- Portes vitrées (toute hauteur ou petite vitre en haut), allège et hauteur par fenêtre, avancée de toit, lames de volet.

**Éditeur**
- Plus de panneau latéral : une petite barre à côté de la sélection, puis une fenêtre d'édition à onglets avec aperçu en direct, pour tous les éléments.
- Fenêtre Ambiance à 6 onglets avec une pièce d'essai (heure, météo).
- Gérer les étages (ajouter un étage vide, avec les murs extérieurs ou en copie ; renommer, réordonner, supprimer), annulation entre étages, copier-coller d'un étage à l'autre (Ctrl+C / Ctrl+V).
- Image de fond à décalquer, par étage (`background`) : envoi depuis l'éditeur, opacité, position, rotation ; **calibrage en 2 points** pour retrouver l'échelle réelle, ou alignement sur un mur. Les images viennent uniquement de votre Home Assistant.
- Verrouiller un élément, **Appliquer** (Ctrl+S), couleurs nommées, appareils visibles seulement dans la vue de leur pièce.

**Nettoyer le plan**
- Étage par étage. Contrôles facultatifs : fenêtres sans côté dehors, volets reliés à rien, escaliers vers un étage disparu, fenêtres intérieures qui ont aussi un côté dehors.

**Corrections**
- Une fenêtre entre deux pièces intérieures qui a aussi un côté dehors n'est plus éclairée deux fois ; la barre flottante de l'éditeur ne recouvre plus la sélection.

**Mise à jour** : HACS propose la 0.2.0 comme une mise à jour normale (voir [Installation](Installation-FR)). Si vous aviez essayé la bêta, vous pouvez éteindre l'interrupteur *Pre-release*.

## 0.1.0 — 08/10/2026

Première version publique.

- **Plan en direct** : pièces teintées selon la température, ouvertures en rouge quand elles sont ouvertes, volets, lumières, pastilles d'appareils, meubles connectés, puces du résumé.
- **Vue d'une pièce**, **panneaux latéraux et widgets** (environ 65 prêts à l'emploi), **fiches** sur chaque élément.
- **Éditeur intégré** (administrateurs) : outils de dessin, catalogue, ateliers, groupes et calques, *Nettoyer le plan*, import et export YAML / JSON, versions et brouillons.
- **Ambiance** : jour et nuit, météo dehors, traces, flux d'énergie, personnes.
- **Revoir la journée**, alertes, animations, mode tablette murale, vitrine et démo intégrée.
- Anglais et français, thèmes clair et sombre, téléphones et tablettes. Tout reste dans Home Assistant.
- **Sécurité** : chaque plan est contrôlé avant d'être dessiné, les services sensibles sont toujours confirmés, `confirm: true` et `protected: true` (voir [Sécurité](Security-FR)).
