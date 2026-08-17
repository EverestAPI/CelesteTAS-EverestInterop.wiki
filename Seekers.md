Seekers are the hostile creatures inside the mirror in Mirror Temple and its B-Side. This page documents their behavior and their various interactions with other entities.

# States

Like Madeline, each seeker has a [state machine](Player-States#statemachine-code-details) and various states, giving the seeker different behavior in different circumstances. Each seeker also has a number of mechanics that function partially or completely independently from the seeker's state machine, collected in the [Mechanics](#mechanics) section and referenced throughout the state descriptions below.

Each seeker's current state, by number, can be shown in the [Info HUD](Info-HUD) by adding to [Custom Info](Info-HUD#custom-info) the following: `SeekerStates: || {Seeker.State.State} ||`.  
[TAS Helper](https://gamebanana.com/tools/12383) has an option to display each seeker's current state, by name, directly under the seeker.  
Without these displays, it is often still feasible to deduce a seeker's current state while TASing with audio enabled, since state changes are often accompanied by unique sounds:
 - When a seeker spots Madeline, changing its state to [`StSpotted`](#stspotted-2). <!-- hey, guys! -->
 - When a seeker starts winding up a dash, changing its state to [`StAttack`](#stattack-3). <!-- jarona! -->
 - When a seeker starts bringing its dash to a halt, changing its state to [`StSkidding`](#stskidding-5).
 - When a seeker [slams into a wall](#wall-slam) or gets [stunned by a Theo crystal](#holdable-interactions), changing its state to [`StStunned`](#ststunned-4).
 - When Madeline [bops](#seeker-bop) a seeker's head, changing its state to [`StRegenerate`](#stregenerate-6). <!-- sustingus! (i really think this one should've been "i'm falling!"..) -->
 - When a seeker finishes regenerating and emits a shockwave, changing its state to [`StReturned`](#streturned-7). <!-- HERE I COME, SAN FRANDISCO! -->

<!-- TODO in state descriptions, look into timer-related OoO to be able to use clearer wording, e.g. "...a timer is set to # and started [immediately/the next frame]. [on the frame/the frame after] the timer elapses, ..." -->

## `StIdle` (0)

The state each seeker starts in, and the state it returns to just after losing sight of Madeline for too long, skidding to a halt after missing Madeline, recovering from being [stunned](#seeker-stun), or shortly after returning after Madeline [bops its head](#seeker-bop).

 - If the seeker has ever seen Madeline, once its center is less than 8 pixels away from its current [path destination](#targeting-and-pathing), if the seeker has any [patrol points](#patrol-points), a 1-frame-delayed timer is set to 0.3 (18f at 100% speed). After this timer elapses, the seeker's state changes to [`StPatrol`](#stpatrol-1).
 - Each frame:
   - If the seeker [can currently see Madeline](#targeting-and-pathing), the seeker's state changes to [`StSpotted`](#stspotted-2).  
     Otherwise...
   - A target for the seeker's speed is set as described below, and the seeker's current speed approaches that target speed by `200 * Engine.DeltaTime` (~3.333 at 100% speed).
     - If the seeker has ever seen Madeline and its center is more than 8 pixels (1 tile) away from the point 2 pixels above its current path destination, the target speed is set to:
       - Magnitude 50 times some multiplier: 1 if there is no Madeline in-scene (e.g. if she's dead), otherwise 1.5 if Madeline's center is 112 pixels (14 tiles) or less from the seeker's center, otherwise 3.
       - Direction from the seeker's center towards its current [target point](#targeting-and-pathing).
     - If the target speed is still zero on both axes (practically only if the seeker has never seen Madeline or it doesn't have any patrol points), the target speed is set to the [idle wobble speed](#idle-wobbling).

## `StPatrol` (1)

The state that a seeker that has seen Madeline enters when it can't find her from the last point it saw her at.

 - When this state is entered, a [patrol point](#patrol-points) is chosen and the seeker's current [path destination](#targeting-and-pathing) is set to it.
 - Once the seeker's center is less than 12 pixels away from its current path destination, a non-delayed timer is set to 0.4 (24f at 100% speed). When this timer elapses, another patrol point is chosen and the seeker's path destination is set to it.
 - Each frame:
   - If the seeker [can currently see Madeline](#targeting-and-pathing), the seeker's state changes to [`StSpotted`](#stspotted-2).  
   Otherwise...
   - A target for the seeker's speed is set as described below, and the seeker's current speed approaches that target speed by `600 * Engine.DeltaTime` (~10 at 100% speed).
     - Magnitude 25 times some multiplier: 1 if there is no Madeline in-scene (e.g. if she's dead), otherwise 1.5 if Madeline's center is 112 pixels (14 tiles) or less from the seeker's center, otherwise 3.
     - Direction from the seeker's center towards its current [target point](#targeting-and-pathing).

## `StSpotted` (2)

The state a seeker that's just seen Madeline is in, until it either starts a dash or loses sight of her for too long.

 - When this state is entered, a 1-frame-delayed timer is set to 0.2 (12f at 100% speed). After this timer elapses, on the first frame that all of the following conditions are met, the seeker's state changes to [`StAttack`](#stattack-3).
   - The seeker's center's Y-coordinate must be at most 24 pixels away from its current [path destination](#targeting-and-pathing)'s Y-coordinate.
   - The seeker's center's X-coordinate must be more than 16 pixels away from its current path destination's X-coordinate.
   - The direction from the seeker's center to its current path destination must be within 30° of horizontal.
   - The point 24 pixels in front of the seeker's center's X-coordinate must not be inside a solid.
 - Each frame, if the seeker [can currently see Madeline](#targeting-and-pathing), a non-delayed timer is reset to 0.6 (36f at 100% speed). Once this timer elapses, the seeker's state changes to [`StIdle`](#stidle-0).
 - Each frame, a target for the seeker's speed is set as described below, and the seeker's current speed approaches that target by `600 * Engine.DeltaTime` (~10 at 100% speed).
   - The target speed's magnitude is set to 60 times some multiplier: 1 if there is no Madeline in-scene (e.g. if she's dead), otherwise 1.5 if Madeline's center is 112 pixels (14 tiles) or less from the seeker's center, otherwise 3.
   - The target speed's direction is set from the seeker's center towards its current [target point](#targeting-and-pathing).
   - If the seeker's center is less than 50 pixels (6.25 tiles) from the point 2 pixels above its current path destination, and the seeker's center is at least 2 pixels above its current path destination's Y-coordinate:
     - The target speed's magnitude is set to 60.
     - If the seeker's center is more than 4 pixels above its current path destination's Y-coordinate, the target speed's direction is set to halfway between its current direction and straight up.
     - If the seeker's center is less than 36 pixels left or right of its current path destination's X-coordinate, if neither the seeker's center's X-coordinate nor its current path destination's X-coordinate would be inside solids if they both were moved 48 pixels horizontally away from the current path destination, 60 in that direction is added to the target speed's X component.

<!--
About angle checks:

Creating copies of two vectors, normalizing those copies, then calculating the copies' dot product, yields the product of the normalized copies' magnitudes (both 1) and the cosine of the angle between them.
Normalization: https://en.wikipedia.org/wiki/Unit_vector
Dot product and cosine: https://en.wikipedia.org/wiki/Dot_product#Geometric_definition

So, angle checks are done by comparing the value above, which is the cosine of an angle, with the cosine of the angle being checked against.
For example, cos(60°) = cos(pi/3) = 1/2, so the code compares the value above to 1/2. If the value is lower, the angle is greater than 60 degrees.
Calculating a cosine or arc cosine at runtime has a high performance cost, so Celeste uses this comparison method as a performance optimization.
-->

## `StAttack` (3)

The state a seeker is in while winding up a dash and while dashing towards Madeline.

 - When this state is entered, the seeker's speed is set to magnitude -60 and direction from the seeker's center towards its current [path destination](#targeting-and-pathing). The negative magnitude results in moving in the opposite of the given direction, i.e. away from the path destination.
 - Each frame, the seeker's [bop hitbox](#hitboxes) is altered as follows:
   - If the seeker is moving right, its bop hitbox's width is set to 16px (4px wider than usual) and X-offset is set to -10px (4px farther left than usual).
   - Otherwise, if the seeker is moving up, its bop hitbox's width is set to 16px (4px wider than usual) and X-offset is set to -6px (the usual value).
   - Otherwise, its bop hitbox's width is set to 12px (the usual value) and X-offset is set to -6px (the usual value).
 - After a 1-frame-delayed timer of 0.3 (18f at 100% speed) elapses, the seeker's speed is set to magnitude 180 and direction from the seeker's center towards a point 2 pixels above its current path destination.
 - Each frame afterwards, the following happens:
   - If the direction of the seeker's current speed is more than arccos(0.4) ≈ 66.42° away from the direction from the seeker's center towards its current path destination, the seeker's state changes to [`StSkidding`](#stskidding-5).  
     Otherwise...
   - The seeker's current speed's magnitude approaches 260 by `300 * Engine.DeltaTime` (~5 at 100% speed).
   - The seeker's current speed's direction approaches the direction from the seeker's center towards its current path destination by `0.61086524 * Engine.DeltaTime` (~0.58333° at 100% speed).

## `StStunned` (4)

> [!NOTE]
> Clarification for potentially confusing terms:  
> - What TASers typically refer to as "bopping", "bonking", or "bouncing on" a seeker, which is described in this page's [Seeker Bop](#seeker-bop) section, is also sometimes referred to as "stunning" a seeker, particularly by Celeste bingo players.  
>   What TASers typically refer to as a "stunned" seeker is something else entirely: a seeker whose current state is `StStunned` (described here), meaning Madeline can currently get a [seeker bump](#seeker-bump) from it.

The state a seeker is in momentarily after it [slams into a wall](#wall-slam) or a [holdable collides](#holdable-interactions) with it.

 - Each frame, the seeker's current speed approaches zero by `150 * Engine.DeltaTime` (~2.5 at 100% speed).
 - After a 1-frame-delayed timer of 0.8 (48f at 100% speed) elapses, the seeker's state changes to [`StIdle`](#stidle-0).

## `StSkidding` (5)

The state a seeker is in while it brings its dash to a stop, once it decides the dash is going to miss Madeline.

 - Each frame, the seeker's current speed approaches zero by `200 * Engine.DeltaTime` (~3.333 at 100% speed) until a 1-frame-delayed timer of 0.08 (5f at 100% speed) elapses, then `400 * Engine.DeltaTime` (~6.667 at 100% speed) afterwards.
 - Once the seeker's current speed's magnitude is less than 20, the seeker's state changes to [`StSpotted`](#stspotted-2) if it [can currently see Madeline](#targeting-and-pathing), and [`StIdle`](#stidle-0) otherwise.

## `StRegenerate` (6)

The state a seeker is in momentarily after Madeline [bops its head](#seeker-bop), until the shockwave signaling its return.

 - Each frame, the seeker's current speed's X component approaches zero by `150 * Engine.DeltaTime` (~2.5 at 100% speed), then the seeker's current speed's magnitude approaches zero by `150 * Engine.DeltaTime` (~2.5 at 100% speed).
 - After 4 frames and timers summing to 1.85 (111f at 100% speed) have elapsed, the seeker [emits a shockwave](#shockwave) and its state changes to [`StReturned`](#streturned-7).

## `StReturned` (7)

The state a seeker is in briefly, immediately after the shockwave when it returns after Madeline [bops its head](#seeker-bop).

 - After a 1-frame-delayed timer of 0.3 (18f at 100% speed) elapses, the seeker's state changes to [`StIdle`](#stidle-0).

# Mechanics

Each seeker has a number of mechanics that function partially or completely independently from the seeker's [state machine](#states).

## Hitboxes

Each seeker has three hitboxes: <!-- (simplification, see comment below) -->

 - The central, goldenrod "physics hitbox", 6px by 6px, is the hitbox that interacts with solid objects and seeker barriers.
   - When a seeker initiates any collision check involving solids, that check also considers seeker barriers as solid. So, seekers can collide with and [slam into](#wall-slam) seeker barriers, and [line of sight](#line-of-sight) checks are blocked by seeker barriers.
 - The lower, entity-colored "attack hitbox", 12px by 8px, is the hitbox that interacts with Madeline and Theo crystals. This hitbox is non-`Collidable` while the seeker is in [`StRegenerate`](#stregenerate-6).
   - When Madeline collides with this hitbox, she usually dies, but if the seeker is in [`StStunned`](#ststunned-4), the collision non-lethally knocks Madeline away instead, which is referred to as a [seeker bump](#seeker-bump).
   - When a Theo crystal collides with this hitbox in certain conditions, the seeker gets stunned.
 - The upper, pink "bop hitbox", usually 12px by 6px, is the hitbox where Madeline can [bop](#seeker-bop) the seeker. This hitbox is non-`Collidable` while the seeker is in [`StRegenerate`](#stregenerate-6).
   - While the seeker is in [`StAttack`](#stattack-3), this hitbox's position and dimensions change depending on which direction the seeker is moving in.

<!--
internally, there are more hitboxes:
- the attack hitbox is actually two colliders, the PlayerCollider and the HoldableCollider, it seems arbitrary whether to consider that as two hitboxes with identical position/dimensions or one hitbox that collides with two different types of entities
- wall slam block breaks are actually based on their own collider (there is also a breakWallsRadius presumably meant for the shockwave, but it's unused)
- unlike the other "within distance" checks, the shockwave is a circular collider
-->

## Seeker Bop

> [!NOTE]
> Clarification for potentially confusing terms:  
> - What TASers typically refer to as "bopping", "bonking", or "bouncing on" a seeker, which is described in this section, is also sometimes referred to as "stunning" a seeker, particularly by Celeste bingo players.  
>   What TASers typically refer to as a "stunned" seeker is something else entirely: a seeker whose current state is `StStunned` (described in the [`StStunned`](#ststunned-4) section), meaning Madeline can currently get a [seeker bump](#seeker-bump) from it.
> - "Bouncing from" or "bouncing off" a seeker may refer to "bopping" a seeker (described in this section) or "bumping" a seeker (described in the [Seeker Bump](#seeker-bump) section).  
>   Phrasing like "bouncing on the seeker's head" or "bouncing from the stunned seeker's side" helps avoid confusion when referring to either of these interactions as "bouncing".

When Madeline's hurtbox collides with the seeker's [bop hitbox](#hitboxes), if her hurtbox does not also collide with the seeker's [attack hitbox](#hitboxes) and her speed's Y-component is not upwards:

 - Madeline is [`Bounce`d](Player-Moves#bounce) upwards.
 - The seeker's speed is set to magnitude 200 and direction from Madeline's center (post-bounce) towards the seeker's center, and the seeker's state changes to [`StRegenerate`](#stregenerate-6).

## Shockwave

On the frame that a seeker "emits a shockwave" (see [`StRegenerate`](#stregenerate-6)), if any parts of certain entities' hitboxes are within 40px of the seeker's center, the shockwave affects those entities depending on their type:

   - Madeline: if there is [line of sight](#line-of-sight) between the seeker's center and Madeline's center, Madeline is [`ExplodeLaunch`ed](Player-Moves#explodelaunch) away from the seeker's center.
   - Theo crystal: if there is line of sight between the seeker's center and the center of a Theo crystal that Madeline is not currently holding, the Theo crystal's speed is set to magnitude 120 and direction from the seeker's center towards the Theo crystal's center.
   - `TempleCrackedBlock` (the red blocks that seekers can break): the block breaks.
   - Touch switch: the touch switch is collected.

## Wall Slam

While in [`StAttack`](#stattack-3) or [`StSkidding`](#stskidding-5), if the seeker's [physics hitbox](#hitboxes) horizontally collides with a wall:
 - In `StAttack` only, the seeker attempts to corner-correct exactly 4px downwards, then 4px upwards. (This is different from Madeline's corner-correction in that it will never correct less than the maximum amount, and in that it is still considered colliding with the wall.)
 - If corner-correction did not succeed and the seeker's horizontal speed is at least 100 towards the wall, the seeker will slam into the wall.

When a seeker slams into a wall, the following occurs:
 - The seeker's speed's X-component is set to 100 away from the wall and its Y-component is multiplied by 0.4, and the seeker's state is set to [`StStunned`](#ststunned-4).
 - If the wall is a dash switch facing horizontally towards the seeker, the dash switch is pressed.
 - Each `TempleCrackedBlock` breaks if any part of its hitbox would be overlapped by the seeker's physics hitbox if that hitbox was moved 1px forwards and extended 3px upwards and 3px downwards. <!-- simplification, see breakWallsHitbox defined in constructor -->

There is no equivalent interaction for a seeker vertically colliding with a floor or ceiling.

### Non-Slam Collision

When a seeker horizontally collides with a wall, and it does not result in corner-correction or a wall slam, the seeker's horizontal speed is multiplied by -0.2.

When a seeker vertically collides with a floor or ceiling, the seeker's vertical speed is multiplied by -0.6 if the seeker is in `StAttack`, -0.2 otherwise.

## Holdable Interactions

When a seeker's [attack hitbox](#hitboxes) collides with a holdable:
<!--
simplification.
`OnHoldable` is assigned to `theo` which, in vanilla, happens to always use the same hitbox as `attackHitbox`.
-->

 - The holdable's `DangerousCheck` is called. If it returns true, the holdable's `OnHitSeeker` is called.
 - Otherwise, if the holdable is currently being carried and the seeker's current state is [`StAttack`](#stattack-3) or [`StSkidding`](#stskidding-5), the holdable's `OnSwat` is called with the same horizontal direction as the seeker's current speed.

If any of the above checks return true, after the associated effect occurs, the seeker's state is set to [`StStunned`](#ststunned-4) and its speed is set to magnitude 120 and direction from the holdable's center towards the seeker's center.

Each holdable *instance* can have its own `DangerousCheck`, `OnHitSeeker`, and `OnSwat`, so behavior can vary wildly. However, vanilla Celeste's usage of these fields leads to fairly simple behavior:

 - Each Theo crystal is given a copy of the same methods for these fields when it is created, and nothing changes any of these fields afterwards.
   - `DangerousCheck` returns whether the Theo crystal is *not* currently being carried and whether its speed on either axis is more than 0.
   - `OnHitSeeker`, if the Theo crystal is *not* currently being carried, sets its speed to magnitude 120 and direction from the seeker's center towards the Theo crystal's center.
   - `OnSwat`, if the Theo crystal *is* currently being carried and a timer of 0.1 (6f at 100% speed) has elapsed since this same object (in this case, seeker) previously called this method, forces the carrier to release this Theo crystal with a [release force](Holdable-Movement#release-force) with X-component 0.8 in the direction of the seeker's horizontal speed and Y-component -0.25, which results in the Theo crystal having 160 horizontal and -50 vertical (50 upwards) speed.
 - Jellyfish are never given any methods for these fields, so the defaults are used.
   - `DangerousCheck` always returns false. <!-- simplification. `DangerousCheck` is null, so `Dangerous` returns false. -->
   - `OnHitSeeker` does nothing. <!-- simplification. `OnHitSeeker` is null, so `HitSeeker` does nothing. -->
   - `OnSwat` does nothing. <!-- simplification. `OnSwat` is null, so `Swat` does nothing. -->

## Seeker Bump

> [!NOTE]
> Clarification for potentially confusing terms:  
> - "Bouncing from" or "bouncing off" a seeker may refer to "bopping" a seeker (described in the [Seeker Bop](#seeker-bop) section) or "bumping" a seeker (described in this section).  
>   Phrasing like "bouncing on the seeker's head" or "bouncing from the stunned seeker's side" helps avoid confusion when referring to either of these interactions as "bouncing".

Usually, when Madeline's hurtbox collides with a seeker's [attack hitbox](#hitboxes), Madeline dies. However, if this collision occurs while the seeker's state is [`StStunned`](#ststunned-4), a unique, non-lethal interaction occurs instead, which TASers typically refer to as a "seeker bump":

 - Madeline is [`PointBounce`d](Player-Moves#pointbounce) away from the center of the seeker's [bop hitbox](#hitboxes).
 - The seeker's speed is set to magnitude 100 and direction from Madeline's center towards the center of the seeker's bop hitbox.

## Slowdown

Each frame, if there are any seekers in-scene whose current states are [`StAttack`](#stattack-3) and whose windup timers have elapsed, the distance between Madeline's center and the center of the closest of these seekers is used to determine a target for `Engine.TimeRate`. The time rate approaches this target by `4 * Engine.DeltaTime` (~6.667% at 100% speed) each frame.

 - If the distance is more than 64 pixels (8 tiles), the target time rate is 1 (100%).
 - If the distance is less than 16 pixels (2 tiles), the target time rate is 0.5 (50%).
 - If the distance is between those values, it is used to [linearly interpolate](https://en.wikipedia.org/wiki/Linear_interpolation) a target time rate between 0.5 (50%) and 1 (100%).  
   For example, if the distance is exactly 40 pixels (5 tiles), which is exactly halfway between 16 and 64 pixels (2 and 8 tiles), the resulting target time rate will be exactly halfway between 0.5 and 1 (50% and 100%), which is 0.75 (75%).

## Seeker Kill

<!-- TODO write pages about moving solids and maybe actors, so that "squish" can link to e.g. Solid#actor-pushing and "`Actor`s" can link to e.g. Actor -->

Seekers are `Actor`s, so moving solids can squish them. When a seeker is squished, it "dies": it is removed from the scene immediately, and a death animation is played at its last position. TASers usually refer to this as "killing", "crushing", or "squishing" a seeker.

## Line of Sight

Line-of-sight checks are performed by checking if the line segment between two points overlaps with any solid entities. For seekers, this includes seeker barriers.

CelesteTAS currently does not draw anything displaying these line-of-sight checks for seekers. The line-of-sight check for key doors can be used to learn how the checks function.

## Targeting and Pathing

Each frame, if a seeker's current state is [`StSpotted`](#stspotted-2), or if all of the conditions below are met, the seeker will check if it "can see" Madeline.

 - The seeker's state must not be [`StRegenerate`](#stregenerate-6).
 - The seeker's center must be on-camera and/or within 160 pixels (20 tiles) of Madeline's center.

The "can see" check calculates a direction perpendicular to the direction from the seeker's center to Madeline's center, then performs two [line-of-sight](#line-of-sight) checks between the seeker's center and Madeline's center, one as if they were both moved 2 pixels in that perpendicular direction, and one as if they were both moved 2 pixels in the opposite direction.

If the above line-of-sight checks succeed, indicating that the seeker can see Madeline, the seeker's path destination is set to Madeline's center.

Whenever a seeker's path destination changes (as described above or otherwise, e.g. when choosing a [patrol point](#patrol-points)), an attempt is made to find a path between the seeker's center and that path destination, using a<!-- TODO `Pathfinder.Find`, which is..? e.g. "a version of the A*" --> pathfinding algorithm that returns paths as lists of points at the centers of tiles, such that:

 - The 1st point is the center of the tile closest to the seeker's center.
 - The last point is the center of the tile closest to the path destination.
 - Consecutive points alternate between having the same X-coordinate and having the same Y-coordinate. For example, if the 1st and 2nd points have the same Y-coordinate, then the 2nd and 3rd points will have the same X-coordinate, the 3rd and 4th points will have the same Y-coordinate, and so on.

If a path is found, that list of points will be set as the seeker's current path.

When a seeker starts following a path, an index gets set to 0, and whenever its center gets within 6 pixels of the point at that index in the path, the index increases by 1.

What this page refers to as a seeker's "current target point" is:

 - While the seeker is following a path, the point in that path at the index described above.
 - While the seeker is not following a path, the seeker's path destination (typically where Madeline's center was the last time the seeker saw her, or a patrol point once the seeker starts patrolling).

If any seeker has found a path to any point since Madeline entered the current room, for only the path most recently found by a seeker, CelesteTAS will draw goldenrod lines between each of the path's points.

## Patrol Points

Seeker patrol points are placed as nodes in Ahorn/Lönn/Snowberry.

Whenever a seeker "chooses a patrol point", it creates a list of each patrol point farther than 24 pixels (3 tiles) from its center, and if there are more than three such points, it only keeps the three patrol points closest to Madeline in that list. Then, if there are any patrol points in the list, one is chosen at random (using RNG seeded based on the room name, so this choice is consistent in the context of TASing) and set as the seeker's new path destination. If there are not any patrol points in the list, this "choice" sets the seeker's state back to [`StIdle`](#stidle-0) instead.

## Idle Wobbling

While a seeker is staying in place in [`StIdle`](#stidle-0), its speed's:

 - X-component sinusoidally oscillates from 6 to -6 and back on a timer of 0.5 (every 30f at 100% speed).
 - Y-component sinusoidally oscillates from 6 to -6 and back on a timer of 0.7 (every 42f at 100% speed).
<!-- TODO is there really no better way to word this movement..? -->

# Related terminology

## Seeker super

The term "seeker super" typically refers to Madeline dashing horizontally, then [bopping](#seeker-bop) a seeker before `StDash` ends, causing her to [bounce](Player-Moves#bounce) upwards while preserving the speed from the horizontal dash. Unlike [supers](Player-Moves#super-and-hyper), this interaction does not involve ground, and the "jump" caused by bouncing does not give the liftboost or +40 speed that a ground jump gives.

There are corresponding interactions with the Mr. Oshiro boss, snowballs, iceballs, and pufferfish.

## Seeker grounded ultra

The term "seeker grounded ultra", often abbreviated as "seeker gultra", typically refers to Madeline getting a [grounded ultra](Ultras#grounded-ultras), then [bopping](#seeker-bop) a seeker before `StDash` ends, causing her to [bounce](Player-Moves#bounce) upwards while preserving the speed from the dash.

There are corresponding interactions with the Mr. Oshiro boss, snowballs, iceballs, and pufferfish.

## Seeker delayed ultra

The term "seeker delayed ultra", often abbreviated as "seeker dultra", typically refers to Madeline [dashing down-diagonally](Ultras#speed-preservation-from-down-diagonal-dashes) (often from [high speed](Ultras#high-speed-dashes)), then usually [bopping](#seeker-bop) or sometimes [bumping](#seeker-bump) a seeker, then colliding with ground to [land an ultra](Ultras#landing-an-ultra) (which is usually called a [delayed ultra](Ultras#delayed-ultras) since it's often landed a significant time after the down-diagonal dash).

There are corresponding interactions with the Mr. Oshiro boss, snowballs, iceballs, and pufferfish.

## Seeker ultra

The term "seeker ultra" may refer to multiple things:

 - Madeline [dashing down-diagonally](Ultras#speed-preservation-from-down-diagonal-dashes) (often from [high speed](Ultras#high-speed-dashes)), then [bopping](#seeker-bop) a seeker. This may or may not be followed by Madeline landing a [delayed ultra](#seeker-delayed-ultra).
 - Madeline bopping a seeker (usually with high horizontal speed), then (typically within a few frames) dashing down-diagonally, which may or may not be followed by [landing an ultra](Ultras#landing-an-ultra).
 - Madeline [bumping](#seeker-bump) a stunned seeker (usually such that the [`PointBounce`](Player-Moves#pointbounce) gives high horizontal speed), then (typically within a few frames) dashing down-diagonally, which may or may not be followed by landing an ultra.

<!--
other terms that maybe should be included?:
 - "seeker railgun"?, the 9px-gap-like thing, example: https://youtu.be/MRnIbfqD9QE?t=14s
 - is there a term for getting a seeker bump while in StPickup?
 - it's probably worth mentioning on this page that seeker-Theo collisions can clip Theo through solids.
-->