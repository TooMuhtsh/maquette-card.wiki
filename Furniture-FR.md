🇬🇧 [English version](Furniture)

# Meubles

Des symboles vus de dessus, dessinés sous les murs, les ouvertures et les pastilles : 48 dans le catalogue, plus vos
propres formes. Un meuble peut rester un simple dessin, ou devenir **connecté** à un appareil : il s'éclaire quand
l'appareil est actif, affiche sa puissance et ouvre sa propre fiche.

- [Poser un meuble](#poser-un-meuble)
- [Le catalogue](#le-catalogue)
- [Meubles connectés](#meubles-connectés)
- [Meubles personnalisés](#meubles-personnalisés)

## Poser un meuble

*Ajouter › Meubles*, puis cliquez (ou glissez) sur le plan. Un meuble s'aimante à la grille et se colle à l'intérieur des
murs horizontaux et verticaux (Alt : libre). Dans sa fenêtre d'édition : **Type**, **Largeur / Profondeur** (ou diamètre pour les
meubles ronds), **Chaises** pour les tables, rotation (−15°, −90°, +90°, +15°, ou un angle) et **Miroir**. Un meuble
posé dans une pièce suit la pièce quand on la déplace ou la redimensionne.

```yaml
furniture:
  - type: double_bed
    pos: [420, 160]          # centre (cm)
    size: [160, 200]         # largeur × profondeur avant rotation ; défaut = taille du catalogue ; un seul nombre = un carré
    rotation: 90             # degrés, sens horaire
  - type: corner_sofa
    pos: [150, 300]
    mirror: true
  - type: round_table
    pos: [380, 330]
    chairs: 5                # tables seulement, 0 à 12
  - type: area               # un espace nommé en pointillé
    pos: [120, 80]
    size: [220, 140]
    name: Coin lecture
```

Un meuble simple ne capte jamais les clics en vue : le toucher va à la pièce en dessous. Tapis et espaces nommés sont
dessinés sous les autres meubles (`level: -1`). `show_furniture: false` masque tous les meubles, `desktop` ne les montre
que sur les grands écrans (⚙ *Paramètres › Affichage*).

![Le catalogue des meubles](images/add-furniture-pc-dark.png)

## Le catalogue

Taille par défaut en cm (largeur × profondeur). La couleur est l'accent par défaut d'un meuble connecté de ce type.

| Catégorie | `type` | Nom | Taille | Remarques |
|---|---|---|---|---|
| Séjour | `sofa` | Canapé | 200 × 90 | |
| | `corner_sofa` | Canapé d'angle | 250 × 200 | |
| | `armchair` | Fauteuil | 80 × 80 | |
| | `coffee_table` | Table basse | 100 × 60 | |
| | `tv_unit` | Meuble TV | 160 × 45 | violet `#7e57c2` |
| | `shelf` | Étagère | 100 × 35 | |
| | `rug` | Tapis | 200 × 140 | niveau −1 |
| | `plant` | Plante | 45 × 45 | |
| | `fireplace` | Cheminée / poêle | 100 × 50 | |
| Repas | `square_table` | Table carrée | 90 × 90 | 4 chaises |
| | `rect_table` | Table rectangulaire | 160 × 90 | 6 chaises |
| | `round_table` | Table ronde | 110 × 110 | 4 chaises, ronde |
| | `chair` | Chaise | 45 × 45 | |
| Cuisine | `counter` | Plan de travail | 240 × 60 | |
| | `sink` | Évier | 100 × 60 | |
| | `hob` | Plaques de cuisson | 60 × 60 | orange `#ff7043` |
| | `fridge` | Réfrigérateur | 60 × 65 | cyan `#29b6f6` |
| | `washing_machine` | Lave-linge | 60 × 60 | bleu `#42a5f5` |
| | `dishwasher` | Lave-vaisselle | 60 × 60 | bleu `#42a5f5` |
| Chambre et bureau | `single_bed` | Lit simple | 90 × 190 | |
| | `double_bed` | Lit double | 160 × 200 | |
| | `crib` | Lit bébé | 60 × 120 | |
| | `wardrobe` | Armoire | 120 × 60 | |
| | `dresser` | Commode | 100 × 50 | |
| | `desk` | Bureau | 140 × 70 | orange `#fb8c00` |
| | `nightstand` | Table de nuit | 45 × 40 | |
| Salle d'eau | `shower` | Douche | 90 × 90 | |
| | `bathtub` | Baignoire | 170 × 75 | |
| | `washbasin` | Lavabo | 60 × 45 | |
| | `toilet` | WC | 40 × 65 | |
| Technique | `boiler` | Chaudière | 45 × 35 | rouge `#ef5350` |
| | `water_heater` | Ballon d'eau chaude | 55 × 55 | rond, rouge |
| | `radiator` | Radiateur | 80 × 12 | rouge |
| | `electrical_panel` | Tableau électrique | 50 × 15 | jaune `#fbc02d` ; source des [flux d'énergie](Ambience-FR#flux-dénergie) |
| | `router` | Box internet / NAS | 35 × 25 | sarcelle `#26a69a` |
| | `ev_charger` | Borne de recharge | 30 × 20 | vert `#43a047` |
| | `heat_pump` | Pompe à chaleur / clim (extérieur) | 90 × 35 | cyan `#26c6da` |
| Formes et espaces | `area` | Espace nommé | 300 × 200 | pointillé, son `name` écrit sur le plan ; niveau −1 |
| | `rect` | Rectangle libre | 100 × 60 | |
| | `circle` | Cercle libre | 60 × 60 | rond |
| | `stairs` | Escalier | 90 × 280 | `floor` le fait mener à un autre étage, voir [Étages](Floors-FR) |
| | `skylight` | Fenêtre de toit | 78 × 118 | tache de soleil au sol, voir [Étages › Fenêtres de toit](Floors-FR#fenêtres-de-toit) |
| Extérieur | `car` | Voiture | 178 × 406 | vert `#43a047` |
| | `bike` | Vélo | 60 × 180 | |
| | `tree` | Arbre / arbuste | 200 × 200 | rond |
| | `pool` | Piscine | 800 × 400 | |
| | `pergola` | Pergola | 400 × 300 | lames suivant un `cover` lié |
| | `shed` | Abri de jardin / cabanon | 250 × 200 | toit à deux pans, vu de dessus |

*Nouveau en 0.2.1.* La **pergola** (poteaux et lames) devient bioclimatique quand elle est liée à un `cover` : les lames s'affinent en s'ouvrant (`current_tilt_position`, sinon `current_position`). L'**abri de jardin** est dessiné avec son toit vu de dessus. Les deux sont dans la catégorie *Extérieur*.

Les meubles ronds n'ont pas de miroir. Un `type` inconnu est dessiné comme un rectangle.

## Meubles connectés

Donnez à un meuble une `entity`, une `value` ou une `card` et il devient connecté. Mêmes clés et même sens que les
[pastilles d'appareils](Entities-FR#pastilles) :

```yaml
furniture:
  - type: ev_charger
    pos: [470, -150]
    name: Borne
    entity: switch.charger                 # état → aspect actif ; interrupteur marche / arrêt dans sa fiche
    value: sensor.charger_power            # pastille de valeur sur le meuble
    active: sensor.charger_power           # ce qui décide de « actif » (défaut : entity)…
    threshold: 50                          # …au-dessus de cette valeur
    protected: false                       # true : jamais d'interrupteur « arrêt » dans sa fiche
    card:
      title: Recharge
      widgets:
        - {type: ev, title: Voiture, battery: sensor.ev_battery, power: sensor.charger_power, plugged: binary_sensor.ev_plugged}
        - {type: entities, title: Borne, entities: [sensor.charger_energy_today, sensor.charger_voltage]}
```

| Quoi | Comment ça s'affiche |
|---|---|
| Au repos | Teinté de sa couleur (`color`, sinon la couleur du type, sinon l'accent du thème) ; `tint: false` = coloré seulement quand il est actif |
| Actif | Teinte plus vive et contour d'accent ; animation facultative (`animation`, par exemple `{type: wave, shape: outline}`) |
| Indisponible | Contour pointillé |
| `value` | Une pastille avec la valeur (unité de HA, ou `unit`, `decimals`) ; masquée seulement quand le meuble fait moins de 24 px dans les deux sens à l'écran (un meuble fin comme un radiateur ou un tableau électrique la garde tant qu'il dépasse 24 px de long). Sur un thermostat (`climate`) sans `attribute` ni `value`, elle montre la température de consigne (*nouveau en 0.3.0*) |
| Toucher | `tap: card` (défaut avec une `card`), `more_info` (défaut avec une entité ou une valeur), `none` |

Seuls les meubles connectés sont cliquables en vue, par une cible centrée d'au moins 44 × 44 px ; le clavier et les
lecteurs d'écran reçoivent son nom, son état et sa valeur.

**Dans l'éditeur**, la section *Connecté* de la fenêtre d'édition du meuble règle l'entité, la valeur, la couleur, *Toujours teinté*,
le toucher, *Protégé* et les clés avancées (`active`, `active_attribute`, `threshold`, unité, décimales). Ensuite :

- **Remplir depuis l'appareil** : propose une fiche construite avec les autres entités du même appareil Home Assistant,
  selon le type de meuble (borne de recharge : courbe de puissance, énergie et coût, tension, température, alertes ;
  tableau électrique : jauge de puissance jusqu'à la puissance souscrite, tension, intensité, énergie, tarif et couleurs
  Tempo ; chaudière : chauffage ; TV : média ; tout le reste : consommation). Elle peut aussi proposer la valeur de la
  pastille et « actif au-dessus de 5 W » (50 W pour une borne). Rien n'est écrit avant que vous validiez l'aperçu.
- **Fusionner avec « … »** : quand une pastille de la même entité est à moins de 1,5 m, sa valeur, ses réglages « actif »
  et sa couleur passent au meuble et la pastille est retirée (annulable).

![Une borne de recharge connectée, sélectionnée dans l'éditeur](images/editor-furniture-pc-dark.png)

## Meubles personnalisés

`type: custom` dessine sa propre `shape` : une liste de formes dessinées dans l'ordre (la dernière au-dessus), en **% de
`size`** depuis le coin haut gauche, pour que le meuble reste redimensionnable.

```yaml
furniture:
  - type: custom
    pos: [250, 200]
    size: [180, 120]
    name: Banc d'angle
    color: "#188038"
    shape:
      - {kind: polygon, points: [[0, 0], [100, 0], [100, 40], [40, 40], [40, 100], [0, 100]]}
      - {kind: rounded_rect, x: 60, y: 60, w: 30, h: 30, radius: 8, style: dashed}
      - {kind: line, points: [[0, 50], [100, 50]]}
```

| Clé | Valeurs |
|---|---|
| `kind` | `rect`, `rounded_rect`, `ellipse`, `line`, `polygon` ; 40 formes au plus, les sortes inconnues sont ignorées |
| `x`, `y` | coin haut gauche en %, de −50 à 150 (rectangles et ellipses) |
| `w`, `h` | largeur et profondeur en %, de 0 à 200 |
| `radius` | rayon des coins en cm (`rounded_rect`), 0 à 500, au plus la moitié du plus petit côté, 8 par défaut |
| `points` | `[[x, y], …]` en %, 2 à 24 points pour un trait, 3 à 24 pour un polygone |
| `style` | `filled` (plein, défaut), `outline` (contour), `dashed` (pointillé) |

`color` doit être `#rgb`…`#rrggbbaa`, un nom de couleur ou `var(--…)`. Un meuble personnalisé connecté garde l'accent et
l'aspect actif. Dessinez-le avec [Créer un meuble](Editor-guide-FR#créer-un-meuble) : l'atelier écrit ces valeurs pour
vous (arrondies à deux décimales pour qu'1 cm reste 1 cm sur les grands meubles). Enregistré dans *Mes modèles*, un meuble
personnalisé apparaît dans sa catégorie du catalogue (`category`, `keywords`).

![Créer un meuble : sélectionner, glisser et redimensionner les formes dans l'aperçu](images/furniture-shapes.gif)
