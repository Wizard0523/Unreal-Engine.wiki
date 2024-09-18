## Forward/Backward and Left/Right
1. Bind axes to functions: https://github.com/Wizard0523/Unreal-Engine/wiki/Binding-Input-to-Functions <br>
2. Setup Game mode: Create a game mode blueprint class, set default pawn class to your character blueprint, set default game mode to the game mode you created, inside project settings. <br>
-- make sure you have a player start somewhere in the level
3. Define MoveForwardBackward() and MoveLeftRight() <br>
AddMovementInput() takes a vector as an argument, and moves the actor in that direction? It is a member of UPawnMovement, which is inherited by UPlayerMovement, which is included in ACharacter by default

## Jump
1. Bind Jump to action
2. in PlayerCharacterBP blueprint graph, use jump input event and function. 

## Camera Movement
1. Bind look right/left and up/down to axes
2. 