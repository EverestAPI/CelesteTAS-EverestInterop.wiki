**Authors: [psyGamer](https://github.com/psyGamer)**

A **Melvin** behaves similarly to a **Kevin**, however with the important difference of it being triggered by line-of-sight.

## Activation

The line-of-sight check is based on the the center of Madeline's hitbox and therefore slightly unintuitive due to edge cases in the implementation.

Because of that, the easiest way to check is by using CelesteTAS' custom hitboxes for them:
A purple hitbox is drawn in every cardinal direction from the Melvin and if Madeline's center (red dot) is inside one of them, the Melvin will trigger and fly in that direction _towards_ Madeline.

The alternative is dashing into a weak side (which are configurable by the mapper), which will instead cause it to fly in that direction _away_ from Madeline.

The weak sides are always available, while the line-of-sight activation is only possible from the inital resting position.

## Movement

Their movement behaves like a Kevin, with the following movement sequence:
1. Trigger with line-of-sight or weak side hit
2. Wait for `0.6s`
3. Accelerate to `240px/s` with `500px/s/s`
4. Collide with a solid
5. Wait for `0.4s`
6. Reverse each movement to the home position, by accelerating from `0px/f` to `60px/s` with `160px/s/s` for each step
7. Wait `0.2s`
8. Reset to intial state, allowing for line-of-sight triggers again
