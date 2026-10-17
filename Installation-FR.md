🇬🇧 [English version](Installation)

# Installation

Maquette tient en deux fichiers JavaScript : `maquette-card.js` (la carte, les textes français et anglais et la démo) et,
*nouveau en 0.3.0*, `maquette-editeur.js` (l'éditeur), que la carte charge d'elle-même à la première ouverture de
l'éditeur. Rien d'autre à installer : ni intégration, ni module complémentaire.

Pour essayer avant d'installer : la [démo en ligne](https://toomuhtsh.github.io/maquette-card/) fait tourner l'appartement de démo dans votre navigateur.

## Prérequis

- **Home Assistant 2023.9 ou plus récent** (la version déclarée à HACS). Voir
  [FAQ › Quelle version de Home Assistant ?](Troubleshooting-and-FAQ-FR#quelle-version-de-home-assistant-)
- Un navigateur récent ou l'application compagnon : **Chrome / Edge 111+, Safari 16.4+ (iOS 16.4+), Firefox 121+**
  (la carte utilise `color-mix()` et `:has()`). Maquette est développée et testée avec des navigateurs Chromium.
- Pour **modifier** le plan : un compte **administrateur** Home Assistant. Les autres utilisateurs voient le plan, jamais
  l'éditeur.

## Avec HACS (dépôt personnalisé)

1. Dans Home Assistant, ouvrir **HACS**.
2. Menu **⋮ › Dépôts personnalisés**.
3. Dépôt : `https://github.com/TooMuhtsh/maquette-card`, type **Dashboard** (Tableau de bord), puis **Ajouter**.
4. Chercher **Maquette** dans HACS, l'ouvrir et cliquer sur **Télécharger**.
5. Recharger le navigateur (ou fermer et rouvrir l'application) quand HACS le demande.

HACS ajoute la ressource du tableau de bord et télécharge les deux fichiers. Les mises à jour apparaissent ensuite dans HACS comme pour toute carte ; les versions publiées sont stables, l'interrupteur *Pre-release* n'est pas nécessaire.

## Installation manuelle

1. Télécharger `maquette-card.js` **et** `maquette-editeur.js` dans les fichiers de la
   [dernière version](https://github.com/TooMuhtsh/maquette-card/releases/latest) du dépôt (GitHub › *Releases*). Depuis
   la 0.3.0, l'éditeur est un fichier à part que la carte charge d'elle-même à la première ouverture de l'éditeur.
2. Les copier tous les deux dans `/config/www/`, côte à côte (le dossier `www` de la configuration ; le créer au besoin, puis
   redémarrer Home Assistant une fois pour que `/local/` soit servi).
3. **Paramètres › Tableaux de bord › ⋮ › Ressources › Ajouter une ressource** :
   - URL : `/local/maquette-card.js`
   - Type de ressource : **Module JavaScript**
4. Recharger le navigateur.

> Le menu **Ressources** n'apparaît qu'avec le **mode avancé** activé dans votre profil utilisateur.

Seul `maquette-card.js` est ajouté en ressource. Si `maquette-editeur.js` manque ou vient d'une autre version, la carte
fonctionne toujours et le signale quand vous essayez d'ouvrir l'éditeur.

Pour une mise à jour manuelle, remplacer les deux fichiers et changer l'URL de la ressource pour forcer le navigateur à le
recharger, par exemple `/local/maquette-card.js?v=2`.

## Vérifier que c'est chargé

- Dans l'éditeur, **⚙ Paramètres** affiche la version installée sous son titre (*Maquette 0.4.0*), avec les liens
  *Documentation* et *Signaler un problème*.
- La console du navigateur (F12) affiche aussi un bandeau bleu **MAQUETTE 0.4.0** au chargement du fichier.
- Dans un tableau de bord, **Ajouter une carte** propose **Maquette** et **Maquette — démo**.
- **Paramètres › Tableaux de bord › Ajouter un tableau de bord** propose **Maquette** (un plan vierge) et **Maquette —
  démo** (dans les versions de Home Assistant qui listent les stratégies de tableau de bord personnalisées ; sinon,
  ajoutez la carte à n'importe quel tableau de bord).

## Ensuite

[Premiers pas](Getting-started-FR) : votre premier plan en quelques minutes.
