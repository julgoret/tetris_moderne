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

Le jeu cible deux formats principaux :

- **Téléphone (portrait)** : plateau pleine largeur, boutons ◀ ▶ ▼ ⟲ ⟳ en barre
  en bas du plateau.
- **Borne tactile 5/4 (paysage)** : plateau haut (10×20 conservé), boutons
  latéraux ◀ ▶ ⟲ ⟳ et ▼ sous le plateau.

Le plateau se recalcule automatiquement lors d'un redimensionnement ou d'un
changement d'orientation. Les commandes tactiles s'activent sur les écrans
tactiles, en paysage, ou dans les fenêtres étroites (≤ 700px).

## Mode démo

Si aucune action pendant 10 s (écran d'accueil ou après un Game Over), le jeu
passe en mode démo : un bot joue automatiquement en boucle. Un toucher ou une
touche clavier interrompt la démo et relance directement une partie jouable.

## Contrôles clavier

- Flèches gauche/droite : déplacer la pièce
- Flèche haut : tourner la pièce
- Flèche bas : accélérer la descente
- Espace : lâcher la pièce

## Licence

Le code de Blockrain est distribué sous licence MIT (voir `LICENSE.txt`).
