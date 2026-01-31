## Preambule

While there isn't necessarily a "right" way to format a TAS file, the community has some established conventions that are a good idea to follow, especially if you intend ever to share your TASto ever share your TAS or work in a collaboration (if you aren't following these conventions, they will usually be one of the first things to be brought up). The Improvement Tracker also enforces a few things used in some projects. The main purpose of these is to make reading TAS files easier.

## Room labels

At the beginning of each room, place a label (comment) with the room's name. The usual format is #lvl_[room name]. For instance, if the room is a_01, you would put #lvl_a_01 at the start of the inputs for that room. In Celeste Studio, pressing `Ctrl+R` will insert the current room's name.

If a room is entered multiple times, put a number in parentheses after the room name indicating which time it is. Typically, this is zero-indexed, but indexing starting from one is also acceptable as long as it is consistent. For instance:

`#lvl_b_05(0)` for the first time,
`#lvl_b_05(1)` for the second,
and so forth.

In Celeste Studio, this indexing starts at 0 and is automatically incremented and updated whenever you create a new label using the key binding mentioned above.

## Room transitions

During the 40-frame transition between two rooms, leave the inputs blank, and leave an empty line before the following row. That is, the end of a room should look something like this:
```
  12,R,D,X
  40

#lvl_a_02
   3,R,J
#...
```
Also include freeze frames that occur at the start of the room in this number (e.g.. dash blocks despawning).

Occasionally, you have to hold an input through a transition, and it's fine to do so in that case (for instance, to prevent buffering a jump). Otherwise, the transition inputs should be left blank.

## Dashes

Keep the dash input until the dash ends or is interrupted. This helps readability. For instance, instead of:
```
  5,R,U,X
  10
  20,R
```
write:
```
  15,R,U,X
  20,R
```

If the dash ends without being interrupted, both keeping the dash input held and not doing so are considered fine. For instance:
  ```
24,R,U,X
```
and
  ```
  15,R,U,X
  9,R
  ```
are both considered fine. Which to use is mostly a matter of personal preference, although for downward dashes, the second method is necessary if you don't want to fast fall.

## Inputs with no effect

As a general rule, avoid adding or removing inputs when changing; this doesn't affect the TAS. This is something that isn't always obvious, especially when beginning to TAS, and learning all of the cases where this can occur takes experience.

Jumping is a common case for this. Holding jump has no effect with more than 40 downward speed, and holding down to fastfall has no effect with less than 160 downward speed.

Dashes, springs, bumpers, and puffers are also common cases where speed and/or direction are fixed for a certain number of frames.

## Demodashes / crouch dashes

These two names refer to the same technique where you dash in any direction that isn't downwards while maintaining the crouched hitbox, with the first name honoring DemoJameson for the find. It is extremely useful for going through small gaps in spinners/dust bunnies, or to start a hyper while being grounded.

Since the 1.4 update, Z and V can be used to notate a demodash, and they are the preferred method.

## End of inputs

It is conventional to end the TAS inputs one frame after the timer stops. For Individual Level (IL) files, you should always end the file with the `ChapterTime:` command, which will automatically fill in the chapter's time. The Improvement Tracker also enforces this.

## Same-input lines

Usually, when two lines have the same inputs, it's better to condense them into one line.
For instance, instead of
```
  14,R
  10,R
```
write
```
  24,R
```
Occasionally, there are good reasons to split them, but clarity is the overall objective. In Celeste Studio, this can be done using `Ctrl + L`.

## Buffered inputs

Celeste allows the player to buffer inputs to make the game more lenient (that is, press the input several frames before Madeline actually can perform it). This always applies to jumps and sometimes to dashes. Grab inputs, while not buffered, can also be started before the input is used. In TASes, it is best to avoid these to make it clearer when the action starts.

## 0-frame inputs

0-frame inputs often happen while manipulating position, especially subpixels. They don't have an effect themselves, so remove them when done.

## Freeze frames

When experiencing freeze frames (for instance, from picking up a dash crystal or exiting a dream block), the general convention is to hold the inputs through it. For instance, rather than:
```
   8,R,X
   3
   7,R,X
```
use:
```
  18,R,X
```
For the freeze frames during room transitions, refer to the [Room transitions](#Room-transitions) section of the page.
