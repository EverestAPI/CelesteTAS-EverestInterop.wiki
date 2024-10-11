Climbjumps are pillars of covering vertical distances in Celeste, and they consist of jumping as you are pressing grab while you are close to a wall or grabbing said wall. 
# Climbing
Madeline starts with 110 stamina, and each climbjump decreases stamina by 27.5, so you will only be able to do 4 climbjumps, unless you manage to refill your stamina with, for example, a dash refill. Since jumping lasts for 12 frames before losing speed, the fastest way of climbing is:
```
12,J,G
12,K,G
12,J,G
12,K,G
```

At maximum speed, this can gain 84 pixels of height at an average speed of -105, consuming about 1.31 stamina per pixel. Up to 8 frames can be added at the end of each climbjump to gain up to 22 pixels more height at increasingly lower average speed.

## Half-Stamina Climb (HSC)
If you need to cover large distances or preserve stamina, the most effective way of climbing (called a *half-stamina climb*) is to do a [wallboost](#Wallboost), regaining your stamina, and then do a [cornerboost](#cornerboost-cb) towards the wall. Assuming the wall is to Madeline's right, the inputs are:
```
1,J,G
3,R,J
# collide here -- the previous and next lines will often need frame counts adjusted
5,J
1,R,J
1,L,J
1,R,J
13,R,K,G
```

At maximum speed, this can gain 174 pixels of height at an average speed of about -103.85, consuming about 0.63 stamina per pixel. It's possible to add one frame before turning around in the wallboost, and up to 7 more frames after the cornerboost, to gain up to 22 pixels more height at increasingly lower average speed.

## Double Half Stamina Climb
A variant of the half stamina climb (known as the double half stamina climb) consists of doing two walljumps towards the wall instead of just one. This maintains the same average speed as repeating `12,J,G` while consuming about 8% less stamina per pixel. Inputs are: 
```
9,J,G
1,R,J
1,L,J
1,R,J
2,R,K,G
12,R,J,G
```

At maximum speed, this can gain 91 pixels of height at an average speed of -105, consuming about 1.21 stamina per pixel. It's possible to add one frame before turning around in the wallboost, and up to 8 more frames after the cornerboost, to gain up to 28 pixels more height at increasingly lower average speed.

## Staminaless Climb
If you want to climb without spending any stamina, the most common way is using neutrals. But if you can climbjump, the fastest way is:
```
11,J,G
1,L,J
1,K
24,R,K
```

Repeated neutrals gain 25.5 pixels of height per repetition at an average speed of -61.2.
Combined neutrals and wallboosts, as described above, gain 46.5 pixels of height per repetition at an average speed of about -75.405.

# Properties
All actions that involve jumping and a wall can be done when there's a gap of 2 pixels or less between you and the wall. You can see if you are in the range of the wall by checking if `Wall-L/R` appears next to the `Stamina` counter in Studio's Info HUD. Note that this gets extended by an extra 2 pixels while having dash attack after an updash (an extra 10 frames, allowing `20,U,X` `1,J,G`). This is meant for wallbounces, but a climbjump can still happen. Moreover, a climbjump, unlike wallkicks or wallbounces, allows you to stay crouched.

It should be noted that the game will prioritize grabbing the wall over doing a climbjump, which is slower, but there are a lot of things you can do to avoid grabbing:

* When you have a vertical speed lower than 0 (upwards), you can do any type of climbjump at any distance between that 2px gap, but if your vertical speed is equal to or higher than 0 (falling), you need to be exactly 2 pixels away to perform it. This is the most common way of performing them.

* Being crouched, having speed away from the wall, having less than 20 stamina, and most [states](Player-States) Madeline is in (except StNormal, StRedDash, StStarFly, StSwim, StHitSquash, and StDreamDash) also make it impossible for her to grab the wall, so you can climbjump without any need to manipulate your position.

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

# Variants:

## Cornerboost (CB)
Doing a forward climbjump (L/R,J,G) before colliding with the wall (i.e. while not having [retained speed](Retention-Tech#Retained-speed)) will give you a horizontal speed boost of 40, which is called cornerboost. This will result in colliding with the wall and getting retained speed, which will be restored if you go over the wall before the `Retained` timer runs out (within 4 frames). Climbjumps also cancel the speed reset that forward and up diagonal dashes give you. CBs are one of the main ways of gaining speed past the limits most dash techs impose, such as hyper dashes; and they are a staple of dashless maps, such as Prologue, since in most cases you can't get past 130 speed, which is the one you get after you jump forward.

```
10,R,Z
# hyper
1,R,J
9,R
# cornerboost
1,R,J,G
10,R
1,R,J
```

## Double Cornerboost (DCB)
If your speed is below 144.33349609375 (`speed` - `friction` + 40 < 180), there's the possibility that after doing a cornerboost, you won't collide with the wall, so you can cornerboost again to get a total 80-speed boost. This tech gets harder the higher your speed is because you need to be far enough left in the pixel that you don't collide with the wall after the first cornerboost, so it will require you to manipulate your subpixel position. This tech is mostly used for dashless movement.

```
1,R,J,G
1,R,K,G
10,R
1,R,K
```

## Reverse Cornerboost (RCB)
Doing a cornerboost while moving away from the wall will make you gain 40 speed towards it, but this still allows you to cancel dashes, so it can be useful to preserve speed after up-diagonal dashes, since otherwise, the dash would reset your speed at the end.
You can also turn around during the dash and then do a neutral climbjump. This won't lose any speed, but turning around during the next 11 frames will set your speed to 130 since it considers it to be a [wallboost](#Wallboost), so at high speed, this is worse than doing an RCB. If a ledge is coming up, however, doing the wallboost into the ledge after the retained can be a clever way of getting a neutral climbjump.

```
14,R,U,Z
1,L,K,G
40,R
```

## Wallboost 
Wallboosts (often called "woost", occasionally WB) consist of doing a climbjump without holding any direction (1,J,G), then turning around within 11 frames (the same length as the jump timer, though not tied to it). Madeline will get her X speed set to ±130 (specifically the direction away from the wall you climbjumped on) and gain 27.5 stamina. Wallboosts are handled early in the `Player.Update` code before the horizontal input direction is determined, and thus the speed gain is delayed by a frame. This tech allows for a lot of different movement options, including half-stamina climbs and stamina-less climbs, as well as:

### Overhangs
Wallboosts can keep Madeline crouched while moving away from a wall, mainly used for clearing ceilings without dashes (5 and 6 tile Overhangs).

### Cornerboost Wallboost
Wallboosts can slow Madeline down from high speeds in an instant, often done to use the speed for some distance and then canceling it. Some players call this a "cobwob".

### Grounded Wallboost
Doing a neutral climbjump, landing on a ledge, then turning around and jumping forward. This gives you around 165 X speed (`130 + 40 - ground friction`). This is mostly used for clearing big gaps in dashless maps (and can be further combined with a [delayed ultra](Ultras#Delayed-ultra) for even more dashless speed).

### Overclock
Wallboosts always give 27.5 stamina, even if the climbjump didn't use any stamina, which will put Madeline's stamina to 137.5. This can be achieved by being grounded while climbjumping or refilling your stamina in the middle of the jump before turning around. All of that extra stamina goes away as soon as you "refill" it, by being grounded again for example, since they set your stamina to 110.

### Wallboost CB/DCB
Doing a neutral climbjump and getting close to a wall facing the opposite direction, either by doing a neutral one frame before the climbjump or having speed before the climbjump, then turning around as you reach the wall allows you to do a CB that will have `130 - friction + 40` X speed; or a DCB with good subpixels that will have `130 - (friction + 40)*2`. Moreover, one way to ensure the right subpixels for a dcb is to collide with the wall and then move 4 frames away. This tech is only practical/doable in dashless maps with walls close to each other.

### Double Wallboosts
Doing a wallboost and then doing another one after facing the wall again is a good way of clearing a gap. It gets 0.48px less horizontal distance than doing a wallkick into a 2f wallboost, but it lets you stay crouched, which is useful when there are solids or hazards above. The optimal way of doing one is:
```
1,J,G
1,R,J
1,L,J
1,K,G
100,R,K
```
