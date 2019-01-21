All of the scripts listed in index.html are loaded.

The common.js runs some initial assets setup. Then main.js runs.

From main.js:
1. the cookies are loaded
2. the game is initialized
3. the screen is switched to the main menu.

This game requires each screen to have a custom keyboard setting defined. The screenManager.js allows the game to switch to another screen and another keyboard. Just call the setScreenAndKeyboard() method.

Before a game starts, it activates the calculationLoop() and the requestAnimationFrame().
The calculationLoop() just calculates stuff in a loop of 30FPS.
The requestAnimationFrame() draws all of the stuff onto your browser when it can.

When the game is over, these loops are told to stop.
