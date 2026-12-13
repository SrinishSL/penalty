# Updates: `football` compared with `football2`

## Control modes

`football` adds a control-mode selector in Settings. Choose the mode that fits how you want to play:

- **Keyboard only:** Move with WASD, aim with the mouse, hold the mouse button to shoot, press Space to pass, and press E to tackle or dive.
- **Keyboard and mouse:** Hold W to move toward the pointer. Aim with the mouse and use the mouse, Space, and E for actions.
- **Mouse only:** Hold the right mouse button and move the pointer to guide your player. Double-click and hold the right button to sprint. Left-click and drag to shoot. Double-click and drag with the left button to pass while carrying the ball, or slide/dive when you do not have it.

`football2` does not provide this selector or these three selectable control modes.

## Settings panel

`football` adds a Settings button that opens a panel for choosing the PC control mode. Each option describes its movement and action controls. Changing modes clears held or queued inputs so an action from the previous mode does not carry over.

## Emoji reactions

During a match, `football` provides a reaction button, which can also be opened with **T**. The tray offers seven reactions: clapping, raised hands, a heart, a soccer ball, a goal net, an angry face, and a party popper. Choosing one briefly displays an animated reaction near the reaction controls, then closes the tray.

## AFK and player-left detection

`football` tracks whether the human-controlled player is providing input. After more than 20 seconds without input, the player is treated as AFK and the AI takes over. When the player provides input again, control returns to them.

If the player leaves the page or closes the tab, the game marks them as having left and the AI plays their player. The game displays a player-left message. If every human player has left, the match ends. There is also a restart-specific timeout: if the human is taking a kickoff or other restart and remains idle for more than 10 seconds, the game switches to AI control for that player; for a kickoff, the AI automatically takes the shot.
