🇬🇧 [English version](Light)

# Lumière

*Nouveau en 0.2.0.* Une partie de l'[ambiance](Ambience-FR) : la lumière du jour par les fenêtres, la lune la nuit et les
halos colorés de vos lampes, calculés depuis Home Assistant (`sun.sun`, les coordonnées de la maison, la météo, vos
volets et vos lampes). Aucune image à préparer, aucun service externe.

- [L'activer](#lactiver) · [Ce qui est dessiné](#ce-qui-est-dessiné) · [Réglages](#réglages)
- [Fenêtres et portes](#fenêtres-et-portes) · [Météo](#météo) · [Dans l'éditeur](#dans-léditeur) · [Conseils](#conseils)

| Jour | Nuit |
|---|---|
| ![Lumière du jour dans l'appartement de démo : taches de soleil et lumière du ciel derrière les fenêtres](images/light-day-pc-dark-fr.png) | ![Nuit dans l'appartement de démo : lune et halos de lampes colorés](images/light-night-pc-dark-fr.png) |

## L'activer

Active par défaut dès que `ambience` existe. `north` compte : il oriente le soleil et la lune.

```yaml
ambience:
  north: 45                 # direction du nord, en degrés dans le sens horaire depuis le haut du plan
  light: true               # défaut ; false = éteinte
  # light: {sun: true, moon: sensor.moon_phase, lamps: true}
```

Le jour n'entre dans une pièce que par les ouvertures `window` et les portes vitrées (`glazed`) qui ont un côté
`outside`, et par les fenêtres de toit (meuble `skylight`, voir [Étages › Fenêtres de toit](Floors-FR#fenêtres-de-toit)).

## Ce qui est dessiné

| Lumière | Quand | Ce qu'on voit |
|---|---|---|
| **Lumière du ciel** | le jour, chaque fenêtre non fermée | Un faisceau qui s'élargit dans la pièce, plus clair contre la vitre, de plus en plus flou en profondeur (`sky_diffusion`), et une légère lumière de fond sur toute la pièce. Plus faible par temps couvert, apparaît au crépuscule |
| **Soleil** | fenêtres face au soleil | Une tache à bords doux au sol : direction d'après l'azimut du soleil + `north`, longueur d'après sa hauteur, raccourcie par le volet lié, limitée à la pièce |
| **Lumière rediffusée** | autour des taches de soleil et de lune | Une lueur chaude autour de la tache |
| **Entre pièces** | le jour | Une pièce éclairée éclaire la voisine par une porte intérieure ouverte ou une verrière, plus faiblement, un seul pas (`doors`) |
| **Lune** | la nuit | Direction et phase calculées d'après les coordonnées de HA et l'heure : une tache froide derrière les fenêtres qui la voient, une lueur du ciel nocturne par les autres. Plus forte vers la pleine lune |
| **Lampes** | lampe allumée | Halos (pastilles avec `halo`) dans la couleur et la luminosité de la lampe, qui se mélangent où ils se croisent |

Les halos des lampes et la lumière des fenêtres restent dans leur pièce et les pièces ouvertes sur elle (*nouveau en
0.2.1* : pièces qui partagent un bord sans mur ni ouverture, comme un salon et une cuisine ouverte) ; les murs les
arrêtent. Les vantaux accolés (même `bay`, même groupe, ou alignés et jointifs) forment une seule baie, avec une seule
tache.

## Réglages

| Clé | Valeurs | Défaut | Rôle |
|---|---|---|---|
| `sun` | `true` / `false` / `0`–`2` | `true` | Force de la tache de soleil ; `false` = plus du tout de lumière du jour |
| `sky` | `true` / `false` / `0`–`2` | `true` | Force de la lumière du ciel |
| `bounce` | `true` / `false` / `0`–`2` | `true` | Force de la lumière rediffusée |
| `sky_diffusion` | `0`–`1` | `0.6` | `0` = faisceau net, `1` = flou large qui grandit avec la profondeur |
| `sky_kelvin` · `sun_kelvin` | `auto` / `1800`–`10000` | `auto` | Température de couleur de la lumière du ciel · de la tache de soleil (auto : dorée près du coucher) |
| `moon` | `true` / `false` / `sensor.*` | `true` | Lumière de la lune. Phase d'après ce capteur, sinon `sensor.moon_phase` (intégration Moon) s'il existe, sinon calculée |
| `doors` | `open` / `closed` | `open` | Une porte intérieure **sans** capteur compte comme ouverte (`closed` : fermée) pour la lumière entre pièces |
| `lamps` | `true` / `false` | `true` | Halos colorés des lampes |

```yaml
ambience:
  light:
    sky: 1.6
    bounce: 1.6
    sun: 1.3
    sky_diffusion: 0.8
    sky_kelvin: 5000
    sun_kelvin: 3200
```

## Fenêtres et portes

Par ouverture, tout est facultatif (voir [Dessiner le plan › Ouvertures](Drawing-the-plan-FR#ouvertures)) :

| Clé | Rôle |
|---|---|
| `outside` | Indispensable pour le jour : le côté dehors de la fenêtre |
| `sill` · `height` | Bas et haut du vitrage en cm. Défaut 90 et 215 ; une fenêtre de 180 cm de large ou plus descend jusqu'au sol |
| `glazed` | Porte seulement : `full` (vitrée sur toute la hauteur, 0–215 cm) ou `top` (petite vitre en haut, 150–200 cm). Laisse entrer le jour comme une fenêtre |
| `overhang` · `overhang_height` | Profondeur d'une avancée de toit et sa hauteur au-dessus du vitrage (cm) : coupe le soleil haut d'été, laisse entrer le soleil bas d'hiver |
| `slats` | Avec un volet : `tilt` (lames orientables, la lumière suit `current_tilt_position`) ou `vented` (un volet fermé laisse passer de fins rais) |
| `bay` | Même nom sur chaque vantail : une baie, une tache |

```yaml
openings:
  - type: door
    seg: [300, 600, 390, 600]
    name: Porte du jardin
    outside: [0, 1]
    glazed: full
    shutter: cover.volet_porte_jardin
    slats: tilt
    overhang: 80
```

![Une porte vitrée qui laisse entrer la lumière du jour dans la pièce](images/glazed-door-pc-dark-fr.png)

## Météo

Avec `ambience.weather`, son `cloud_coverage` gradue le soleil direct (10 % ou moins = plein soleil, 90 % ou plus =
aucun), sinon son état ; la pluie, la neige, la grêle, le brouillard et l'orage l'éteignent.

## Dans l'éditeur

*Ambiance et animations* › onglet **Lumière** : interrupteurs *Soleil par les fenêtres*, *Lueur de la lune* (et *Phase de
la lune*), *Portes sans capteur ouvertes*, *Halos colorés des lampes*, puis curseurs *Lumière du ciel* (avec
*Diffusion*), *Lumière rediffusée*, *Soleil direct* (0 à 200 %), *Teinte du ciel* et *Teinte du soleil* (avec *Auto*).
Une **pièce fictive** (une baie avec volet au sud, une fenêtre à l'est, une lampe) les montre à n'importe quelle **heure
de l'aperçu** et **météo de l'aperçu**, qui ne sont pas enregistrées. ⚙ Paramètres › Affichage › Lumière renvoie vers
cet onglet. Par ouverture : sa fenêtre d'édition › onglet **Lumière**.

| Ordinateur | Téléphone |
|---|---|
| ![La fenêtre Ambiance, onglet Lumière, avec la pièce fictive](images/ambience-light-tab-pc-light-fr.png) | <img src="images/ambience-light-tab-phone-light-fr.png" width="260" alt="La fenêtre Ambiance, onglet Lumière, au téléphone"> |

| Ordinateur | Téléphone |
|---|---|
| ![Fenêtre d'édition d'une baie avec volet, onglet Lumière : lames orientables et avancée de toit](images/editor-opening-dialog-pc-dark-fr.png) | <img src="images/editor-opening-dialog-phone-light-fr.png" width="260" alt="Fenêtre d’édition d’une ouverture, onglet Lumière, au téléphone"> |

## Conseils

- **Aucune lumière ?** Vérifiez `north`, le côté `outside` de l'ouverture et son type (une porte pleine ne laisse rien
  passer). [Nettoyer le plan](Clean-up-the-plan-FR) peut poser les côtés dehors manquants.
- **Trop fort ou trop pâle ?** Réglez `sky` / `bounce` / `sun` plutôt que `ambience.intensity`, qui change aussi la
  teinte de nuit.
- **Bords du faisceau trop visibles ?** Augmentez `sky_diffusion`. Sur un écran tactile, [`effects`](Ambience-FR#effets)
  vaut `light` par défaut : taches de soleil au bord net et faisceau du ciel en dégradé doux, quel que soit
  `sky_diffusion`. `effects: full` rend le flou.
- La lumière est fixe (aucune animation) et redessinée seulement quand ce dont elle dépend change (le soleil d'un degré,
  la météo, un volet, la phase de la lune, une lampe) : rien ne coûte sur une tablette murale.
