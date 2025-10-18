# FAQ et Astuces

### Q : Comment changer le skin du personnage ?
R : Modifier `game.skins = ["@", "#"]` par exemple.

### Q : Comment ajouter des murs ?
R : `game.add_vertical_wall(x, y)` ou `game.add_horizontal_wall(x, y)`

### Q : Comment afficher un texte animé ?
R : Utiliser la fonction `say_text("Texte")` en thread pour ne pas bloquer le jeu.

### Astuce :
- Les murs bloquent le personnage. Utilisez `game.wall(x, y)` pour vérifier.
- `keyboard` doit être installé (`pip install keyboard`) pour la détection des touches.