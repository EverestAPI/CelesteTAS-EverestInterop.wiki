Climbjumps are pillars of covering vertical distances in Celeste, and they consist of jumping with the grab button while you are close to a wall or grabbing said wall. 
### Climbing
Madeline starts with 110 stamina, and each climbjump decreases stamina by 27.5, so you will only be able to do 4 climbjumps, unless you manage to refill your stamina with, for example, a dash refill. Since jumping lasts for 12 frames before losing speed, the most optimal way of climbing is:
```
12,J,G
12,K,G
12,J,G
12,K,G
```
Nonetheless, this won't be useful in cases where you need to cover large distances, or at times when you need to preserve stamina, so there's another very effective way of climbing called half-stamina climbs, which works by doing a wallboost and then doing a cornerboost towards the wall. You will cover the same distance as two climbjumps with only 27.5 stamina (both techs will be explained later). The inputs for this half-stamina climb are this (assuming the wall is at your right):
```
1,J,G
3,R,J
5,J
1,R,J
1,L,J
1,R,J
13,R,K,G
```
### Properties
All actions that involve jumping and a wall can be done when there's a gap of 2 pixels or less between you and the wall. You can see if you are in the range of the wall by checking if `Wall-L/R` appears next to the `Stamina` counter in Studio's Info HUD. 

It should be noted that the game will prioritize grabbing the wall instead of doing a climbjump, which is slower, but there are a lot of things you can do to avoid grabbing:

* When you have a vertical speed lower than 0 (upwards), you can do any type of climbjump at any distance between that 2px gap, but if your vertical speed is equal to or higher than 0 (falling), you need to be exactly 2 pixels away to perform it. This is the most common way of performing them.

* Being crouched, having speed away from the wall, having less than 20 stamina, and most states Madeline is in (except StNormal, StRedDash, StStarFly, StSwim, StHitSquash andStDreamDash) also make it impossible for her to grab the wall, so you can climbjump without any need to manipulate your position.

To summarize, these are some general properties that you need to do climbjumps successfully:
* Being in the 2-pixel gap from the wall
* Having more than 0 stamina
* Not having `Coyote`
* Not being able to grab the wall, which can be accomplished in any of a few different ways:
  * Having upwards speed
  * Being crouched
  * Being exactly 2 pixels away from the wall
  * Having horizontal speed away from the wall
  * Having less than 20 stamina
  * Being in a state that doesn't allow grabbing, such as `StDash`.


### Cornerboosts (CB)
Doing a forward climbjump (L/R,J,G) before hitting the wall (aka not having `Retained` speed) will give you a horizontal speed boost of 40, which is called cornerboost. You will preserve your speed if you manage to go over the wall before the `Retained` timer runs out (within 4 frames). CBs are one of the main ways of gaining speed past the limits most dash techs impose, such as hyper dashes; and they are a staple of dashless maps, such as Prologue, since in most cases you can't get past 130 speed, which is the one you get after you jump forward.


### Double Cornerboosts (DCB)
If your speed is below 144.33349609375, there's the possibility that after doing a cornerboost, you won't collide with the wall, so you can cornerboost again to get a total 80-speed boost. This tech gets harder the higher your speed is, so it will require you to manipulate your subpixel position. This tech is mostly used for dashless movement.


