All of the scripts listed in index.html are loaded.

common.js runs some initial assets setup. Then main.js runs.

From main.js:
1. the cookies are loaded
2. the game is initialized
3. the screen is switched to the main menu.

This game requires each screen to have a custom keyboard setting defined. screenManager.js allows the game to switch to another screen and another keyboard. Just call the setScreenAndKeyboard() method.
