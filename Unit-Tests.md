Here is a list of unit tests that we are creating. Each unit test will have it's rough design described here. Input a code block for each of your unit tests on this page with a description of how it needs to be built. Dale's are done as an example (but not finished).

### Player.cs *(Dale)*
- IsDestroyed

        1. Set up a grid.
        2. Set up a player.
        3. Place all ships for player.
        4. call IsDestroyed and ensure it returns false.
          a. Shoot one of the players cells containing a ship.
          b. call IsDestroyed and ensure it returns false.
          c. Repeat for all but last cell containing a ship
        5. shoot last cell containing ship
        6. call IsDestroyed and ensure it returns true.


### GameController.cs *(Dale)*
- CurrentState

        1. Create game
        2. add necessary states
          a. Set game to menu screen
          b. Call CurrentState and check it returns "Menu" screen
          c. repeat for other screen types

- AddNewState - **DONE**

        1. Create game
        2. Add a new state
        3. check state exists by calling ??

- SwitchState - **DONE**

        1. Create game
        2. add necessary states
        3. set state to state 1
        4. call CurrentState to check it is state 1
        5. call SwitchState to change to state 2
        6. call CurrentState to check it is state 2

- EndCurrentState - **DONE**

        1. Create game
        2. add necessary states
          a. set state to game screen
          b. call CurrentState to check it is game screen
          c. call EndCurrentState
          d. call CurrentState to check it is next logical state
          e. repeat for other relevant possibilities.

### SeaGrid.cs *(Adon)*
- MoveShip
- HitTile

### Tile.cs *(Adon)*
- ClearShip

### UtilityFunction.cs *(Alex L)*
- IsMouseInRectangle

### AttackResult.cs *(Alex L)*
- AttackResult
- ToString

### BattleshipsGame.cs *(Alex W)*
- Shoot

### Ship.cs *(Alex W)*
- IsDeployed
- IsDestroyed
- AddTile
- Remove
- Hit