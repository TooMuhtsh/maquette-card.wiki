🇬🇧 [English version](Themes-and-languages)

# Thèmes et langues

## Material Design 3 sur votre thème Home Assistant

Maquette suit Material Design 3 et construit ses couleurs à partir de votre thème Home Assistant : aucun thème à elle à
installer ni à maintenir.

| Depuis votre thème | Sert à |
|---|---|
| `--primary-color` | Accent : ouvertures fermées, sélection, boutons, traces, personnes à la maison |
| `--card-background-color` (ou `--ha-card-background`) | Surface de la carte ; les conteneurs de surface MD3 sont mélangés à partir d'elle et de l'accent |
| `--primary-text-color`, `--secondary-text-color` | Textes |
| `--error-color`, `--warning-color` | Ouvertures ouvertes, alertes critiques et avertissements |
| `--state-active-color` | Couleur par défaut d'une pastille active |
| `--ha-card-border-radius`, `--ha-font-family-body` | Coins et police |

Thèmes clairs et sombres fonctionnent de la même façon ; sur un thème sombre, la teinte de nuit est un peu renforcée pour
rester visible. Aucune police web n'est téléchargée.

| Clair | Sombre |
|---|---|
| ![Thème clair](images/plan-pc-light.png) | ![Thème sombre](images/plan-pc-dark.png) |

**card-mod** : la clé `card_mod` est conservée telle quelle (voir [Référence › Clés Home Assistant conservées](Reference-FR#clés-home-assistant-conservées)).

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
