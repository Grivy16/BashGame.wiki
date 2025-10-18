# Méthodes du Jeu

### `start_game()`
Lance le jeu avec le personnage et l'animation.

### `skin()`
Anime le personnage en alternant ses skins.

### `create_wall()`
Affiche les murs dans la grille selon les coordonnées.

### `add_vertical_wall(x, y)` / `add_horizontal_wall(x, y)`
Ajoute un mur vertical ou horizontal.

### `remove_vertical_wall(x, y)` / `remove_horizontal_wall(x, y)`
Supprime un mur vertical ou horizontal.

### `resize_map(new_width, new_height)`
Redimensionne la grille du jeu.

### `move(direction)`
Déplace le personnage (up, down, left, right) en respectant les murs.

### `wall(x, y)`
Vérifie si une case est libre (True) ou bloquée par un mur (False).

### `set_text(position, text)`
Affiche un texte en haut ou en bas de l'écran (`position` = "top" ou "bottom").

### `detect_flèches()`
Boucle qui détecte les touches du clavier pour déplacer le personnage ou quitter le jeu.

### `quit_game()`
Arrête le jeu et les threads, et ferme la console proprement.