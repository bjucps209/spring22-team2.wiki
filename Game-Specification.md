# Introduction
Welcome to the world of Cutting Corners, a top-down pseudo-RPG fighter game. Guide the time traveler Cirkyle, The Rounded (Depicted below), through various different levels in time in search of the greatest pot pie, all while surviving the dreaded polygons. Fight or flight your way to pie paradise, collecting items, skills, and powerups as you go. Defeat those in your way and find the perfect pie to win. 
## Cirkyle
![Cirkyle v1](https://user-images.githubusercontent.com/98173710/162551920-24097c3b-efca-48e0-b1e6-4474e70c4f4d.png)

# Details
## Game Play
Each level will consist of a map with many segments (an example is included below). Each new segment of the map will contain some enemies which can be fought using the mouse or avoided, as well as obstacles which will block player movement. One of the segments on each level will contain a boss (depicted below in static and attacking forms), which once defeated will grant access to the next level. Points and experience are granted from defeating enemies (depicted below), and when enough experience is earned, skill points are awarded, which may be spent on unlocking new skills.
## Pausing
The player may pause the game at any moment. This will freeze all entities in place and bring up the pause menu. From there the user may resume the game, save and exit or exit without saving, by selecting the respective buttons.
## Inventory System
The player may open their inventory at any time, this will display all of their collected items and allow them to equip a weapon, a piece of armor, and a consumable item. These will function as the player's main form of interacting with enemies, and will adjust they player's speed, strength or health, at varying rates depending on which items are equipped.
## Levels 
There will be 4 levels automatically loaded into the game as the default campaign.
* A level set in caveman times with exclusively square enemies, which will contain the cube boss at the end.
* A level set in ancient Egypt with both square and triangle enemies, which will contain the pyramid boss at the end.
* A level set in medieval times, with square, triangle and hexagon enemies, which will contain the dodecahedron boss at the end.
* A secret level which can be accessed by finding the secret exit of one of the default levels. It will contain all forms of enemies, and use the evil circle as its boss.
### Segment example
![medievalfourway](https://user-images.githubusercontent.com/98173710/162551937-d83cb264-22c4-49f8-aae2-50fd4798d5a7.png)

### Bosses
![cube](https://user-images.githubusercontent.com/98173710/162552210-e00443b1-6e8f-4685-9ad3-e99ede1b4c99.png)
![cubeslide](https://user-images.githubusercontent.com/98173710/162808965-d15cf63f-68dc-4405-a061-2eacfd524c40.gif)
![cubeexpand](https://user-images.githubusercontent.com/98173710/162808969-b2194810-abb4-4db8-9be5-71244256fdbc.gif)
![cubeslam](https://user-images.githubusercontent.com/98173710/162808973-badd43ea-f210-4ee3-a482-62221b1d1048.gif)
![pyramidboss](https://user-images.githubusercontent.com/98173710/162552215-d450a74e-e0ba-4722-bdad-fe27e324413f.png)
![pyramidfloat](https://user-images.githubusercontent.com/98173710/162809035-f0bd9f24-62be-461a-931d-f5c4404f9bbb.gif)
![pyramidspike](https://user-images.githubusercontent.com/98173710/162809037-60dd8c23-1147-45e9-9a4b-f005bc92a9f0.gif)
![pyramindbounce](https://user-images.githubusercontent.com/98173710/162809038-d48d4f8c-9b04-4993-9f34-0feb5686eb4f.gif)
![dodeca](https://user-images.githubusercontent.com/98173710/162552213-391b992f-c979-4d90-b8a2-e1b8d5b09122.png)
![dodecabig](https://user-images.githubusercontent.com/98173710/162808858-1c346f08-751c-4617-99d7-8a2fc5a209b2.gif)
![dodecadown](https://user-images.githubusercontent.com/98173710/162808862-478168dc-e8db-41d6-8928-f290c6c8270c.gif)
![dodecaspin](https://user-images.githubusercontent.com/98173710/162808864-3b362a06-0e09-4879-b723-9b60ac53abcf.gif)
![evil](https://user-images.githubusercontent.com/98173710/162552232-c2ff2fd7-ebab-4cc8-a639-43ae87d2656c.png)



### Enemies
![square](https://user-images.githubusercontent.com/98173710/162551971-1c7f253e-ad29-4338-a473-95da427dc0c7.png)
![triangle](https://user-images.githubusercontent.com/98173710/162551974-7f900bce-9d1a-4108-872d-7da0e15c486d.png)
![hexagon](https://user-images.githubusercontent.com/98173710/162551980-e9501454-a419-4601-81b5-da8d315e37b0.png)
![octagon](https://user-images.githubusercontent.com/98173710/162552207-c628afc0-aa44-4528-9f4d-ebea1d9ae17a.png)

## Death:
When the player reaches 0 Health, the will die and be sent back to the beginning of the game. If their current score is higher than the lowest score saved in the high scores, they will be prompted to enter their name to add their score to the high scores list, despite not having completed the game.

## Assets:
A large portion of the assets were designed by Ethan Collins. The full collection can be found below.
[Media File](https://github.com/bjucps209/spring22-team2/tree/main/Cutting%20Corners/src/media)

## Basic Controls:
* The ESC key will pause the game and exit the inventory if it is open.
* The I key will open up the player's inventory.
* The WASD keys will move that player in the up, left, down and right directions respectively.
* The Spacebar will use the currently equipped item. 
* Left clicking will cause the player to attack with the currently held weapon.
* Moving the mouse will cause the player to aim in the direction of the cursor.

## Point System:
Points are granted for defeating enemies and based on the time taken to finish each level.
Each different form of enemy will reward the player with a different number of points.
Square: 10pts
Triangle: 15pts
Hexagon: 20pts
Octagon: 30pts
Cube Boss: 100pts
Pyramid Boss: 150pts
Dodecahedron Boss: 200pts
Secret Boss: 500pts

An unseen timer will also be running as the player plays the game. The timer will start at 15 minutes and be reset at the start of each level. The player will earn 10 points for each minute left on the timer when they finish the current level, to a maximum of 100pts for finishing the level in 5 minutes or less.

## Experience
Experience is only granted for defeating enemies, and is awarded at 1/10th of the rate of points. (ie 1xp for square, 1.5xp for triangle, etc.) Once a player reaches 100xp they will gain a skill level, and their experience will be reset to zero. Skill points may be spent to unlock a new skill. The current unlockable skills would be:
* Dodging, which would allow the player to make a quick movement in one direction, while being immune to damage for a short time.
* Blocking, which would make the player immune to damage for a longer time than dodging, but would heavily slow their movement.
Other skills may be added at a later stage.

## Difficulty Levels:
Before the game starts the player may select a difficulty level from the options available in the settings menu of the title screen.
This will determine how much damage is done by each enemy as well as the speed and health of each enemy. The default difficulty is 'Normal'.
It will scale as follows:
* Easy - Enemy speed, strength and health is reduced by half.
* Normal - Enemy speed, strength and health is set to their respective standard rates.
* Hard - Enemy speed, strength and health is increased by 50%.

## Cheat Mode:
Cheat mode may be activated in the settings menu of the title screen, by checking the box labeled 'Cheat Mode'
When the cheat mode is active, the player will not take any damage.

## Level Design:
The Level Designer will allow the user to create their own custom set of levels, segment by segment. The GUI will use a series of buttons alongside a visual representation of the current segment. Each of the buttons will add an enemy, an obstacle, a boss or the starting point of the level to the screen, at which point their position can be changed by clicking and dragging them on the segment representation. They may also be deleted by selecting them (through clicking the object to be deleted) and pressing the delete button. There will also be a button in each cardinal direction to allow the user to edit other segments of the level. Once at least one full level has been created by the user (It must include at least 1 segment, and exactly 1 boss), they will be able to play their levels by setting the Campaign option in Settings to 'User Levels' before starting the game. 

### Technical Aspects:
The game will function on Windows 10. When the game starts, a title screen will appear with options to access the Help, Settings and About screens. The title screen will also include a button to begin the game with the current settings.
