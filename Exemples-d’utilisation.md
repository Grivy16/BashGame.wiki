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

![ezgif-557f74be7b55d8](https://github.com/user-attachments/assets/39e89a13-73b5-4eed-9875-39a0673f7fb9)
## 