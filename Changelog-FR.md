🇬🇧 [English version](Changelog)

# Historique des versions

Ce qui change à chaque version de Maquette. La liste technique complète est dans le [CHANGELOG.md](https://github.com/TooMuhtsh/maquette-card/blob/dev/CHANGELOG.md) (en anglais) ; l'installation dans [Installation](Installation-FR).

| Version | Date | Canal |
|---|---|---|
| 0.2.0 (en cours) | — | prochaine bêta |
| [0.2.0-beta.1](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.2.0-beta.1) | 09/10/2026 | bêta (interrupteur *Pre-release* de HACS) |
| [0.1.0](https://github.com/TooMuhtsh/maquette-card/releases/tag/v0.1.0) | 08/10/2026 | stable |

## 0.2.0 — en cours (prochaine bêta)

Déjà dans le code, pour la prochaine bêta :

- **Étages** (`floors`) : un plan par étage, à la même échelle. Un petit « ascenseur » en haut à droite du plan change d'étage (ou des onglets en haut, `floor_selector: tabs`). La carte se souvient du dernier étage vu ; `default_floor` l'emporte s'il est indiqué. Un plan sans `floors` ne change pas.
- **Toute la maison d'un coup d'œil** : les puces du résumé et les alertes comptent tous les étages ; une pastille sur le bouton d'un étage signale une ouverture ou une alerte ; toucher un élément d'un autre étage y emmène.
- **Escaliers** (`floor:` sur un escalier) : un appui fait changer d'étage.
- **Éditeur** : gérer les étages (ajouter un étage vide, avec les murs extérieurs ou en copie ; renommer, réordonner, supprimer), annulation entre étages, copier-coller d'un étage à l'autre (Ctrl+C / Ctrl+V).
- **Image de fond** à décalquer, par étage (`background`) : envoi depuis l'éditeur, opacité, position, rotation, **calibrage en 2 points** pour retrouver l'échelle réelle. Les images viennent uniquement de votre Home Assistant.
- **Panneaux latéraux** communs à la maison ou propres à un étage.
- **Nettoyer le plan** et **Revoir la journée** étage par étage.
- **Démo** à deux niveaux.
- Avant la 0.2.0 : **fenêtres de toit** (`skylight`) et la documentation des étages.

## 0.2.0-beta.1 — 09/10/2026

Tout ce qui marchait en 0.1.0 marche pareil, à une exception près : **Enregistrer** quitte maintenant l'éditeur (**Appliquer** ou Ctrl+S pour continuer à modifier).

**Lumière** ([Lumière](Light-FR))
- Taches de soleil au sol derrière les fenêtres qui voient le soleil, coupées par les volets ; lumière douce du ciel par toutes les fenêtres, même à l'ombre ; la lune dans sa vraie direction la nuit ; halos des lampes à la couleur de l'ampoule, qui se mélangent.
- Les nuages adoucissent le soleil direct, les avancées de toit coupent le soleil haut de l'été, la météo reste dehors, la lumière du jour passe dans la pièce voisine par une porte ouverte ou une verrière.
- Curseurs pour la lumière du ciel, rediffusée et directe, leur teinte en kelvin et la diffusion de la lumière du ciel, avec aperçu en direct.

**Ouvertures**
- Plusieurs capteurs sur une ouverture (`contact` en liste) : ouverte dès que l'un l'est.
- Portes vitrées (toute hauteur ou petite vitre en haut), allège et hauteur par fenêtre, avancée de toit, lames de volet.

**Éditeur**
- Plus de panneau latéral : une petite barre à côté de la sélection, puis une fenêtre d'édition à onglets avec aperçu en direct, pour tous les éléments.
- Fenêtre Ambiance à 6 onglets avec une pièce d'essai (heure, météo).
- Verrouiller un élément, **Appliquer** (Ctrl+S), couleurs nommées, appareils visibles seulement dans la vue de leur pièce.

**Nettoyer le plan**
- Contrôles facultatifs : fenêtres sans côté dehors, volets reliés à rien.

## 0.1.0 — 08/10/2026

Première version publique.

- **Plan en direct** : pièces teintées selon la température, ouvertures en rouge quand elles sont ouvertes, volets, lumières, pastilles d'appareils, meubles connectés, puces du résumé.
- **Vue d'une pièce**, **panneaux latéraux et widgets** (environ 65 prêts à l'emploi), **fiches** sur chaque élément.
- **Éditeur intégré** (administrateurs) : outils de dessin, catalogue, ateliers, groupes et calques, *Nettoyer le plan*, import et export YAML / JSON, versions et brouillons.
- **Ambiance** : jour et nuit, météo dehors, traces, flux d'énergie, personnes.
- **Revoir la journée**, alertes, animations, mode tablette murale, vitrine et démo intégrée.
- Anglais et français, thèmes clair et sombre, téléphones et tablettes. Tout reste dans Home Assistant.
- **Sécurité** : chaque plan est contrôlé avant d'être dessiné, les services sensibles sont toujours confirmés, `confirm: true` et `protected: true` (voir [Sécurité](Security-FR)).
