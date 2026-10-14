# Étages

Donnez à chaque niveau de la maison son propre dessin. Le résumé, les alertes, l'ambiance et tous les autres réglages restent
communs à la maison. Un plan sans `floors` ne change pas.

![Deux étages avec l'ascenseur](images/etages-ascenseur.png)

## Deux étages en YAML

```yaml
type: custom:maquette-card
default_floor: ground
floors:
  - id: ground
    name: Rez-de-chaussée
    short: "0"
    rooms: [{name: Séjour, poly: [[0, 0], [500, 0], [500, 420], [0, 420]]}]
    furniture:
      - {type: stairs, pos: [450, 200], floor: upstairs}
  - id: upstairs
    name: Étage
    short: "1"
    rooms: [{name: Chambre, poly: [[0, 0], [500, 0], [500, 420], [0, 420]]}]
    furniture:
      - {type: stairs, pos: [450, 200], floor: ground}
```

Avec deux étages ou plus, un « ascenseur » se place en haut à droite du plan (`floor_selector: tabs` pour des onglets). Toucher un escalier
qui a `floor` mène à l'autre étage, zoomé sur l'escalier de retour.

## Dans l'éditeur

Le bouton *Gérer les étages* de la barre (menu *Plus* sur téléphone) ouvre la fenêtre des étages : ajouter un étage (vide, avec les murs extérieurs, ou en copie),
renommer, réordonner, supprimer, choisir l'étage affiché au chargement. *Nouveau en 0.2.1* : **Extérieur** ajoute en un clic un étage nommé *Extérieur* (jardin, terrasse, dépendances) avec les murs extérieurs de l'étage affiché, pour situer la maison ; c'est là que se posent la pergola et l'abri de jardin. Changer d'étage ne modifie jamais le plan à lui seul.

![La fenêtre des étages](images/etages-editeur.png)

Bon à savoir :

- La fenêtre d'un escalier a une liste **Mène à** (les autres étages, ou aucun) ; elle n'apparaît que si le plan a plusieurs étages.
- Copier / coller (Ctrl+C / Ctrl+V) garde la position, aussi d'un étage à l'autre.
- Les widgets latéraux sont communs à toute la maison ; un étage peut avoir les siens dans ⚙ *Paramètres › Affichage › Widgets latéraux*.
- *Nettoyer le plan* travaille étage par étage et signale aussi les escaliers qui mènent à un étage absent ([Nettoyer le plan](Clean-up-the-plan-FR)).
- *Revoir la journée* charge toute la maison une fois : vous pouvez changer d'étage pendant la lecture ou en pause.

## Image de fond

Un plan scanné ou une photo sous le dessin, par étage : *Calques › Image de fond*. Envoyez-la depuis l'éditeur, puis
*Calibrer* avec deux points et leur vraie distance, ou *Aligner sur un mur*.

![Un plan scanné sous le dessin](images/etages-fond.png)

*Nouveau en 0.3.0 :* quand l'image est dessinée (en édition, ou en vue avec *Afficher aussi en vue*), le sol des pièces
est translucide : **Sol des pièces** (`room_opacity`, 60 % par défaut) laisse voir l'image à travers les pièces, qui
gardent la couleur de leur température. À 100 %, le sol est opaque. Ne masquez pas le calque *Pièces* pour voir l'image :
le sol et la couleur des températures disparaîtraient aussi.

> **Confidentialité.** Tout ce qui est dans `/local` et `/api/image/serve` est lisible sans connexion par quiconque peut
> joindre votre Home Assistant, s'il est exposé sur Internet. N'y mettez pas un plan que vous ne voulez pas rendre public.

## Fenêtres de toit

Meuble `skylight` sur l'étage qu'il éclaire, avec `roof_tilt` (40° par défaut) et `sill_height` (200 cm par défaut). Avec
`ambience.light`, il projette une tache de soleil qui suit le soleil ; un store relié par `entity` la raccourcit.

Toutes les clés : [Référence](Reference-FR#étages-et-image-de-fond).
