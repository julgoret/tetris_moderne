# Tetris Moderne

Tetris jouable dans le navigateur, présenté par Le Garage Moderne (ateliers associatifs) :
https://legaragemoderne.org/tetris-moderne/

Ce jeu est une libre adaptation de [Blockrain.js](https://github.com/Aerolab/blockrain.js)
(Aerolab, licence MIT), lui-même basé sur le travail de Peter Coles.

## Lancer le jeu en local

Aucune installation nécessaire : ouvrir `index.html` dans un navigateur,
ou servir le dossier avec un petit serveur statique, par exemple :

```bash
python3 -m http.server 8000
```

puis ouvrir http://localhost:8000/

## Structure

- `index.html` — page du jeu
- `css/blockrain.css` — styles du plugin Blockrain
- `css/style.css` — styles de la page
- `js/blockrain.jquery.min.js` — moteur du jeu (Blockrain)
- `js/jquery-1.11.1.min.js` — dépendance jQuery
- `assets/blocks/custom/` — images des blocs (thème `custom`)

## Responsive & tactile

Le plateau s'adapte à la taille de l'écran (téléphone, tablette, desktop) et se
recalcule automatiquement lors d'un redimensionnement ou d'un changement
d'orientation.

Sur les écrans tactiles (ou les fenêtres étroites), des boutons de commande
apparaissent en bas du plateau :

- ◀ ▶ : déplacer la pièce
- ⟲ ⟳ : tourner la pièce
- ▼ : lâcher la pièce

## Contrôles clavier

- Flèches gauche/droite : déplacer la pièce
- Flèche haut : tourner la pièce
- Flèche bas : accélérer la descente
- Espace : lâcher la pièce

## Licence

Le code de Blockrain est distribué sous licence MIT (voir `LICENSE.txt`).
