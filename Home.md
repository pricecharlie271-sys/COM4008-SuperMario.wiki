Welcome to the COM4008-SuperMario wiki! Here you can find all the information on how I assembled my version of Super Mario, coded in Java. I had only ever really explored Python's codebase before working on this, although having built a few things in Java's environment already, I wanted to challenge myself and see if I could go above and beyond in building something I was happy with.

How to Run

Open the project folder in Greenfoot, compile it and press Run.

Requirements

Implement the tilemap of a single level as an array of objects. You should be able to load in the complete tilemap at the start of the game and then move the camera view to show upcoming parts of the level as Mario moves left and right.

Implement Mario's movement (left, right, and jump physics), as well as collision detection between Mario and all other tile objects – the ground tiles, blocks he has to jump over, powerups he collects etc.

Implement a final boss type character (e.g. Bowser) which moves in selective patterns, fires fireballs at Mario, and has animation and sound effects

Movement

Mario is controlled using the left and right arrow keys, and the up arrow to jump. As he moves, the screen pans left or right depending on whether he is going forwards or backwards, and it stops at the start and end of the level. Mario can jump onto platforms and ledges, and has to jump over gaps in the floor to get through the level.

Level

The whole level is loaded at the start as a map of characters, which gets turned into an array of tile objects. This makes it easy to change the level by editing the map. I spent a week trying to figure out how to design a basic level, and this was the one roadblock that really made me consider restarting the game and going for a Python-based game instead. I did have to turn to AI for assistance. It didn't write the full level, but assisted me and pointed me in the right direction. In the end I went for a basic short level, as I was rapidly running out of time and still had things that I needed to implement. I do feel like it's challenging, as I added multiple challenges that you have to overcome in order to complete the level, including gaps, platforms, a staircase and enemies. The level ends with a flag. Touch it and the game shows "LEVEL COMPLETE!".

Collision Detection

This was extremely interesting to learn how to code. Simply put, it assumes most of the blocks inside the level are solid, but will always check anyway. Sideways and up/down movement are checked separately, so Mario can land on top of a block, bump his head underneath one, or be stopped by a wall. In future I could add exceptions to the code to make some blocks breakable and others solid, for example question mark blocks. It also detects when Mario leaves the map by falling down a gap. If this happens, it will return him to his starting position. In the future it could also be interesting to add a checkpoint, so that if Mario were to perish, it would teleport him there.

Coins

Coins are placed around the level on platforms and over gaps. Mario collects them by touching them, and a counter in the top left shows how many he has.

Enemies

Instead of going for a basic "get to the end of the level and fight Bowser", I wanted to make a different style of level, where Mario has to fight Goombas to get to the end. Of course it would be considerably more challenging if the level was longer, but I did the best I could. The Goombas walk back and forth and turn around at walls and ledges. They also use the collision detection: hit a Goomba on the head by jumping on it and it will disappear, but walk into it or do anything else and Mario will be reset to the spawn.

Issues

Outside of mistakes I made in my coding, there weren't many bugs I found in the development process. A few that I did fix were Mario floating slightly above the ground because the floor height was wrong, images failing to load because one of the files was in the wrong format, and coins that couldn't be collected because part of the code had gone missing. I also lost a load of progress when a failed Windows 11 update forced my laptop into a backup, which lost me a lot of development time. I had originally had a longer level, a starting screen, etc. It completely destroyed my motivation and took up a massive chunk of my progress, so I have had to cut some corners and simplify my game much more. I did try to restore my GitHub page, but it said that my folder couldn't be located, and when relocating the folder in GitHub, I lost a whole load of progress. That was my mistake, and I will look to keep backups in the future.

Credits/References

https://www.spriters-resource.com - Floor, Blocks, Coins and Goombas

AI - Guidance on the Python Code Base, Assisted on Level Building

Java Reading List - https://www.geeksforgeeks.org/java/java/