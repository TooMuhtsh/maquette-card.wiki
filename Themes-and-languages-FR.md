🇬🇧 [English version](Themes-and-languages)

# Thèmes et langues

## Thèmes

*Nouveau en 0.4.0.* Maquette propose sept thèmes. Choisissez-en un dans ⚙ *Paramètres › Apparence* ou avec `theme:`,
retouchez quelques couleurs par-dessus, ou allez plus loin avec les variables CSS `--maquette-*` et votre propre CSS. Sans
`theme:`, la carte utilise `ha` depuis la 0.4.0 : elle ressemble aux autres cartes de votre tableau de bord. `theme: material` garde le rendu d'avant la 0.4.0.

![Les sept thèmes sur l'appartement de démo, chaque vignette partagée entre clair (en haut à gauche) et sombre (en bas à droite)](images/themes-pc.png)

### Thèmes intégrés

| Thème | Rendu | Clair / sombre |
|---|---|---|
| `material` | Material Design 3 teinté par la couleur principale de Home Assistant : le rendu d'avant les thèmes, à l'identique | Suit Home Assistant |
| `ha` (défaut) | Carte Lovelace classique : fond, bordure, ombre et rayon des coins de `ha-card` de votre thème Home Assistant, sans teinte d'accent. Se fond parmi les autres cartes du tableau de bord, quel que soit votre thème HA | Suit Home Assistant |
| `ocean` (Océan) | Bleu-vert | Suit Home Assistant |
| `slate` (Ardoise) | Gris-bleu | Suit Home Assistant |
| `sand` (Sable) | Beige chaud et ambre | Suit Home Assistant |
| `forest` (Forêt) | Vert | Suit Home Assistant |
| `night` (Nuit) | Bleu nuit | Toujours sombre |

`ocean`, `slate`, `sand`, `forest` et `night` sont des palettes complètes, chacune en version claire et sombre (les
textes gardent un contraste d'au moins 4,5:1 sur leurs fonds). « Suit Home Assistant » : la version claire ou sombre est
choisie d'après le mode sombre de votre thème Home Assistant, et change en direct.

| `ocean`, sombre | `sand`, clair |
|---|---|
| ![Thème Océan, sombre](images/theme-ocean-dark-fr.png) | ![Thème Sable, clair](images/theme-sand-light-fr.png) |

### `theme:` en YAML

Un nom de thème :

```yaml
type: custom:maquette-card
theme: ocean
```

ou un objet : `base` (un nom de thème, `material` s'il manque) et des retouches, une par clé `theme:` de la
[table des variables](#variables-css) (`accent`, `wall`, `room_fill`, `radius`, `font`…) :

```yaml
theme:
  base: ocean
  accent: "#e8710a"
  room_fill: "#f4f1ea"
  radius: 8
```

Les retouches s'appliquent aussi bien à la version claire qu'à la sombre. Valeurs : une couleur (`#hex`, `rgb()`,
`hsl()`, nom CSS ou `var(--…)`, comme toutes les couleurs de la carte), une longueur (`12`, `12px`, `0.5rem`, `50%`) ou
une police (`Inter, sans-serif`). Une valeur invalide ou une clé inconnue est retirée avec un avertissement dans la
console du navigateur. Les clés sont dans la [Référence](Reference-FR#thèmes-et-css-personnalisé).

`theme:` est un réglage propre à la carte : il ne change pas le thème de votre tableau de bord, et le thème du tableau
de bord ne le remplace pas (avec `material` et `ha`, la carte y prend toujours ses couleurs de base).

### Material Design 3 sur votre thème Home Assistant

Avec `material` (et en partie `ha`), les couleurs viennent de votre thème Home Assistant :

| Depuis votre thème | Sert à |
|---|---|
| `--primary-color` | Accent : ouvertures fermées, sélection, boutons, traces, personnes à la maison |
| `--card-background-color` (ou `--ha-card-background`) | Surface de la carte ; les conteneurs de surface MD3 sont mélangés à partir d'elle et de l'accent |
| `--primary-text-color`, `--secondary-text-color` | Textes |
| `--error-color`, `--warning-color` | Ouvertures ouvertes, alertes critiques et avertissements |
| `--state-active-color` | Couleur par défaut d'une pastille active |
| `--ha-card-border-radius`, `--ha-font-family-body` | Coins et police |

Sur un thème sombre, la teinte de nuit est un peu renforcée pour rester visible. Aucune police web n'est téléchargée.

### Variables CSS

Chaque élément du rendu a une variable CSS publique `--maquette-*`. Sa clé `theme:` est la retouche du même nom.
L'éditeur les liste toutes avec leur valeur actuelle (voir [plus bas](#dans-léditeur---paramètres--apparence)).

| Variable | Clé `theme:` | Rôle | Type | Défaut |
|---|---|---|---|---|
| `--maquette-accent` | `accent` | Couleur d'accent (portes fermées, icônes, boutons, sélection) | couleur | `var(--primary-color,#03a9f4)` |
| `--maquette-on-accent` | `on_accent` | Texte et icônes posés sur l'accent | couleur | `var(--text-primary-color,#fff)` |
| `--maquette-surface` | `surface` | Fond du plan et des surfaces (base des teintes) | couleur | `var(--ha-card-background,var(--card-background-color,#fff))` |
| `--maquette-card-background` | `card_background` | Fond de la carte (autour du plan) | couleur | `color-mix(in srgb,var(--md-primary) 4%,var(--md-surface))` |
| `--maquette-surface-variant` | `surface_variant` | Surfaces secondaires (menus, panneaux, champs) | couleur | `color-mix(in srgb,var(--md-primary) 8%,var(--md-surface))` |
| `--maquette-text` | `text` | Texte principal | couleur | `var(--primary-text-color,#1c1b1f)` |
| `--maquette-text-secondary` | `text_secondary` | Texte secondaire (valeurs, détails) | couleur | `var(--secondary-text-color,#49454f)` |
| `--maquette-outline` | `outline` | Contours marqués (limites, boutons) | couleur | `color-mix(in srgb,var(--md-on-surface) 45%,transparent)` |
| `--maquette-outline-variant` | `outline_variant` | Contours discrets (puces, séparateurs) | couleur | `color-mix(in srgb,var(--md-on-surface) 14%,transparent)` |
| `--maquette-error` | `error` | Erreurs et alertes | couleur | `var(--error-color,#b3261e)` |
| `--maquette-wall` | `wall` | Murs | couleur | `var(--md-on-surface)` |
| `--maquette-room-fill` | `room_fill` | Sol des pièces (sans teinte de température) | couleur | `var(--secondary-background-color)` |
| `--maquette-room-text` | `room_text` | Texte des étiquettes de pièce | couleur | `var(--md-on-surface)` |
| `--maquette-door-closed` | `door_closed` | Porte ou fenêtre fermée | couleur | `var(--md-primary)` |
| `--maquette-door-open` | `door_open` | Porte ou fenêtre ouverte | couleur | `var(--md-error)` |
| `--maquette-shutter` | `shutter` | Volets | couleur | `color-mix(in srgb,#8d6e4a 85%,var(--md-on-surface))` |
| `--maquette-furniture` | `furniture` | Remplissage des meubles | couleur | `color-mix(in srgb,var(--md-surface) 40%,transparent)` |
| `--maquette-furniture-stroke` | `furniture_stroke` | Trait des meubles | couleur | `color-mix(in srgb,var(--md-on-surface) 70%,transparent)` |
| `--maquette-chip-background` | `chip_background` | Fond des puces du résumé | couleur | `var(--md-surface)` |
| `--maquette-chip-text` | `chip_text` | Texte des puces du résumé | couleur | `var(--md-on-surface-variant)` |
| `--maquette-badge-background` | `badge_background` | Fond des pastilles d'appareil (inactives) | couleur | `color-mix(in srgb,var(--md-primary) 18%,var(--md-surface))` |
| `--maquette-badge-text` | `badge_text` | Texte et icône des pastilles (inactives) | couleur | `var(--md-on-surface)` |
| `--maquette-radius` | `radius` | Rayon des coins de la carte | longueur | `var(--ha-card-border-radius,16px)` |
| `--maquette-font` | `font` | Police des textes | police | `var(--ha-font-family-body,Roboto,system-ui,sans-serif)` |

Cette table est celle de la [Référence](Reference-FR#variables-css), générée depuis le code de la carte.

### Ordre de priorité

De la plus forte à la plus faible :

1. une variable `--maquette-*`, définie dans un thème Home Assistant, avec card-mod ou dans le `css:` de la carte ;
2. le thème choisi et ses retouches (`theme:`) ;
3. la valeur par défaut (le rendu `material`).

Une variable définie dans un thème Home Assistant l'emporte donc sur `theme:` pour toutes les cartes Maquette affichées
avec ce thème HA.

### Où définir les variables

**Un thème Home Assistant** (`themes.yaml`, noms sans `--`), pour toutes les cartes Maquette affichées avec ce thème :

```yaml
mon_theme:
  maquette-accent: "#e8710a"
  maquette-wall: "#37474f"
  maquette-room-fill: "#fafafa"
```

**card-mod**, pour une seule carte (son style est posé sur le `ha-card` intérieur, où la carte lit aussi les variables) :

```yaml
card_mod:
  style: "ha-card { --maquette-accent: #e91e63; --maquette-card-background: rgb(255,235,59); }"
```

**`css:`**, pour une seule carte, sans card-mod (mêmes variables, sur `:host`) :

```yaml
css: |
  :host { --maquette-door-open: #d32f2f; --maquette-font: "Inter", sans-serif; }
```

### CSS personnalisé (`css:`)

`css:` est ajouté en dernier dans la carte (son shadow DOM), après le thème, et aussi dans l'aperçu de l'éditeur. Il peut
définir des variables ou habiller les éléments de la carte. Pour qu'une configuration partagée ou importée reste sûre, il
est d'abord contrôlé et refusé **en entier** (rien n'est appliqué, un avertissement `maquette-card : custom css refused (…)`
dans la console) :

- s'il dépasse 20 Kio ;
- s'il contient `@import`, `url()` autre qu'une `data:image` (png, jpeg, gif, webp, avif, svg+xml), `image-set()` ou
  `src()`, `expression()`, `javascript:` ou `vbscript:`, `-moz-binding` ou `behavior`, `</style`, ou une barre oblique
  inverse (un échappement CSS pourrait déguiser l'un des précédents).

Les commentaires sont ignorés. Les noms de classes internes de la carte ne sont pas une interface publique et peuvent
changer d'une version à l'autre ; les variables `--maquette-*`, non. Détails :
[Référence › Règles du CSS personnalisé](Reference-FR#règles-du-css-personnalisé).

### Dans l'éditeur : ⚙ Paramètres › Apparence

- **Thème** : une vignette par thème, avec sa moitié claire et sa moitié sombre (une seule moitié pour `night`, toujours
  sombre).
- **Retouches** : Accent, Fond, Murs, Sol des pièces et Rayon des coins (0 à 32 px), par-dessus le thème choisi, en clair
  comme en sombre. Le plan suit pendant que vous glissez, la valeur est écrite quand vous relâchez. × rend une valeur au
  thème, **Réinitialiser** les rend toutes.
- **CSS personnalisé** : le champ `css:`. Un CSS refusé affiche pourquoi (*CSS refusé (…) : rien n'est appliqué.*) et
  n'est jamais prévisualisé.
- **Variables `--maquette-*`** : toutes les variables avec leur valeur actuelle ; un clic insère `variable: valeur;` au
  curseur dans le CSS personnalisé.

Les autres couleurs (portes, volets, meubles, puces, pastilles…) se règlent par les retouches YAML ou par les variables.

## Langues

L'interface (carte, éditeur, démo) existe en **anglais** et en **français**.

```yaml
language: auto   # auto (défaut) | en | fr
```

- `auto` suit la langue de votre profil Home Assistant : français pour `fr*`, anglais pour toutes les autres langues.
- Nombres et heures suivent la langue de Home Assistant (`1,840 W`, `1 840 W`). Les états des entités sont formatés par
  Home Assistant, dans votre langue.
- Changer de langue redessine la carte en direct.
- ⚙ *Paramètres › Général › Langue de la carte*.

Les clés de configuration sont toujours en anglais, quelle que soit la langue. Les noms, identifiants d'entités et textes
que vous tapez sont gardés tels quels.

Les captures de ce wiki sont en anglais ; en français, l'interface est la même avec les libellés traduits.
