# Méthodes du Menu

### `start()`
Lance le menu interactif.

### `show_menu_loop()`
Boucle qui affiche le menu et gère les touches (haut/bas/entrée).

### `show_menu()`
Affiche le menu sur la console.

### `set_menu_action(item_name, func)`
Associe une action (fonction) à un item du menu.

### Exemple :

```python
def demo_start():
    print("Le jeu démarre !")
    game.start_game()

game.set_menu_action("Start", demo_start)