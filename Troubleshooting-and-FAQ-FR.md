🇬🇧 [English version](Troubleshooting-and-FAQ)

# Dépannage et FAQ

- [Installation et chargement](#installation-et-chargement)
- [Éditeur](#éditeur)
- [Affichage](#affichage)
- [Entités et widgets](#entités-et-widgets)
- [Configuration](#configuration)
- [Questions](#questions)

## Installation et chargement

### « Custom element doesn't exist: maquette-card »
La ressource n'est pas chargée. Vérifiez *Paramètres › Tableaux de bord › ⋮ › Ressources* (`/local/maquette-card.js`, type
**Module JavaScript**), puis rechargez la page en vidant le cache (Ctrl+F5, ou fermez et rouvrez l'application
compagnon).

### La carte a l'air ancienne après une mise à jour
Le navigateur a encore l'ancien fichier. Rechargez sans le cache ; pour une installation manuelle, changez l'URL de la
ressource (`?v=2`). ⚙ Paramètres (en haut de la fenêtre) et la bannière de la console indiquent la version réellement
chargée.

### Quelle version de Home Assistant ?
2023.9 ou plus récente, comme déclaré à HACS (la carte utilise le formatage des états de Home Assistant,
`hass.formatEntityState`). Les vannes (`valve.*` dans un widget `cover`) demandent la 2024.1, où ce domaine apparaît. La
carte s'appuie aussi sur les registres des entités, appareils et pièces et sur le formatage des états de Home Assistant.
Navigateurs : Chrome / Edge 111+, Safari 16.4+, Firefox 121+.

### Les tableaux de bord « Maquette » ne sont pas dans *Ajouter un tableau de bord*
Les anciennes versions de Home Assistant ne listent pas les stratégies de tableau de bord personnalisées. Ajoutez plutôt
la carte à n'importe quel tableau de bord (*Ajouter une carte › Maquette*), de préférence dans une vue de type
**Panneau**.

## Éditeur

### Je ne vois pas le bouton Modifier le plan
Il n'est affiché qu'aux **administrateurs**, pas dans l'aperçu du sélecteur de cartes, pas pendant que le tableau de bord
lui-même est en mode édition (cliquez sur **Terminé**), et pas quand `editor: false` est réglé. Pour le retrouver, ouvrez
la carte dans l'éditeur de code et retirez `editor: false`.

### « Plan modifié ailleurs » à l'enregistrement
La carte du tableau de bord a changé depuis l'ouverture de l'éditeur (autre navigateur, autre onglet, éditeur YAML).
Choisissez **Exporter mon plan** pour garder une copie, puis **Écraser avec mon plan** ou **Annuler**.

### L'enregistrement échoue sur un tableau de bord YAML
Les tableaux de bord en mode YAML ne peuvent pas être écrits par l'interface. Utilisez *Exporter / importer*, copiez le
YAML et collez-le dans le fichier de votre tableau de bord.

### J'ai perdu mes modifications
- Pas enregistrées : rouvrez l'éditeur dans le même navigateur, un brouillon est proposé (**Reprendre**).
- Enregistrées, puis regrettées : *Exporter / importer › Versions précédentes* (les cinq dernières, dans ce navigateur).
- Après un nettoyage : [Plans d'avant nettoyage](Clean-up-the-plan-FR#annuler-de-trois-façons).

### « n éléments sans coordonnées valides… sont ignorés : ils seront retirés à l'enregistrement »
Des pièces ont moins de trois points valides, ou des murs, ouvertures, pastilles ou textes n'ont pas de coordonnées
valides (souvent après une modification du YAML à la main). Corrigez-les en YAML avant d'enregistrer si vous voulez les
garder.

### Mon import est refusé
Le texte doit être un plan Maquette (`type: custom:maquette-card`), avec des listes là où des listes sont attendues. Les
plans écrits avec les anciennes clés françaises (`pieces`, `murs`…) des versions de développement sont refusés :
convertissez-les d'abord vers les clés anglaises
([CHANGELOG › Former French keys](https://github.com/TooMuhtsh/maquette-card/blob/main/CHANGELOG.md#former-french-keys)).

### Les ouvertures ne sont pas reliées à mes capteurs quand je les trace
Ils sont cherchés dans la pièce que l'ouverture borde : donnez à la pièce son `area` Home Assistant (ou nommez-la comme la
pièce Home Assistant). Les entités déjà sur le plan sont écartées. Utilisez les suggestions de la fenêtre d'édition de
l'ouverture (onglet *Capteurs*), ou choisissez l'entité à la main.

### Où est passé le panneau latéral ? *(0.2.0)*
Il n'existe plus. Cliquez un élément : une petite barre flottante apparaît à côté ; *Modifier*, un double-clic ou Entrée
ouvre sa fenêtre d'édition, avec un aperçu en direct. *Calques* et *Ambiance et animations* sont aussi des fenêtres. Voir
[Guide de l'éditeur › Barre flottante et fenêtres d'édition](Editor-guide-FR#barre-flottante-et-fenêtres-dédition).

### Enregistrer ferme l'éditeur *(0.2.0)*
Oui : **Enregistrer** enregistre et quitte. Pour enregistrer sans quitter, utilisez **Appliquer** (Ctrl+S).

### Un élément ne bouge plus à la souris
Il est verrouillé (`locked: true`, cadenas dans sa barre flottante), ou son calque l'est dans *Calques*. Un clic sur un
élément verrouillé va à ce qui est dessous : sélectionnez-le depuis *Calques › Éléments du plan*.

## Affichage

### Le plan est minuscule, ou il y a beaucoup de vide
Utilisez une vue **Panneau** ; vérifiez `margin` ; de très grands `furniture` ou des `texts` loin des pièces agrandissent
le cadre.

### Les boutons de zoom ont disparu
À la souris, ils apparaissent quand le pointeur survole le plan. `interaction.lock_view: true` les masque, `interaction.zoom_buttons: hidden` aussi. Sur téléphone ils sont par défaut dans l'en-tête (0.2.1).

### Une pièce n'est pas colorée
Elle n'a pas de `temperature`, elle est `outside: true` ou c'est une sous-zone, ou `temperature_tint: false` est réglé.
Vérifiez que l'état du capteur est un nombre (ou utilisez `temperature_attribute`).

### Une ouverture reste grise en pointillés
Son contact est `unavailable` ou `unknown`.

### Une pastille ne s'allume jamais
Vérifiez la [règle de l'état actif](Entities-FR#règle-de-létat-actif) : sans `threshold`, seuls `on`, `open`, `playing`,
`heating`… comptent. Pour un thermostat, utilisez `active_attribute: hvac_action`, pour une prise `active: <capteur de
puissance>` avec `threshold`.

### La météo ne s'affiche pas
Elle n'est peinte que sur les pièces avec `outside: true`, jamais sur les pièces intérieures. La fenêtre Ambiance de
l'éditeur prévient quand il n'y en a aucune.

### L'ambiance ne s'affiche pas dans l'éditeur
Elle n'est dessinée dans l'éditeur que tant que la fenêtre *Ambiance et animations* est ouverte.

### Pas de soleil ni de lumière du jour dans une pièce *(0.2.0)*
Le jour n'entre que par les ouvertures `window` et les portes vitrées (`glazed`) qui ont un côté `outside` ; vérifiez
`ambience.north`, puis le volet (fermé = pas de soleil) et la météo (`cloud_coverage` à 90 % ou plus, pluie, brouillard ou
neige = pas de soleil direct). *Nettoyer le plan* peut poser les côtés dehors manquants. Voir [Lumière](Light-FR#conseils).

### La lumière est trop forte, trop pâle ou trop nette
Réglez `light.sky`, `light.bounce` et `light.sun` (0 à 2), et `light.sky_diffusion` (0,6 par défaut ; plus haut =
faisceau plus doux), ou les curseurs de *Ambiance et animations › Lumière* avec la pièce fictive. `light: false` l'éteint.

### Les personnes absentes ne sont pas au bon endroit
Leur direction vient de leurs `latitude` / `longitude` et de la position de la maison dans Home Assistant ; vérifiez
`ambience.north` (la direction du nord sur votre dessin).

### Les animations sont trop présentes / ne se jouent pas
`animation_level: reduced` ou `none` ; le réglage système « réduire les animations » arrête aussi les boucles. Les
animations se mettent en pause quand la carte est hors de l'écran.

## Entités et widgets

### Une ligne de scène ou de script n'a pas de bouton dans une fiche
Dans une fiche, les lignes affichent seulement des valeurs (ni interrupteur, ni bouton *Activer*). Mettez scènes, scripts
et boutons dans un panneau latéral ou le panneau d'une pièce, ou utilisez les `actions` d'une pièce.

### Un dialogue me demande de confirmer
Le service est sensible (déverrouiller, ouvrir une porte de garage, désarmer, lancer un script…) ou l'élément a
`confirm: true`. Le dialogue nomme le vrai service et les entités ; voir [Sécurité](Security-FR).

### Le widget véhicule n'affiche jamais « En charge »
`power` est converti en watts selon son unité (W, kW ou MW ; sans unité = W) et comparé à `threshold` (50 W par défaut).
Vérifiez que le capteur a une unité et que `threshold` est en watts.

### Le tableau des périodes affiche des tirets
`stat` demande une entité avec des statistiques à long terme (un `state_class` `total` ou `total_increasing`). Sinon,
utilisez quatre entités (`day`, `week`, `month`, `year`).

### Ma serrure demande un code
Le widget `lock` n'envoie jamais de code : commandez-la depuis son plus d'infos.

### Avertissements de clé inconnue dans la console du navigateur
`maquette-card : unknown key « … » (ignored)` : une faute de frappe ou une clé qui n'existe pas. La
[Référence](Reference-FR) liste toutes les clés.

## Configuration

### Puis-je modifier le YAML à la main ?
Oui : ouvrez la carte dans l'éditeur de code du tableau de bord, ou utilisez *Exporter / importer*. Les coordonnées sont en
cm, `y` vers le bas.

### Plusieurs plans (étages) ?
Une carte par étage, chacune avec son propre `id`, dans des vues séparées ou côte à côte.

### Maquette crée-t-elle des entités, des entrées ou des automatisations ?
Non. Elle lit seulement vos entités et appelle les services décrits dans
[Entités](Entities-FR#services-que-maquette-peut-appeler).

## Questions

### Est-ce que ça marche sans internet ?
Oui. La carte ne fait aucune requête en dehors de votre Home Assistant (voir
[Vie privée](Privacy-security-and-performance-FR)).

### Puis-je utiliser une image de fond (un plan scanné) ?
Pas en 0.1.0. Tracez les pièces avec l'éditeur ; [Nettoyer le plan](Clean-up-the-plan-FR) aide quand le dessin est un peu
de travers (« Arrondir à 5 cm » est proposé pour les plans décalqués).

### Où signaler les bugs et les idées ?
Dans les [issues](https://github.com/TooMuhtsh/maquette-card/issues) du dépôt.
