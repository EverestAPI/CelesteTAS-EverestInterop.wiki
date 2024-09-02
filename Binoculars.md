Binoculars are very complicated entities, and have a variety of tech ranging from decently useful to fairly obscure. This page serves both as documentation for how binoculars work, as well as for tricks with binoculars.

Binocular Documentation
-----
Because binoculars are complicated, it is warranted to fully document what happens during each step of a binocular usage.

Here is a step by step list of all the things that happen in one bino usage:

**Bino Enter:**
- Madeline Interacts with the binoculars
- Lookout.Interacting is set to true
- Sandwich lava is disabled
- Madeline drops any holdable she is currently holding
- Madeline's state is set to dummy

**Bino Walk**
- DummyWalkToExact() is called, points Madeline to walk toward the center of the binoculars
	- Checks to see if Madeline is already aligned with the binos, if not, walk until Madeline is aligned with the center of the binos
	- DummyWalkToExact() can also be cancelled if Madeline collides with a wall or becomes airborne
	- Returns when DummyWalkToExact() is either completed or cancelled
- If Madeline is >4 pixels away from the center of the binoculars or airborne when DummyWalkToExact() returns, player state is set to normal. Interacting is left as true when this happens, otherwise execution continues.

**Using Bino**
- Play lookout sound and wait for 12 frames
- Madeline is made invisible and replaced with a sprite on the binos
- Modifies HUD to include the binocular display
- Position where the camera is on the frame Madeline enters is stored
- Code for moving around in binoculars loops until Jump, Dash, Confirm, or Cancel is pressed, or if interacting is set to false. Note that grab and demo buttons do not exit binos.
- Angle from player is stored, then used to animate Madeline and play the squeak sound effect
- rest of the code is used for moving camera in both regular and noded cameras

**Exiting Bino**
- Madeline is made visible again
- Bino HUD is removed
- If distance between where the camera was on the frame Madeline entered and the frame Madeline exits is greater than 600 pixels away, screen will do a fade and Madeline will not regain control
- Lookout.Interacting is set to false
- Madeline's state is set to normal

**On Death**
- If Madeline dies during interaction, StopInteracting() is ran during death and Lookout.Interacting is set to false

**On Screen Transition**
- When a bino is removed from the level on screen transition, it does a check to see if Lookout.Interacting is true. If so, Madeline's state is set to normal.


Binocular Tech
------
**Bino Interaction Storage**

As mentioned above, when the walk Madeline does to the center of binos is cancelled, Lookout.Interacting is not reset. When Madeline screen transitions, if Lookout.Interacting is true, then Madeline's state is set to normal. This means that when cancelling the bino walk, the next time Madeline screen transitions her state will be set to normal, regardless of what it was before.

Most commonly, this is used to cancel the long landing animation from entering a screen after a badeline throw, and to keep speed from grounded ultras by cancelling the dash state. The most common way to cancel the bino walk state is to become airborne after interacting with the binoculars. This can either be done by being the pixel above the ground while moving up and interacting with the binos before moving upwards a pixel, or by interacting and then jumping on the next frame. 

**Bino Control Storage**

When Madeline enters binoculars, her state is set to dummy, which means that she can no longer move. If it is possible to have Madeline's state be changed after entering binoculars, then Madeline will be able to move around while still using binoculars. The primary advantage of this is that Madeline will be able to move obstacles off screen, which can unload them and allow for more direct paths to be taken.

Because Madeline is still using the binoculars as she is moving, pressing Jump, Dash, Confirm, or Cancel will immediately exit the binos. To prevent this, pause buffering the input is needed. For an example of how to do this, see below:

```
#Pause to get a jump press without exiting the bino
1,S,N
9,O
10,R,J,G
```

When moving around, the camera will also move around because the arrow keys are used for both actions. This can be avoided with the use of dash only and movement only key binds. Below is an example of using dash/movement only keybinds to manipulate the camera:

```
#Move madeline right and the camera left
100,AL,MR
```

When madeline exits binoculars, her state is set back to normal. This means that the end of bino control storage can be used to cancel states. Below is an example of cancelling an upright dash using the end of bino control storage:

```
#Cancels the upright dash on the last frame of upright
1,R,O
8,R
15,R,U,X
```

**Bino Clips and Bino Extensions**

Bino Clipping is done by entering binoculars and moving the camera far away, before exiting the binoculars. This allows the player a few frames where obstacles are completely off screen, which causes them to deload. An example of what a bino clip could look like is given below:

```
#Move the camera upwards, then exit the binoculars
1,N
190,U
#Exit with the jump button
1,J
19,

#Movement
```

The game will store where the camera is on the frame binos are entered. This point becomes the center of a 600 pixel radius inside of which exiting the binos will allow Madeline to move around normally. Outside of this radius, when exiting the binos the screen will fade out, and Madeline will not be able to move. This can be circumvented by exiting and quickly re-entering the binoculars, which allows for recentering the radius much further away from the binoculars than would normally be possible. This is called Bino Extending, and has occasional use in various challenge runs. Below is some example inputs for what that may look like.

```
#Enter binos
1,N
192,U
1,J
#Exiting binos
23

#Re-enter binos
1,N
192,U
1,J
#Exiting binos
23

#Re-enter binos
1,N
192,U
1,J
#Exiting binos
19

#Movement
```

Note that the individual timings for each bino extension can vary based on a number of factors, so each up press may not be optimal in the above inputs in your particular use case. Bino Extensions also have diminishing returns, due to the fact that the camera returns faster when it is further away.

**Bino State Cancelling**

When Madeline exits binoculars, either through cancelling the bino walk (i.e. the walk Madeline does towards the center of the binoculars), or by exiting regularly, her state is set to normal regardless of what it was before. This means that almost any tech involving cancelling states can be utilized with an adequate bino setup. 

