Welcome to the PlagueExodus wiki!

# Developers Update:
### 20 September
* Finished states
* Finalized character sprites [http://gaurav.munjal.us/Universal-LPC-Spritesheet-Character-Generator/](http://gaurav.munjal.us/Universal-LPC-Spritesheet-Character-Generator/)

### 21 September
* Recreated Github repository due to gh-pages complications

### 25 September
* Add tilemap this map is not done yet, I just wanted to test with our
game
* Add background with parallax effect
* Add testing charecter (only for testing), I just wanted to test the
map
* Declare 'playLevel' globol variable to keep track of level and use it
to generate different map
* Our game is now responsive to every screen
* Some bugs are fixed

###28 September
* Transformed all sprite sheets to atlas form with .json file included
* Added player animations for initial position, walking left & right
* Reads last direction facing before idling left or right

### 30 September
* Added attack animations for left & right positions
* Adjusted gravity from 500 to 700 and jump height from -350 to -300
* Modified control keys:<br>
     attack is now "1" (previously left mouse click)<br>
     jump is now "SPACEBAR" (previously up arrow key)

### 01 October
* Added attack animation for left & right position
* Attack animation now fully executes before idling
* Added playerDie() for when player goes out of bounds
* Added player respawn animation

### 04 October
* Added enemy01 atlas
* Added enemy01 AI
* enemy01 dies when player attacks within the distance of 100 units
* Player dies and respawns when touching enemy01
* Added bleed effect when enemy01 dies