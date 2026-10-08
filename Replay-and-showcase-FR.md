🇬🇧 [English version](Replay-and-showcase)

# Replay et vitrine

- [Revoir la journée](#revoir-la-journée) : tout le plan redessiné à n'importe quel moment des dernières heures
- [Vitrine](#vitrine) : des exemples de chaque animation, météo et effet d'ambiance sous le plan

## Revoir la journée

```yaml
replay: true            # ou :
# replay:
#   hours: 48           # période revue, 1 à 72 (24 par défaut)
#   speed: 3600         # vitesse au départ : 60, 300, 900 (défaut) ou 3600 secondes de la journée par seconde
```

Un bouton **Revoir la journée** (icône d'horloge) apparaît à côté des boutons de zoom. Il charge une fois l'historique de
toutes les entités du plan, puis dessine **tout le plan au moment choisi** : couleurs des pièces, ouvertures, volets,
lumières, ambiance, personnes, alertes plein plan et panneaux latéraux.

![Replay de l'après-midi](images/replay.gif)

- **Frise** : lecture / pause, un curseur à la minute, l'heure (avec « hier » ou la date si besoin) et la vitesse (×60,
  ×300, ×900, ×3600). La lecture commence deux heures avant maintenant.
- **Repères** sur le curseur : une ouverture s'ouvre (rouge), une pastille de lumière s'allume (jaune), une personne
  rentre (accent).
- Les mises à jour en direct sont ignorées jusqu'à ce que vous fermiez le replay avec ×. Ouvrir l'éditeur, changer de
  langue ou `interaction.reset_after` le ferment aussi.
- Le plan a un cadre de couleur d'accent pendant le replay. Au téléphone, la barre est en bas du plan, le curseur sur sa
  propre ligne.

**Ce qui est chargé** : `history/history_during_period` pour toutes les entités du plan (deux requêtes), avec les attributs
pour `cover`, `sun`, `weather`, `person`, `climate` et `media_player`. Une période plus longue veut dire plus de données à
charger.

> **Limite connue (0.1.0)** : sur un vrai Home Assistant, les valeurs d'attributs qui changent sans changement d'état
> (élévation et azimut du soleil, position d'un volet qui reste `open`, coordonnées d'une personne, vent) peuvent rester
> à leur valeur du début de la période pendant le replay. Les changements d'état (ouvert / fermé, allumé / éteint,
> présent / absent, condition météo…) sont bien rejoués.

⚙ *Paramètres › Fonctions › Revoir la journée*, *Période revue*, *Vitesse au départ*.

## Vitrine

```yaml
showcase: true          # ou {pos: [x, y], width: 1200}
```

Dessine sous le plan trois rangées d'exemples : les 7 types d'animation (sur une fenêtre ouverte et une pastille active),
les 8 types de météo (nuages, pluie, averse, neige, grêle, brouillard, orage, vent) et les effets d'ambiance (nuit, soleil
bas, trace, flux d'énergie, alerte, personne absente). Pratique pour choisir vos animations, ou pour montrer la carte à
quelqu'un.

![La vitrine sous le plan](images/showcase-pc-dark.png)

- `pos` : coin haut gauche en cm (défaut : sous le plan, à `margin`) ; `width` : au moins 700 (défaut : la largeur du
  plan).
- Les exemples suivent le [niveau d'animation](Ambience-FR#niveau-danimation) et les réglages des personnes.
- ⚙ *Paramètres › Fonctions › Exemples sous le plan*.
