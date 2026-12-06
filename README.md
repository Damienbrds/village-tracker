# Village Tracker

Suivi de progression Clash of Clans à partir de l'export de données du jeu.

## Lancer le site

```powershell
node tools/serve.js
```

Puis ouvre http://localhost:8080.

## Installer sur téléphone

Site en ligne : https://damienbrds.github.io/village-tracker/

- **Android (Chrome)** : bouton ⬇ en haut à droite, ou menu ⋮ → *Installer l'application*
- **iPhone (Safari)** : bouton ⬇ en haut à droite pour l'aide, ou *Partager* → *Sur l'écran d'accueil*

L'app fonctionne ensuite hors connexion (`sw.js` garde le site et les images en cache).

## Importer ton village

1. Dans le jeu : **Paramètres → Plus de paramètres → Exporter les données → Copier**
2. Sur le site : colle le texte puis clique sur **Analyser mon village**
3. Après chaque session de jeu, refais un export puis clique sur **Mettre à jour**

L'export reste dans ton navigateur (localStorage). Rien n'est envoyé ailleurs.

## Assistants (apprenti ouvrier, assistant du labo)

Sur la vue d'ensemble, sous les panneaux **Ouvriers** et **Laboratoire**, tu peux activer chaque assistant et régler son niveau.
Par défaut ils sont actifs et travaillent **tous les jours** (« H24 ») : le niveau est lu dans l'export s'il y figure,
sinon c'est le niveau max de ton HDV (modifiable). Le calcul compte `niveau` heures de progression gagnées par jour
(boost d'1 h, une fois par jour) ; l'apprenti n'accélère qu'un ouvrier, donc son gain est réparti sur tous tes ouvriers.

## Plan & ressources

L'onglet **Plan & ressources** simule la suite de ton village : dès qu'un ouvrier (ou le labo, l'animalerie) se libère,
il lance l'amélioration possible **la plus chère**. Tu y trouves des conseils dans l'ordre, une courbe par ressource
(mesurée à chaque export + prévue), ce qu'il faut avoir dépensé à 30 jours / 3 mois / 6 mois / 1 an, et la liste
ordonnée des prochaines améliorations. Il tient compte de tes ouvriers, potions et assistants. L'historique se
construit tout seul : un point est ajouté à chaque nouvel export (l'export du jeu ne contient pas le stock de ressources).

## Mettre à jour les données du jeu

Après une mise à jour de Clash of Clans (nouvel HDV, nouvelles troupes…) :

```powershell
node tools/build-data.js
```

Puis, pour récupérer les images des nouveautés (les images déjà présentes ne sont pas retéléchargées) :

```powershell
node tools/fetch-images.js
```

Le premier script régénère `data/game-data.js` à partir des données publiques de
[ClashKingAssets](https://github.com/ClashKingInc/ClashKingAssets) (niveaux, coûts, durées, noms en français).

## Fichiers

- `index.html`, `assets/style.css`, `assets/app.js` : le site
- `data/game-data.js` : données du jeu (fichier généré)
- `data/images.js` + `assets/img/` : images du jeu (générées par `tools/fetch-images.js`)
- `tools/build-data.js` : génère les données
- `tools/fetch-images.js` : télécharge les images
- `tools/serve.js` : serveur local
