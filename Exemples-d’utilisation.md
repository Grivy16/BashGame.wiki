# Exemples

### Créer un jeu simple avec menu

```python
from BashGame import Game
import threading, time

game = Game()
game.menu_items = ['Start', 'Option', "Quit"]

def demo_start():
    threading.Thread(target=say_text, args=("Bonjour !",), daemon=True).start()
    game.start_game()

def option():
    print("Option sélectionnée")

game.set_menu_action("Start", demo_start)
game.set_menu_action("Option", option)
game.set_menu_action("Quit", game.quit_game)

game.add_vertical_wall(5,10)
game.add_horizontal_wall(6,5)

game.start()