### Ship Placement screen
   * hit area of map is too high. (Alex W)
   * Buttons to switch a ship between horz and vert. (Dale)

### Game screen
   * When you fire at a place that been hit, the score will increment. (Adon)

### GameController.cs

AddNewState Function:

       UtilityFunctions.Message = "";
       // BUG : DALE - Removed this as it was causing an exception in the tests but not in actual build - seems to have no purpose.
   