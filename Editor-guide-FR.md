🇬🇧 [English version](Editor-guide)

# Guide de l'éditeur

L'éditeur est intégré à la carte. Il modifie une copie du plan, l'affiche en direct, et l'écrit dans la configuration du
tableau de bord quand vous cliquez sur **Enregistrer**.

- [Ouvrir l'éditeur](#ouvrir-léditeur)
- [Barre d'outils](#barre-doutils) · [Raccourcis clavier](#raccourcis-clavier)
- [Dessin et magnétisme](#dessin-et-magnétisme)
- [Sélectionner, déplacer, grouper](#sélectionner-déplacer-grouper)
- [Annuler, brouillon, enregistrement et versions](#annuler-brouillon-enregistrement-et-versions)
- [Le catalogue Ajouter](#le-catalogue-ajouter)
- [Barre flottante et fenêtres d'édition](#barre-flottante-et-fenêtres-dédition) *(nouveau en 0.2.0)*
- [Ateliers](#ateliers) : [Créer un widget](#créer-un-widget) · [Créer une ouverture](#créer-une-ouverture) · [Créer un meuble](#créer-un-meuble)
- [Mes modèles](#mes-modèles) · [Bibliothèque de widgets](#bibliothèque-de-widgets) · [Partager et importer un partage](#partager-et-importer-un-partage)
- [Export et import](#export-et-import)
- [Calques](#calques) · [Ambiance et animations](#ambiance-et-animations) · [Paramètres](#paramètres)
- [Sur téléphone ou tablette](#sur-téléphone-ou-tablette)
- [Nettoyer le plan](Clean-up-the-plan-FR)

![L'éditeur sur ordinateur : barre d'outils et plan](images/editor-pc-dark.png)

## Ouvrir l'éditeur

Le bouton **Modifier le plan** (règle et crayon) est en haut à droite de la carte. Il n'apparaît que :

- pour les **administrateurs** de Home Assistant ;
- quand `editor: false` n'est pas réglé (⚙ *Paramètres › Général › Bouton d'édition (crayon)* ; pour retrouver un bouton
  masqué, retirez `editor: false` dans l'éditeur de code de la carte) ;
- hors du sélecteur de cartes et hors du mode édition du tableau de bord.

*Nouveau en 0.3.0.* L'éditeur est un fichier à part, `maquette-editeur.js`, chargé à la première ouverture (voir
[Installation](Installation-FR)). S'il manque ou s'il vient d'une autre version, la carte continue de fonctionner et le
signale.

À l'ouverture, la zone de dessin est le plan plus une **marge** de chaque côté (8 % du plan, entre 80 cm et 5 m, *nouveau en 0.4.0*) (elle s'agrandit quand on dessine
près du bord). Au téléphone, la vue est cadrée sur le plan. Si le plan contient des éléments sans coordonnées valides
(une pièce sans trois sommets, un mur sans extrémités), un message indique combien seront retirés au prochain
enregistrement.

## Barre d'outils

Sur ordinateur, la barre tient sur deux lignes (*Nouveau en 0.3.0*). 1re ligne, de gauche à droite : historique, outils, grille et *Recadrer*, puis *Ajouter*, *Quitter*, *Appliquer* et *Enregistrer*. 2e ligne, avec leur nom : *Étages*, *Calques*, *Ambiance*, *Nettoyer le plan*, *Exporter / importer*, *Paramètres*, *Raccourcis clavier*. Dans une fenêtre plus étroite, la grille, *Quitter* et *Appliquer* ne gardent que leur icône.

| Groupe | Bouton | Raccourci |
|---|---|---|
| Historique | **Annuler** · **Rétablir** | Ctrl+Z · Ctrl+Y (ou Ctrl+Maj+Z) |
| Outils | **Sélection** / **Main** (un seul bouton) | V · H |
| | **Mur** | M |
| | **Limite / clôture** | L |
| | **Ouverture** | O |
| | **Pièce rectangulaire avec ses murs** | R |
| | **Pièce de forme libre** | P |
| | **Texte** | T |
| Grille | **Grille : 5 cm ▾** : pas de 1, 5, 10 ou 25 cm (aussi le pas du magnétisme et des flèches) | |
| | **Recadrer** : tout le plan avec sa marge | |
| Fenêtres (2e ligne) | **Gérer les étages** (voir [Étages](Floors-FR)) · **Calques** · **Ambiance et animations** | |
| Fichiers (2e ligne) | **Nettoyer le plan** (baguette magique, voir [Nettoyer le plan](Clean-up-the-plan-FR)) · **Exporter / importer le plan (YAML, JSON)** · **Paramètres** ⚙ · **Raccourcis clavier** ⌨ | ? |
| Fin | **Ajouter** | A |
| | **Quitter** · **Appliquer** (enregistrer sans quitter) · **Enregistrer** (enregistrer et quitter ; un point = modifications non enregistrées) | Ctrl+S = Appliquer |

*Nouveau en 0.2.2.* **Sélection** et **Main** partagent un seul bouton, sur tous les écrans : touchez à nouveau le bouton actif pour passer de la sélection (V) au déplacement de la vue (H). La Main est pratique sur téléphone une fois zoomé : glisser déplace la vue sans rien sélectionner ni déplacer.

Au téléphone, la barre a deux rangées : *Grille*, ⋮ **Plus d'outils** (*Appliquer* quand il y a des modifications non enregistrées, *Coller* une fois quelque chose copié, Recadrer, Gérer les étages, Calques, Ambiance et animations,
Nettoyer le plan, Restaurer un plan d'avant nettoyage s'il y en a un, Importer / exporter, Paramètres), **Ajouter**,
**Quitter** et **Enregistrer** en haut ; Annuler, Rétablir et les sept outils en dessous.

### Raccourcis clavier

Appuyez sur **?** (ou sur le bouton ⌨) pour afficher cette liste dans l'éditeur.

| Touches | Action |
|---|---|
| Ctrl+Z · Ctrl+Y / Ctrl+Maj+Z | Annuler · rétablir |
| Ctrl+S | Appliquer : enregistrer sans quitter (même pendant la saisie dans un champ) |
| Entrée · double-clic | Ouvrir la fenêtre d'édition de la sélection |
| A | Ajouter un objet ou un widget |
| Échap | Annuler l'outil, désélectionner, fermer une fenêtre (← revient à la précédente) |
| V M L O R P T | Sélection, Mur, Limite / clôture, Ouverture, Pièce rectangulaire, Pièce de forme libre, Texte |
| Clic · Ctrl+clic (ou Maj+clic) | Sélectionner · ajouter à la sélection ou en retirer |
| Glisser dans le vide | Cadre de sélection |
| Ctrl+A | Tout sélectionner (sauf calques masqués et verrouillés) |
| Flèches · Maj+flèches | Déplacer d'un pas de grille · de dix pas |
| Suppr (ou Retour arrière) | Supprimer |
| Ctrl+C · Ctrl+V | Copier · coller (d'un étage à l'autre) |
| Ctrl+D | Dupliquer |
| Ctrl+G · Ctrl+Maj+G | Grouper · dégrouper |
| H | Main : glisser déplace la vue sans rien sélectionner (V pour revenir) |
| Espace+glisser · bouton du milieu | Déplacer la vue (aussi juste après un clic sur un bouton de zoom) |
| Ctrl+molette · pincement | Zoomer |
| Alt (maintenu) | Sans magnétisme |
| Maj (pendant un tracé) | Angle libre |
| Entrée · clic droit · double clic | Terminer un mur, une clôture ou une pièce de forme libre |

Sur Mac, Cmd fonctionne comme Ctrl.

## Dessin et magnétisme

| Outil | Comment |
|---|---|
| **Mur (M)** | Cliquez pour enchaîner les segments ; terminez avec Entrée, Échap, clic droit ou double clic (**Terminer** sur écran tactile). Chaque segment est une étape d'annulation. |
| **Limite / clôture (L)** | Comme les murs ; trait plus fin (`fences`). |
| **Pièce rectangulaire (R)** | Cliquez deux coins opposés : la pièce et ses quatre murs sont créés, sans doubler un mur existant. Une bulle affiche *largeur × hauteur · surface*. Réglez ensuite la **Largeur** et la **Hauteur** exactes (cm) dans sa fenêtre d'édition. |
| **Pièce de forme libre (P)** | Cliquez chaque sommet ; refermez sur le premier, avec Entrée ou **Terminer**. |
| **Ouverture (O)** | Cliquez ses deux extrémités sur un mur. Le côté extérieur est réglé tout seul (à l'opposé de la pièce intérieure). Armée depuis un préréglage, ses capteurs sont cherchés dans la pièce. |
| **Texte (T)** | Un clic pose un texte et sélectionne son champ. *Ajouter › Zone d'informations* pose plutôt un cadre de valeurs en direct. |

**Magnétisme**, dans cet ordre : **Alt** maintenu pour aucun ; pendant un tracé, un segment à moins d'environ 15° de
l'horizontale ou de la verticale est redressé (**Maj** pour un angle libre) ; les points s'aimantent aux extrémités de
murs, de clôtures et d'ouvertures et aux sommets des pièces à moins de 12 px ; sinon à la grille. Pas d'aimantation à
45° ni d'outil de mesure : la bulle près du curseur affiche longueurs, tailles et surfaces.

**Sommets des pièces** : glissez un sommet ; le point au milieu d'une arête ajoute un sommet ; un double clic sur un
sommet le retire (il en reste au moins trois). Changer la **Largeur / Hauteur** d'une pièce rectangulaire déplace ses
bords droit et bas avec leurs murs, ouvertures et meubles ; un mur partagé avec une voisine reste et un nouveau mur est
ajouté.

**Les meubles** se déplacent sur la grille (Alt : 1 cm) et se collent à l'intérieur des murs horizontaux et verticaux.
Les poignées des coins les redimensionnent (Maj garde les proportions).

## Sélectionner, déplacer, grouper

- **Pièces** : le premier clic sélectionne la pièce ; une fois sélectionnée, glissez-la pour la déplacer avec les meubles
  et les sous-zones qu'elle contient. L'étiquette se déplace seule. Un second clic sur une sous-zone sélectionne la pièce
  qui l'entoure.
- **Cadre de sélection** : glissez dans le vide ; garde ce qui est entièrement dedans. Ctrl ou Maj ajoute à la sélection.
- **Sélection multiple** ([détails](#sélection-multiple)) : nombres, **Aligner** (gauche, centre, droite, haut, milieu, bas) avec au moins deux
  pastilles, textes ou meubles, **Répartir** horizontalement ou verticalement avec au moins trois, **Grouper**,
  **Dupliquer**, **Supprimer**.
- **Groupes** (`groups`) : le premier clic sur un membre sélectionne tout le groupe, un second clic l'élément seul.
- **Dupliquer** décale la copie de 40 cm. **Copier** / **Coller** (Ctrl+C / Ctrl+V) marchent d'un étage à l'autre d'un même plan ; pas de copier / coller entre plans (utilisez les [modèles](#mes-modèles) ou
  l'[export](#export-et-import)). *Nouveau en 0.2.1* : sur téléphone et tablette, **Copier** est dans la barre flottante de la sélection et **Coller** apparaît dans la barre de l'éditeur (ou le menu ⋮) dès que quelque chose est copié.
- **Supprimer** affiche un message avec **Annuler**. Supprimer une pièce garde ses meubles et sous-zones et propose de les
  supprimer aussi.
- **Rotation** (meubles) : boutons ±15° et ±90°, ou champ d'angle.

## Annuler, brouillon, enregistrement et versions

- **Annuler / rétablir** : 150 étapes. Le bouton **Annuler** d'un message ne marche que si rien d'autre n'a changé
  depuis.
- **Brouillon** : chaque modification est gardée dans le navigateur (`localStorage`). À l'ouverture de l'éditeur, si un
  brouillon existe, un message propose **Reprendre** ou **Supprimer**. Quitter la page avec des modifications non
  enregistrées demande confirmation.
- **Appliquer** (Ctrl+S) enregistre et garde l'éditeur ouvert (*Plan enregistré.*) ; **Enregistrer** enregistre et
  quitte l'éditeur. *Nouveau en 0.2.0.* Les deux écrivent dans le tableau de bord (`lovelace/config/save`). La carte est retrouvée par son `id` (écrit au
  premier enregistrement s'il manque). Si la carte a changé entre-temps (autre navigateur, éditeur YAML), le dialogue
  **Plan modifié ailleurs** propose **Exporter mon plan**, **Annuler** ou **Écraser avec mon plan**. Un tableau de bord en
  mode YAML ne peut pas être enregistré : exportez le plan et collez-le dans votre YAML.
- Un tableau de bord **Maquette** créé par *Ajouter un tableau de bord* est converti en vues ordinaires au premier
  enregistrement.
- **Versions précédentes** : les cinq dernières versions remplacées par un enregistrement (et les trois derniers plans
  d'avant un nettoyage) sont listées dans le dialogue [Exporter / importer](#export-et-import) (*Versions de ce compte*), avec **Charger**.
  *Nouveau en 0.3.0 :* elles sont rangées dans votre compte Home Assistant (données utilisateur, compressées, 1 Mo par
  carte) : elles vous suivent sur tous vos appareils et chaque utilisateur a les siennes ; le navigateur garde une copie
  de secours, fusionnée dans votre compte à la première ouverture de l'éditeur.
- **Avant d'enregistrer**, les éléments que la carte ignore (sans coordonnées valides, valeurs ou clés invalides ou
  inconnues) sont listés (quoi, où, pourquoi) : **Les retirer** ou **Les garder tels quels**. *Nouveau en 0.3.0.*
- **Interrupteurs** : donner une entité `switch.*` à un élément demande *Confirmer chaque appui ?* (Oui est présélectionné
  quand l'interrupteur ressemble à une porte, un portail, un garage ou une serrure) et écrit `confirm`. *Nouveau en 0.3.0.*
- **Quitter** avec des modifications non enregistrées demande : **Continuer l'édition**, **Abandonner les
  modifications** ou **Quitter** (le brouillon reste dans le navigateur).

## Le catalogue Ajouter

**Ajouter** (touche **A**) ouvre le catalogue. Onglets : **Tout**, **Pièces**, **Appareils**, **Ouvertures**,
**Meubles**, **Widgets**, et **Mes modèles** dès que vous en avez. La recherche ignore accents et majuscules ; chaque mot
doit correspondre ; elle couvre tous les onglets, widgets prêts à l'emploi compris, et met en tête les noms qui
correspondent.

![Le catalogue Ajouter](images/add-all-pc-dark.png)

| Onglet | Entrées |
|---|---|
| **Pièces et tracé** | **Pièce Home Assistant** (tracer une pièce liée à une pièce HA, avec ses appareils) · **Toutes mes pièces HA** (une pièce par pièce HA, voir [Premiers pas](Getting-started-FR#2-ouvrir-léditeur)) · Pièce rectangulaire · Pièce de forme libre · Mur · Limite / clôture · Texte · **Zone d'informations** |
| **Appareils** | Lumière (halo) · Prise / interrupteur · Appareil mesuré (valeur et « actif » d'après un capteur de puissance) · Caméra (clignote) · Détecteur de mouvement · Thermostat · Capteur (valeur) · TV / média · Appareil libre |
| **Ouvertures** | **Créer une ouverture** · Fenêtre + volet + contact · Fenêtre + contact · Fenêtre oscillo-battante · Porte + volet + contact · Porte + contact · Porte-fenêtre + volet + contact · Baie coulissante · Porte intérieure · Porte de garage · Portail |
| **Meubles** | **Créer un meuble** · Sous-zones (Cuisine, Douche, Coin repas, Coin salon, Coin bureau, Dressing, Buanderie, Entrée, Sous-zone) · 48 meubles en 8 catégories, voir [Meubles](Furniture-FR) |
| **Widgets** | Les 10 types de base, la [**Bibliothèque de widgets**](#bibliothèque-de-widgets) et **Tous les widgets** (65 prêts à l'emploi, voir [Widgets](Widgets-FR)) ; ← / → sur une tuile choisit le panneau gauche ou droit |
| **Mes modèles** | Vos pastilles, ouvertures et widgets enregistrés (un meuble personnalisé apparaît dans sa catégorie) |

Un appareil demande une entité (sélecteur complet, filtré par domaine), puis un clic sur le plan. Les champs restés vides
sont surlignés en orange « à compléter ».

### Pré-remplissage des entités

Ouvertures, widgets prêts à l'emploi et modèles de meubles connectés cherchent les entités qui conviennent (domaine,
classe d'appareil, unité, mots du nom) dans la pièce où ils vont :

- une seule correspond : elle est reliée ;
- plusieurs : une petite liste (**Dans « pièce »** d'abord, puis **Ailleurs**) avec **Autre entité…** (sélecteur
  complet) et **Ignorer** ;
- aucune : le champ reste surligné « à compléter ».

![Tracer une ouverture dans le bureau : les volets libres de la pièce sont proposés](images/editor-prefill-list-pc-dark.png)

La pièce est son `area`, sinon la pièce Home Assistant de même nom (accents et majuscules ignorés), sinon la seule dont
le nom contient celui de la pièce ou y est contenu (quatre lettres au moins). Détails par élément :
[Entités](Entities-FR#pré-remplissage-des-entités).

## Barre flottante et fenêtres d'édition

*Nouveau en 0.2.0* : le panneau latéral n'existe plus. Tous les éléments (pièce, ouverture, pastille, meuble, texte, zone
d'informations, mur, limite, widget, puce du résumé) fonctionnent de la même façon :

1. **Cliquez**-le : ses poignées apparaissent, avec une petite **barre flottante** à côté, toujours hors de l'élément et
   visible (elle suit le zoom et le déplacement) : *Modifier*, *Dupliquer*, *Copier*, verrou, *Premier plan* / *Arrière-plan*,
   *Partager* (voir [Partager](#partager-et-importer-un-partage) ; pas sur téléphone), *Supprimer*.
2. **Modifier**, un double-clic ou **Entrée** ouvre sa **fenêtre d'édition**, en onglets, avec un **aperçu en direct** :
   l'élément découpé dans le vrai plan, dans sa pièce (un widget ou une puce se montre lui-même). Ctrl+Z y fonctionne ;
   **Appliquer** garde le changement, Échap ferme. Plein écran au téléphone.
3. Un élément choisi dans une fenêtre (ou dans *Calques*) ouvre la sienne ; **←** ou Échap revient en arrière.

| Ordinateur | Téléphone |
|---|---|
| ![Une pièce sélectionnée : poignées et barre flottante](images/editor-toolbar-pc-dark-fr.png) | <img src="images/editor-toolbar-phone-light-fr.png" width="260" alt="Une pièce sélectionnée au téléphone : la barre flottante au-dessus"> |

| Élément | Onglets et champs principaux |
|---|---|
| **Pièce** | **Général** : nom, largeur / hauteur (rectangles), température, humidité, *Réglages avancés*, **Extérieur**, **Sous-zone**, **Vue de la pièce au toucher**, **Afficher l'étiquette** · **Pièce Home Assistant** : liaison, *Intégrer les appareils de la pièce*, **À placer sur les murs** · **Vue de la pièce** : panneaux gauche / droit, **Boutons automatiques**, **Afficher les automatisations liées**, **Boutons d'action** |
| **Ouverture** | **Général** : nom, type, **Vantaux**, **Ouverture** (aucune, gauche, droite, coulissant), **Ouvre vers l'extérieur**, côté extérieur, **Baie (vantaux regroupés)** · **Capteurs** : contact (*Ajouter un capteur*), volet, entité motorisée, volet seul · **Lumière** : vitrage de la porte, allège, hauteur, avancée de toit, lames · **Fiche** · **Animation**. En bas : **Modifier dans l'atelier** |
| **Pastille** | **Général** : entité, nom, icône, **Couleur quand actif**, **Halo quand allumée**, valeur affichée, clignote quand actif · **Réglages avancés** : entité ou attribut « actif », **Actif au-dessus de**, unité, décimales, halo limité à une pièce · **Fiche** · **Animation** |
| **Meuble** | **Général** : nom, type, largeur / profondeur, chaises, orientation et **Miroir**, *Position* · **Connecté** : entité, valeur, couleur, toucher, protégé, fiche, **Remplir depuis l'appareil**, **Fusionner avec** une pastille proche · **Animation** (une fois connecté). En bas : **Personnaliser la forme**, modèle |
| **Texte / Zone d'informations** | **Général** : texte, taille, position · pour une zone d'informations : **Général** (titre, style encadré ou discret, taille, position) et **Entités (n)** : ses lignes d'entités |
| **Mur / clôture** | **Général** : coordonnées de départ et d'arrivée. En bas : **En limite / En mur**, **Couper en deux** |
| **Widget** | **Général** : titre, icône, couleur d'accent et les champs de son type ; monter / descendre, vers l'autre panneau, dupliquer, modèle |
| **Puce du résumé** | **Général** : champs de la puce entité, alerte, masquage, affichage (toujours / personne à la maison / quelqu'un à la maison), icône, empilement. En bas : ← / → pour la déplacer |

Chaque fenêtre a **Masquer en vue** et **Premier plan / Arrière-plan** (ordre dans son calque). Les aides sont derrière ⓘ.

| Pièce | Ouverture |
|---|---|
| ![Fenêtre d'édition d'une pièce avec son aperçu en direct](images/editor-room-dialog-pc-dark-fr.png) | ![Fenêtre d'édition d'une baie avec volet, onglet Lumière : lames orientables et avancée de toit](images/editor-opening-dialog-pc-dark-fr.png) |
| <img src="images/editor-room-dialog-phone-light-fr.png" width="300" alt="Fenêtre d’édition d’une pièce au téléphone"> | <img src="images/editor-opening-dialog-phone-light-fr.png" width="300" alt="Fenêtre d’édition d’une ouverture, onglet Lumière, au téléphone"> |

### Sélection multiple

Sélectionnez plusieurs éléments (cadre, Ctrl+clic, Ctrl+A) : la barre flottante agit sur tous (*Modifier*, *Dupliquer*,
verrou, *Supprimer*). *Modifier* ouvre une fenêtre avec les réglages communs (**Général** : **Aligner**, **Masquer en vue**, nom du
groupe), la liste de la sélection (**Sélection**) et les actions groupées (**Grouper**, verrou, dupliquer, supprimer), en aperçu ensemble.

### Verrou, couleurs nommées, pastilles dans leur pièce

*Nouveau en 0.2.0* :

- **Verrou** (cadenas dans la barre flottante, la fenêtre d'édition et *Calques › Éléments du plan* ; `locked: true` sur
  une pièce, une ouverture, une pastille, un texte ou un meuble) : toujours sélectionnable et modifiable, mais plus
  déplacé ni redimensionné à la souris ou aux flèches, et un clic dessus va à l'élément dessous. Les murs et les limites
  se verrouillent par calque.
- **Couleurs nommées** (⚙ Paramètres › Affichage › *Couleurs nommées*, `palette`) : proposées dans chaque sélecteur de
  couleur ; un élément qui utilise un nom suit la palette quand elle change.

  ```yaml
  palette:
    accent: "#e8710a"
    bleu_mur: "rgb(30, 90, 160)"
  badges:
    - {entity: light.sejour, pos: [200, 150], color: accent}
  ```
- **Pastilles seulement dans la vue de leur pièce** : `zoom_only: true` sur une pastille, ou `badge_style.zoom_only: true`
  pour toutes (⚙ Paramètres › Pastilles d'appareils).

**Section Fiche** (ouverture, pastille, meuble) : *Au toucher, en vue* (par défaut, ouvrir sa fiche, plus d'infos, rien),
**Protégé**, **Toujours demander confirmation** (marche / arrêt confirmés, voir [Sécurité](Security-FR)), titre de la fiche, *Bouton « Plus d'infos »*, ses widgets, **Ajouter un widget**, **Remplir depuis
l'appareil** (un aperçu des widgets proposés depuis le même appareil, puis **Ajouter** ou **Remplacer la fiche**),
**Enregistrer la fiche comme modèle**. Tant que l'élément est sélectionné, la colonne de droite montre sa vraie fiche.

![Remplir depuis l'appareil sur le tableau électrique : aperçu de la fiche proposée](images/editor-fill-from-device-pc-dark.png)

## Ateliers

Un atelier est un dialogue en deux étapes : **1. Choisir le type**, puis **2. Réglages** avec un aperçu en direct.
**Ajouter** pose le résultat, **Enregistrer dans Mes modèles** le garde pour plus tard (au besoin avec **Entités à choisir
à chaque ajout**). Plein écran au téléphone.

### Créer un widget

*Ajouter un widget › Créer un widget* : choisissez l'un des 11 types (Tuile + courbe, Jauge, Liste d'entités, Commande,
Serrure, Thermostat, Climat des pièces, Périodes, Tarif en direct, Véhicule électrique, Séparateur), réglez l'essentiel
(titre, icône, entités, unité, min / max…) et le panneau (gauche ou droit ; la fiche quand il est ouvert depuis une
fiche).

![Créer un widget](images/create-widget-pc-light.png)

### Créer une ouverture

*Ajouter › Ouvertures › Créer une ouverture* : choisissez un préréglage, puis le nom, le type, les vantaux, le côté
d'ouverture, vers l'extérieur, les capteurs (contact, volet, motorisation ; laissés vides, ils sont cherchés dans la pièce
à la pose) et l'animation, avec un aperçu sur un bout de mur. **Ajouter** arme l'outil Ouverture : cliquez ses deux
extrémités sur un mur. Une ouverture tracée se rouvre dans l'atelier avec **Modifier dans l'atelier** pour appliquer un
autre préréglage sans la redessiner.

![Créer une ouverture : porte + volet + contact, un vantail à gauche](images/create-opening-pc-dark.png)

### Créer un meuble

*Ajouter › Meubles › Créer un meuble* : partez d'une forme de base (rectangle, rectangle arrondi, rond, forme en L) ou de
n'importe quel meuble du catalogue, puis réglez le nom, la taille, la catégorie, les mots de recherche, la couleur, une
entité éventuelle et la liste des formes. Les formes se modifient **directement dans l'aperçu** :

- cliquez une forme pour la sélectionner (sa ligne est surlignée), glissez-la, redimensionnez-la avec ses 8 poignées
  (Maj garde les proportions) ;
- glissez les points des traits et des polygones ; le **+** au milieu d'une arête ajoute un point ; un appui long, Suppr
  ou le bouton de la ligne en retire un (un polygone en garde au moins 3) ;
- aimantation sur une grille de 5 cm et aux bords et centres du meuble et des autres formes, avec des guides ; Alt ou le
  bouton aimant la coupe ; les formes restent dans le meuble ;
- les flèches déplacent de 1 cm (Maj : 10 cm) ; Ctrl+Z / Ctrl+Y annulent dans l'atelier ; **Agrandir l'aperçu** grossit
  l'aperçu.

![Créer un meuble : un banc en L avec une forme sélectionnée et ses poignées](images/create-furniture-pc-light.png)

![Sélectionner, glisser et redimensionner les formes dans l'aperçu](images/furniture-shapes.gif)

Un meuble posé se rouvre dans le même atelier avec **Personnaliser la forme** (meuble du catalogue) ou **Modifier la
forme** (meuble personnalisé). Le YAML est décrit dans [Meubles › Meubles personnalisés](Furniture-FR#meubles-personnalisés).

## Mes modèles

Presque tout s'enregistre pour être réutilisé, dans la configuration de la carte (`templates`) :

| Depuis | Bouton | Option |
|---|---|---|
| Une pastille, une ouverture, un widget | **Modèle** dans sa fenêtre d'édition | **Garder les entités** (sinon elles sont demandées à chaque usage) |
| Un meuble | **Modèle** | Garder les entités (seulement s'il est connecté) |
| Une fiche | **Enregistrer la fiche comme modèle** | Garder les entités |
| Un atelier | **Enregistrer dans Mes modèles** | Entités à choisir à chaque ajout |

Les modèles apparaissent dans **Ajouter › Mes modèles** (un meuble personnalisé dans sa catégorie du catalogue, avec ✎
pour le modifier) ; 🗑 en supprime un (annulable avec Ctrl+Z). Les champs d'entité à choisir (`ask`) sont vidés et
surlignés pour les widgets, cherchés dans la pièce pour les ouvertures et les meubles.

## Bibliothèque de widgets

*Nouveau en 0.3.0.* **Ajouter › Widgets › Bibliothèque de widgets** (ou *Bibliothèque* dans *Ajouter un widget*, ou ✎ sur
un modèle de widget) ouvre tous les modèles de widgets dans une fenêtre : recherche, vrai aperçu à la taille d'un panneau
PC ou d'un téléphone, réglages du widget et, sous chaque champ d'entité, *À choisir à chaque placement*. **Placer à gauche** /
**Placer à droite** ajoutent une copie au panneau de la maison ou de la pièce ; **Nouveau modèle**, **Dupliquer**,
**Supprimer** (les copies sont détachées, rien ne casse).

![La bibliothèque de widgets : liste des modèles, vrai aperçu, réglages, Placer à gauche / à droite](images/widget-library-pc-dark.png)

Une copie posée depuis un modèle est **liée** (`template`) : sa fenêtre affiche *Copie du modèle « … »* avec **Mettre à
jour** (applique le modèle, garde les entités propres à la copie), **Ouvrir** et **Détacher**. **Mettre à jour les N
copies** dans la bibliothèque le fait pour tout le plan, après confirmation, en un seul pas d'annulation.

## Partager et importer un partage

*Nouveau en 0.3.0.* **Partager** sur un widget, une pastille, une ouverture ou un meuble sélectionné (barre flottante),
dans la bibliothèque de widgets, ou **Partager…** dans *Exporter / importer le plan*. Cochez ce qu'il faut partager ; vous
obtenez un YAML lisible (`maquette_share: 1`) ou un **code compact** (`MAQ1:`) pour les messageries. Par défaut vos
entités deviennent des espaces réservés (`"<<battery>>"`, avec domaine, classe d'appareil et unité), et noms des lignes,
données d'action et liens sont retirés ; *Garder mes entités* les partage telles quelles. Copier ou télécharger : rien
n'est envoyé nulle part.

Pour importer, collez le texte ou ouvrez le fichier dans *Exporter / importer le plan* (plan, partage et code compact
sont reconnus). Avant tout changement, vous voyez ce qui est importé, les commandes qu'il porte (sensibles signalées), ce
qui est ignoré, et une ligne par espace réservé à associer à vos entités (*Remplir d'après un appareil* propose un
appareil entier). Ajout à vos modèles (par défaut) ou pose sur le plan ; le plan n'est jamais remplacé, et toute commande
importée reçoit `confirm: true`. Format : [Référence › Format de partage](Reference-FR#format-de-partage).

## Export et import

Le bouton **Exporter / importer** montre tout le plan en YAML ou en JSON (clés anglaises, exactement comme dans le
tableau de bord) :

![Le dialogue d'export / import](images/export-pc-dark.png)

- **Copier**, **Télécharger** (`plan-<id>.yaml` ou `.json`), **Ouvrir un fichier…** (.yaml, .yml, .json) ;
- collez un plan et cliquez sur **Importer** : il remplace le plan actuel en une seule étape annulable et garde le `type`
  et l'`id` de la carte ; **Enregistrer** pour le garder ;
- **Versions précédentes** : **Charger** met une version enregistrée dans la zone de texte, puis **Importer**.

L'import vérifie la structure (listes, contours des pièces) et refuse les plans écrits avec les anciennes clés françaises
(`pieces`, `murs`…). Un plan différent du plan actuel affiche d'abord **Vérifier avant d'importer** : les services de ses
boutons de pièce (les sensibles marqués), les entités que ses widgets commandent, ses liens, les valeurs retirées car
invalides et les clés du tableau de bord ignorées ; rien n'est appliqué avant un clic sur **Importer**. N'importez que des
plans de personnes de confiance : voir [Sécurité › Vérification à l'import](Security-FR#vérification-à-limport).

## Calques

**Calques** (une fenêtre depuis la 0.2.0) liste les calques en deux groupes, **Au-dessus du dessin** (étiquettes des pièces, étiquettes des zones,
appareils, textes) et **Dessin** (pièces, sous-zones, halos de lumière, meubles, limites, murs, ouvertures). Glissez une
ligne (ou ↑ / ↓) pour changer l'ordre, 👁 pour masquer un calque en vue, 🔒 pour laisser passer les clics dans l'éditeur.
**Éléments du plan** liste chaque pièce, appareil, ouverture, meuble, texte, widget, puce et groupe : un clic ouvre
sa fenêtre d'édition, Échap revient à *Calques*. Voir [Dessiner le plan › Calques et groupes](Drawing-the-plan-FR#calques-et-groupes). Les réglages de l'*Image de fond* (envoi, calibrage, *Sol des pièces*) sont décrits dans [Étages](Floors-FR#image-de-fond).

![Calques](images/layers-pc-light.png)

## Ambiance et animations

*Nouveau en 0.2.0* : une fenêtre à 6 onglets, comme ⚙ Paramètres : **Général** ([ambiance](Ambience-FR) : intensité,
nord, jour et nuit, météo, traces), **Lumière** ([lumière](Light-FR), avec une pièce fictive à n'importe quelle heure et
par n'importe quel temps), **Personnes**, **Énergie**, **Animations** ([par événement](Ambience-FR#animations)) et
**Alertes** ([alertes plein plan](Summary-chips-and-alerts-FR#alertes-plein-plan)). L'ambiance n'est dessinée dans
l'éditeur que pendant qu'elle est ouverte (un aperçu en direct sur le plan derrière). *Personnes › Placer sur le plan*
permet de glisser les avatars des personnes présentes.

| Ordinateur | Téléphone |
|---|---|
| ![La fenêtre Ambiance, onglet Lumière](images/ambience-light-tab-pc-light-fr.png) | <img src="images/ambience-light-tab-phone-light-fr.png" width="260" alt="La fenêtre Ambiance, onglet Lumière, au téléphone"> |

## Paramètres

⚙ **Paramètres** regroupe les options de toute la carte, en onglets : **Général**, **Affichage**, **Fonctions**,
**Pièces et légende**, **Personnes sur le plan** (quand les personnes sont affichées), **Pastilles d'appareils**,
**Interaction**, **Apparence** (*nouveau en 0.4.0*, voir [Thèmes](Themes-and-languages-FR#thèmes)) et **À propos**. *Affichage* contient aussi les *Couleurs nommées* et un lien vers l'onglet *Lumière*. Les changements sont prévisualisés en direct et annulables ; un réglage remis à sa valeur par défaut sort
du YAML ; un nombre hors bornes est refusé. La liste complète des champs et des clés est dans
[Référence › Réglages généraux](Reference-FR#réglages-généraux).

Sous le titre : la version installée (*Maquette 0.3.0*) et deux liens, **Documentation** (le README du dépôt) et
**Signaler un problème** (ses issues). Indiquez la version quand vous signalez un problème.

*Nouveau en 0.4.0.* **À propos** donne la version, si une mise à jour est disponible (avec HACS : **Mettre à jour** l'installe, puis **Recharger** ; sans HACS la carte ne vérifie rien), les liens du projet (dépôt, wiki, démo en ligne, notes de version, problèmes, discussions), un bouton **Quoi de neuf dans la X.Y.Z** (rouvre la fenêtre des nouveautés), une invitation à mettre une étoile et l'interrupteur de l'[avis de nouvelle version](Reference-FR#avis-de-nouvelle-version).

![Paramètres, onglet Général](images/settings-general-pc-dark.png)

## Sur téléphone ou tablette

- La barre a deux rangées ; les boutons moins fréquents sont dans ⋮ **Plus d'outils**.
- *Nouveau en 0.3.0.* Les boutons de zoom sont dans l'en-tête de la carte, comme hors de l'éditeur, au lieu de couvrir le
  plan (`interaction.zoom_buttons` : `map` les garde sur le plan).
- Touchez un élément pour sa barre flottante ; sa fenêtre d'édition et les autres fenêtres sont en plein écran.
- Terminez murs, clôtures et pièces de forme libre avec **Terminer**. Pincez pour zoomer.
- Le dialogue Ajouter un widget et les ateliers sont en plein écran ; dans *Créer un meuble*, l'aperçu reste en haut
  pendant qu'on fait défiler le formulaire, et un appui long retire un point.
- Les indications clavier et le bouton des raccourcis sont masqués sur les écrans seulement tactiles.

| Éditeur | Plus d'outils |
|---|---|
| ![L'éditeur au téléphone](images/editor-phone-light.png) | ![Menu Plus d'outils](images/editor-more-menu-phone-light.png) |
