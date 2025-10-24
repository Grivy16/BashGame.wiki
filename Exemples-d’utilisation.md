# Exemples

### Créer un jeu simple avec menu

```python
from BashGame import Game

game = Game()
game.menu_items = ['Start', 'Option', "Quit"]

def demo_start():
    game.set_text("top", "Hello world.")
    game.start_game()

def option():
    print("Option sélectionnée")

game.set_menu_action("Start", demo_start)
game.set_menu_action("Option", option)
game.set_menu_action("Quit", game.quit_game)

game.add_vertical_wall(5,10)
game.add_horizontal_wall(6,5)

game.start()
```

![ezgif-5bed65e96b7e36](https://github.com/user-attachments/assets/e18f694c-53cd-4003-9255-afc7c57467c8)
 