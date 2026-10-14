🇬🇧 [English version](Summary-chips-and-alerts)

# Puces du résumé et alertes

- [Puces du résumé](#puces-du-résumé) : la rangée de valeurs au-dessus du plan
- [Alertes plein plan](#alertes-plein-plan) : le plan s'illumine quand quelque chose ne va pas

## Puces du résumé

![Puces du résumé au-dessus du plan](images/plan-pc-light.png)

Sans `summary`, quatre puces s'affichent : ouvertures ouvertes, lumières allumées, volets baissés, température intérieure.
Une liste les choisit, les ordonne et en ajoute ; `summary: false` (ou `[]`) les retire.

| `type` | Affiche | Compte |
|---|---|---|
| `openings` | « 1 ouverte : Baie du séjour » (en rouge), ou « Tout est fermé » | Ouvertures dont le `contact` (sinon l'`entity`) est `on` / `open` ; une baie compte une fois |
| `lights` | « 2 lumières » | **Pastilles** de lumières actives (masquées comprises) |
| `shutters` | « 1 volet baissé » | Volets des ouvertures sous 50 % |
| `temperature` | « 22,2 °C à l'intérieur » | Moyenne des températures des pièces, espaces extérieurs et sous-zones exclus |
| `entity` | `<valeur> <nom>` de n'importe quelle entité | |

```yaml
summary:
  - type: openings
  - type: lights
    show: home                  # seulement quand quelqu'un est à la maison
  - type: temperature
    icon: mdi:thermometer
  - type: entity
    entity: sensor.ev_battery
    name: batterie              # texte après la valeur ; "" = la valeur seule
    unit: "%"
    decimals: 0
    alert_above: 90             # en rouge au-dessus de cette valeur…
    alert_state: "unavailable"  # …ou quand l'état vaut ceci
    hide_if: "unknown"          # masquée pour cet état (et tant que l'entité manque)
    new_line: true              # commence une nouvelle ligne
  - type: entity
    entity: binary_sensor.washer_running
    name: lave-linge en marche
    hide_if: "off"
    below: true                 # empilée sous la puce précédente
```

- `show: away` n'affiche la puce que quand personne n'est à la maison, `show: home` que quand quelqu'un y est. La présence
  vient du `presence` de la puce, sinon du `presence` de la carte (⚙ *Paramètres › Fonctions › Présence par défaut*),
  sinon de `zone.home` : un nombre > 0, ou `home` / `on`, signifie que quelqu'un est là.
- Un toucher sur une puce `entity` ouvre son plus d'infos. Un toucher sur une puce `openings`, `lights`, `shutters` ou `temperature` liste ce qu'elle compte (ouvertures ouvertes, lumières allumées, volets baissés, températures des pièces) ; touchez un élément pour zoomer dessus, puis il se comporte comme un toucher normal.
- Avec plusieurs [étages](Floors-FR), ces puces et les alertes `type: openings` comptent toute la maison (une entité placée sur deux étages compte une fois). La liste est groupée par étage, et un toucher sur un élément d'un autre étage bascule sur cet étage. Un point sur le bouton d'un étage signale une alerte (rouge) ou une fenêtre ou porte ouverte (orange) à cet étage ; le bandeau d'alerte nomme l'étage d'un élément qui n'est pas à l'écran.
- Dans l'éditeur, cliquez une puce, puis *Modifier* dans sa barre flottante (aperçu : la puce elle-même) ; **+ Puce** en ajoute une (chaque type intégré une fois, autant de
  puces d'entité que vous voulez), et glissez une puce à côté d'une autre, sous elle (empilée) ou sous toutes (nouvelle
  ligne).
- Le mode tablette masque les puces sauf avec `tablet.summary: true`.

![Une puce sélectionnée dans l'éditeur](images/editor-chip-pc-dark.png)

## Alertes plein plan

Des règles qui illuminent tout le plan tant qu'elles sont vraies : un voile qui pulse autour du plan, un bandeau, et les
éléments concernés entourés d'une onde. Jamais pendant l'édition.

![Alerte fumée : voile, bandeau et détecteur entouré](images/alert-pc-dark.png)

```yaml
alerts:
  - name: Fumée détectée
    entities: [binary_sensor.smoke_kitchen, binary_sensor.smoke_hall]   # une seule active suffit
    level: critical             # critical (rouge, défaut) | warning (ambre) | info (accent, sans pulsation)
    icon: mdi:smoke-detector
  - name: Ouverture et personne à la maison
    type: openings              # toutes les ouvertures du plan (contact, sinon entity)
    when_away: true             # seulement quand personne n'est là
  - {name: Congélateur trop chaud, entity: sensor.freezer_temperature, above: -12, level: warning}
  - {name: Cave trop froide, entity: sensor.cellar_temperature, below: 5, level: info, enabled: false}
  - {name: Alarme, entity: alarm_control_panel.home, state: triggered}
```

- **Active quand** : `above` (strictement supérieur), sinon `below`, sinon `state` (égal), sinon l'état vaut `on`, `open`,
  `triggered` ou `detected`.
- **Niveau** : le plus haut niveau actif donne le voile ; avec plusieurs alertes, le bandeau ajoute « · 2 autres alertes ».
- **Bandeau** : icône, nom, éléments concernés, **Détails** (plus d'infos de la première entité) et **Masquer jusqu'au
  prochain changement**.
- **`when_away`** utilise `presence` (de la règle, puis de la carte, puis `zone.home`) ; si l'entité de présence manque, la
  règle reste éteinte.
- `enabled: false` garde une règle sans l'utiliser.
- Une pastille masquée par `badge_style` reste visible tant qu'elle fait partie d'une alerte.

Éditeur : *Ambiance et animations › Alertes plein plan*, avec les préréglages **Alerte sur des entités** et **Ouverture,
maison vide** ; aussi ⚙ *Paramètres › Fonctions › Réglés ailleurs › Alertes plein plan*.

![Les alertes plein plan dans l'éditeur](images/editor-alerts-pc-light.png)

Voir aussi [Recettes › Détecteur de fuite d'eau](Recipes-FR#détecteur-de-fuite-deau).
