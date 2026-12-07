Welcome to the COM4008-SuperMario wiki! Here you can find all the information on how I assembled my version of Super Mario coded in Java. I had only ever really explored Python's codebase before working on this, although having built a few things in Java's enviroment already, I wanted to try and challenge myself and see if I could go above and beyond in building something I was happy with.

**Requriments**

• Implement the tilemap of a single level as an array of objects. You should be able to
load in the complete tilemap at the start of the game and then move the camera view to show
upcoming parts of the level as Mario moves left and right.

• Implement Mario’s movement (left, right, and jump physics), as well as collision
detection between Mario and all other tile objects – the ground tiles, blocks he has to jump over,
powerups he collects etc.

• Implement a final boss type character (e.g. Bowser) which moves in selective
patterns, fires fireballs at Mario, and has animation and sound effects

**Movement**

To control Mario is fairly simple, he is controlled using the arrow keys and space bar, as he moves the screen pans left or right depending on if he is going foward or backwards. Mario can also jump on blocks and destory blocks.

**Level**

I had spent a week trying to figure out how to design a basic level and this is the one roadblock that really made me consider restarting the game and going for a phyton based game instead, I did have to turn to AI for assistance, It didnt write the full level, but assisted me and pointed me in the right direction, In the end I went for a basic short level, as I was rapidly running out of time and still had stuff that I needed to implement, I do feel like its challenging, as I added multiple challanges that you have to overcome in order to complete the level.