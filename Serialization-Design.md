The file format we will use for saving the state of the game and all it's components will be a binary file. <br>
Each object will have it's own serialize/deserialize method to read/write data from/to a binary file. <br> <br>

**Note:** The world instance will have save/load methods that call the player serialize methods and the levels serialize methods.  Which will recursively call every objects serialize method as needed to save an entire game state.

The binary file will be saved with the following format/order: <br>
```
currentLevel
difficulty

playerInventory
playerEquippedItem
playerArmor
Strength
Speed
Health

levelNumber
  totalEnemies
  currentScreen
  currentRow
  currentCol
  screens
     entitiesOnScreen
         entityCoords
         entityType
         entityHealth
     grid
     location
     screenLeft
     screenRight
     screenUp
     screenDown

  

```
Where each variable corresponds to the variables of the object:
<br>
<br>
Ex.
* currentLevel = The world's currentLevel variable (int)
  * totalEnemies = the currentLevel's totalEnemies variable (int)
  * screens = the list of screens the level has (Screen[][])
<br> and so on...
<br>



Save/load file implementations
* [Serialize Test Class](https://github.com/bjucps209/spring22-team2/blob/main/Cutting%20Corners/src/SerializeTest.java)
* [World Class](https://github.com/bjucps209/spring22-team2/blob/main/Cutting%20Corners/src/model/World.java)

# Design Review
2022/04/12 Ethan Collins Recommended adjustments:
* Note the use of planned recursive serialization for objects with instance variables of other objects.
