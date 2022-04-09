The game runs on a model-view design. The model is separated into several sections, including total world, entities in that world, especially the player. Each of the entities have some sort of state machine which designates how they move, as well as moving and standing animations. The player state machine is connected directly to the keyboard inputs. 
The key classes are below:  
[World](https://github.com/bjucps209/spring22-team2/blob/main/Cutting%20Corners/src/model/World.java)  
[Level](https://github.com/bjucps209/spring22-team2/blob/main/Cutting%20Corners/src/model/Level.java)  
[Screen](https://github.com/bjucps209/spring22-team2/blob/main/Cutting%20Corners/src/model/Screen.java)  
[Entity](https://github.com/bjucps209/spring22-team2/blob/main/Cutting%20Corners/src/model/Entity.java)  
[Player](https://github.com/bjucps209/spring22-team2/blob/main/Cutting%20Corners/src/model/Player.java)  
[Enemy](https://github.com/bjucps209/spring22-team2/blob/main/Cutting%20Corners/src/model/Enemy.java)  
and [Item](https://github.com/bjucps209/spring22-team2/blob/main/Cutting%20Corners/src/model/Item.java)  