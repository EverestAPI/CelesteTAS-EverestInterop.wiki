# General Information

Madeline can pick up a Holdable if:
- Her hitbox overlaps the holdable's pink hitbox (Theo has a higher depth than Madeline, so he moves before the hitbox overlap is checked)
- She is not tired (flashing red, which occurs when stamina < 20)
- She is in [StNormal](Player-States#stnormal-0), [StLaunch](Player-States#stlaunch-7) or [StDash](Player-States#stdash-2)
- Pickups from StNormal and StLaunch require Madeline to not be crouched, but from StDash allows being crouched if Madeline is able to uncrouch

Picking up a Holdable uncrouches Madeline, sets her `minHoldTimer` to 21 frames, and sets her state to [StPickup](Player-States#stpickup-8). This state stores Madeline's jump timer and previous speed, temporarily sets her speed to 0, and plays the pickup animation, which lasts for 12 frames. On the 13th frame, if Madeline is still in StPickup (which she [might not be](#canceling-the-pickup-animation)), the state then:
- restores Madeline's jump timer and speed
- sets Madeline's vertical speed to a maximum of 0
- sets Madeline's state to StNormal -- this happens after input checking, so Madeline won't be able to perform any actions until the next frame

Once Madeline's `minHoldTimer` reaches 0 (21 frames after pickup), releasing grab will make Madeline release the holdable as follows:
- if down is held on the same frame, Madeline will drop the holdable. This does not affect Madeline's speed and gives the holdable 0 speed on both axes. Gravity will then take affect, causing the holdable to fall straight down.
- if down is not held, Madeline will throw the holdable to the side she is facing. This gives Madeline 80 speed away from that side and gives the holdable 6 frames of `noGravityTimer` (which functions like Madeline's `varJumpTimer`) and a [release force](#release-force) of -0.4 vertically and 1 towards the side to which it was thrown.

Throwing or dropping a holdable also sets its `cannotHoldTimer` to its [`cannotHoldDelay`](#regrab-cooldown). Having a positive `cannotHoldTimer` prevents Madeline from picking up that holdable, but she can still pick up any other holdable whose timer has expired.

## Light vs Heavy

Vanilla Celeste only has two types of holdables, jellyfish and Theo. Modded holdables have typically chosen one of these types and copied most of its behavior, which has resulted in the two main categories of holdables, "light" and "heavy".

For all characteristics truly inherent to one of these categories, vanilla and modded holdables use the fields `Holdable.SlowFall` and `Holdable.SlowRun` to choose a set of characteristics. While the presence of two boolean fields implies four possible categories, the only two categories in widespread use are defined as follows:

Category | [SlowFall](#slowfall) | [SlowRun](#slowrun)
--- | :---: | :---:
Light (jellyfish) | true | false
Heavy (Theo) | false | true

In addition, these are instance fields, not static fields, so holdables of the same type can theoretically have different values for these fields, but this never occurs in vanilla.

### SlowFall

The behavior in this section only occurs if the related holdable's `SlowFall` is true.

While Madeline is carrying the holdable, the friction and acceleration applied to her are halved, and while airborne, her horizontal speed soft cap is increased to 108.

If Madeline walljumps while carrying the holdable, regardless of her input was neutral, she is given `forceMoveX` away from the wall for 16 frames.

Each frame, Madeline's `maxFall` approaches:

Wind \ Vertical Input | Neutral | Down | Up
--- | :---: | :---: | :---:
No upwards wind | 40 | 120 | 24
Upwards wind | 0 | 120 | -32

The above effect considers wind to be upwards if its vertical component is less than 0, no matter how small.

On the 13th frame of the pickup animation, if Madeline's `gliderBoostTimer` is positive, a "jelly bump" will be triggered, which sets Madeline's vertical speed to -240 \* the absolute value of `gliderBoostDir`'s Y component. In the absence of a jelly bump, if Madeline has upwards speed, her vertical speed is set to -105. Both of these options let Madeline keep her vertical speed from before the pickup if it was faster than those values.

### SlowRun

While Madeline is carrying a holdable whose `SlowRun` is true, her horizontal speed soft cap is reduced to 70. This is the only effect of this field.

## Class-Specific Behavior

The two vanilla holdable types have many characteristics related directly to their class, rather than to the "category" imposed by `Holdable.SlowFall`. This section aims to cover characteristics that are commonly attributed to "light" or "heavy" holdables despite their independence from that field.

<a name="regrab-cooldown"></a>
The classes' constructors set their `Hold.cannotHoldDelay` to 6 frames for Theo and 18 frames for jellyfish.

`TheoCrystal.Update` causes Theo to open Theo gates, kill Madeline when he dies, prevent screen transitions while leaving him behind, approach 200 vertical speed, and have horizontal friction of 5.833 speed/frame (halved while moving upwards) and vertical friction of 13.333 speed/frame (halved while vertical speed is between -30 and 30). Theo has additional event methods used to bounce from spinners and interact with seekers.

`Glider.Update` causes jellyfish to be destroyed by seeker barriers, be affected by wind, approach vertical speeds of 30 without upwards wind and 0 with upwards wind, and have horizontal friction of 0.666 speed/frame and vertical friction of 3.333 speed/frame (halved while vertical speed is between -30 and 30).

<a name="release-force"></a>
When thrown, each holdable calculates its speed by multiplying its release force by a specific number. Despite the factor for Theo being twice that for jellyfish, the arcs are similar since jellyfish experience much less friction.
Type | Factor | Resulting Speed
--- | :---: | :---:
Theo | 200 | 200, -80
Jellyfish | 100 | 100, -40

# Backboost
Throwing a holdable gives Madeline 80 horizontal speed away from where she threw it. The term "backboost" usually refers to intentionally turning around to throw a jellyfish in the direction opposite Madeline's current speed, to get the speed from throwing added rather than subtracted.

https://github.com/user-attachments/assets/65a9334f-a306-41c4-8a40-f87b917104d6

```
11,R,G  
 1,L  
19,R,D,X
```


# Ultra Cancels
Picking up a Holdable will cancel a dash. It is common to perform a short [grounded Ultra](Ultras#grounded-ultras) into a Holdable to get a 1.2x speedboost, then pick up the holdable to cancel StDash. Cancelling the state is desirable because the dash naturally ending would reset Madeline's horizontal speed to 160.

https://github.com/user-attachments/assets/4d5790c9-fee7-4389-9255-df2074364187


```
15,R,D,X
 1,R,J
 5,R,D,X
13,R,G
12,R,J,G
```

# Crouching
If Madeline is holding down while touching the ground, she will crouch, which drops the holdable she was carrying. Crouchjumps also drop the holdable.

If the holdable's `SlowFall` is true, holding down while picking up the holdable as Madeline is grounded or while carrying it as Madeline is airborne will set a `holdCannotDuck` flag which prevents initiating a crouch, but touching the ground while not holding down removes the flag. If `holdCannotDuck` is false, it's still possible to fastfall on the ground with a jellyfish by holding an angle of 120° or 240°, since jellyfish use a different threshold for fastfalling than Madeline does for crouching.

# Canceling the Pickup Animation
There are certain things that can happen during the pickup animation.
One of those are springs. Being crouched underneath a spring and picking up a holdable uncrouches Madeline, hitting the spring on the first frame of the animation. This puts Madeline into StNormal and still picks up the holdable. This can also happen if the spring moves into Madeline during the pickup. 

https://github.com/user-attachments/assets/2d48bfc0-46fb-4130-9551-fd44450a4f39



# Climbing with Holdables
Since Madeline can not usually climbjump or dash with Theo or Jellies during long climbs, she must drop or throw them away to climb up big vertical sections.
```
 basic       high stamina cost
-------------------------------
26,J,G           1,D,J
 1,D,J           4,K,G
26,K,G   or      1,J,G
 1,D,K          24,J,G
...             ...         
```
are both very common. "Optimal" climbs depend on the situation a lot. Turning the high stamina cost into a [half stamina climb](Climbjumps---Variations#half-stamina-climb-hsc), for example, also works quite well. 

# Carrying large amounts of speed
With large amounts of speed, Madeline starts moving faster than she can throw objects, and because you can neither dash nor climbjump/[cornerboost](Climbjumps---Variations#cornerboost-cb), your movement is usually limited to regular jumping and releasing the holdable.

Carrying speed past obstacles involves throwing the holdable forward and then dashing and/or climbjumping to pick it back up. Timing can vary quite a bit and depend on the situation.

https://github.com/user-attachments/assets/642112eb-649e-469a-b937-c233dbd5b6e6




# Low-Subpixel Hyper
If Madelines y-subpixel is in the lowest 1/8, she can hyper and stay on the ground-pixel. This is important because it means you can pick up a holdable and regain your dash, along with gaining coyote time allowing for another jump.  

https://github.com/user-attachments/assets/a868a9b8-ff88-467a-95a5-0ec6d05d1539



# Jump Timer Abuse
Holding Jump during the pickup animation will make Madeline have 105 speed upwards, as if she were performing a jump. However, she keeps her coyote frames.

## Double Jumps
This means that it is possible to jump in the air.
Usually a max-height jump is not high enough to get an ultra. Double Jumps and screen transitions can fix this problem.  
  

https://github.com/user-attachments/assets/43ccb231-b883-4959-99ed-1288e0806f2f


By doing a crouchjump using jump timer abuse and then doing a full-height jump, ultra and grounded ultra against the screen transition will result in a lot of speed when Theo is picked up again.
```
13,R,J,G
 4,R,D,J
12,R,K
15,R,D,X
 1,R,J
 5,R,D,X
13,R,G
```

# Dreamblocks
## Dream Smuggles
Since DashAttack lasts for 21f and the pickup animation is 13f long. This means that after a 5 frame long dash, there are 3 frames where you have DashAttack after picking up a Holdable. (2f for a 6f long dash and 1f for a 7f long dash)
This means it is possible to take Holdables through Dreamblocks.  
However smuggling holdables downwards is much harder, because grabbing a throwable resets downwards speed to 0 and being directly above a solid sets gravity to 0 (which does not leave enough time to accelerate and collide with it normally). The easier way is with [Hands-free holding](https://github.com/EverestAPI/CelesteTAS-EverestInterop/wiki/Holdable-Movement/5e50b6b922ee86a13b5dbcbb649df5339b65c098#hands-free-holding), allowing you to dash whilst holding the throwable. It is also possible if a top corner is exposed, by grabbing the throwable off the edge, gaining some downwards speed then moving onto the block to collide with it. 

## THEO Hyper (Theo Dream Hyper)
When smuggling a Holdable through a dreamblock, you can dreamgrab while carrying a holdable and dash and demohyper while not letting go of Theo or any other holdable.  

https://github.com/user-attachments/assets/b0143569-8f18-4a03-a22d-c0b5837d94a7

  

# Hands-free Holding
If Madeline manages to enter a state that doesn't normally permit carrying while still carrying a holdable (such as [stlaunch](Player-States#stlaunch-7) from a pufferfish, [stdreamdash](Player-States#stdreamdash-9) from a dreamblock, or [ststarfly](Player-States#ststarfly-19) from a feather) then the holdable doesn't restrict her actions.
She might be able to perform actions like dashing, climbjumping and grabbing onto walls without dropping the holdable.
Note that depending on exact case these actions might not be possible, you still need to be able to do the base action e.g. climbjumps aren't possible in stLaunch, and inputting grab will cause you to grab the throwable since that is possible from stLaunch.