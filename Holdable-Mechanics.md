# Holdable Movement

## General Information

Madeline can pick up a Holdable if:
- Their hitboxes overlap
- She is not out of stamina
- She is in StNormal, StLaunch or StDash
- She is not crouching  
(if she is in StDash, she must be able to uncrouch)

Picking up a Holdable uncrouches Madeline, stops her movement for 12f, and it plays the Pickup Animation. On the 13th frame, you regain your horizontal speed, and jumps continue.

After 21f of carrying, releasing grab will make Madeline throw the Holdable to her right or to her left, getting 80 horizontal speed in the opposite direction.
If she holds down, she will drop the holdable not change speed. The holdable will not have any horizontal speed.

After that, there is a cooldown of
- 6 frames for Theo  
- 18 frames for a Jelly

where Madeline can not pick them up again

Holdables also affect Madeline's speed soft cap
When holding a heavy holdable (like Theo), it is 70
When holding a light holdable (like Jellies), it is 108

Jellies also halve horizontal and vertical acceleration.  

When holding a jelly, maxFall also approaches
- 24 when holding up
- 40 when holding neither up nor down
- 120 when holding down

## Throwing a Holdable (Backboost)
Throwing a holdable will give 80 speed.

https://github.com/user-attachments/assets/65a9334f-a306-41c4-8a40-f87b917104d6

```
11,R,G  
 1,L  
19,R,D,X
```


## Ultra Cancels
Picking up a Holdable will cancel a dash. This means that it is common to perform a short grounded Ultra into a Holdable to get a 1.2x speedboost and then jump to keep that speed. Thus picking up a holdable will allow you to keep the speed of a grounded ultra

https://github.com/user-attachments/assets/4d5790c9-fee7-4389-9255-df2074364187


```
15,R,D,X
 1,R,J
 5,R,D,X
13,R,G
12,R,J,G
```

## Crouch jumps
If madeline crouchjumps, she will drop a holdable regardless of when she picked up that holdable.
The cooldown for picking up these holdables is still 6 or 18 frames depending on the holdable.

## Canceling the Pickup Animation
There are certain things that can happen during the pickup animation.
One of those are springs. Being crouched underneath a spring and picking up a holdable uncrouches Madeline, hitting the Spring on the first frame of the animation. This puts Madeline into StNormal and still picks up the holdable.  

https://github.com/user-attachments/assets/2d48bfc0-46fb-4130-9551-fd44450a4f39



## Climbing with Holdables
Since Madeline can not usually climbjump or dash with Theo or Jellies during long climbs, she must drop or throw them away to climb up big vertical sections.
```
 basic       high stamina cost
-------------------------------
26,J,G           1,D,J
 1,D,J           4,K,G
26,K,G   or     21,J,G
 1,D,K          ...
...             
```
are both very common. "Optimal" climbs depend on the situation a lot.

## Carrying large amounts of speed
With large amounts of speed, Madeline starts moving faster than she can throw objects, and because you can neither dash nor climbjump/cornerboost, your movement is usually limited to regular jumping and releasing the holdable.

Carrying speed past obstacles involves throwing the holdable forward and then dashing and/or climbjumping to pick it back up. Timing can vary quite a bit and depend on the situation.

https://github.com/user-attachments/assets/642112eb-649e-469a-b937-c233dbd5b6e6




## Low-Subpixel Hyper
If Madelines y-subpixel is in the lowest 1/8, she can hyper and stay on the ground-pixel. This is important because it means you can pick up a holdable and regain your dash.  

https://github.com/user-attachments/assets/a868a9b8-ff88-467a-95a5-0ec6d05d1539



## Jump Timer Abuse
Holding Jump during the pickup animation will make Madeline have 105 speed upwards, as if she were performing a jump. However, she keeps her coyote frames.

### Double Jumps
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

## Dreamblocks
### Dream Smuggles
Since DashAttack lasts for 21f and the pickup animation is 13f long. This means that after a 5 frame long dash, there are 3 frames where you have DashAttack after picking up a Holdable. (2f for a 6f long dash and 1f for a 7f long dash)
This means it is possible to take Holdables through Dreamblocks.  
However smuggling holdables downwards is not possible, if madeline is not [Freehand Carrying](#freehand-carrying).

### THEO Hyper (Theo Dream Hyper)
When smuggling a Holdable through a dreamblock, you can dreamgrab while carrying a holdable and dash and demohyper while not letting go of Theo or any other holdable.  

https://github.com/user-attachments/assets/b0143569-8f18-4a03-a22d-c0b5837d94a7

  

## Hands-free Holding
If Madeline manages to enter a state that doesn't normally permit carrying while still carrying a holdable (such as stlaunch from a pufferfish, stdreamdash from a dreamblock, or ststarfly from a feather) then the holdable doesn't restrict her actions.
She might be able to perform actions like dashing, climbjumping and grabbing onto walls without dropping the holdable.
Note that depending on exact case these actions might not be possible, you still need to be able to do the base action e.g. climbjumps aren't possible in stLaunch, and inputting grab will cause you to grab the throwable since that is possible from stLaunch.