# Classe `Game`

La classe principale du module. Elle gère la logique du jeu et du menu.

## Initialisation

```python
game = Game(width=30, height=10)
```
    width : Largeur de la grille (par défaut 30)

    height : Hauteur de la grille (par défaut 10)

Attributs principaux :

    game_list : La grille du jeu

    skins : Liste des apparences du personnage

    coordonnates : Position du personnage (tuple x, y)

    wall_vertical_coordonnates : Coordonnées des murs verticaux

    wall_horizontal_coordonnates : Coordonnées des murs horizontaux

    textlist : Textes affichés en haut et en bas

    menu_items : Liste des items du menu

    menu_index : Index actuel du menu

    menu_actions : Dictionnaire associant items du menu et fonctions