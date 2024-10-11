"Retention tech" is a broadly applied term involving interactions with entities or other mechanics that set Madeline's speed but leave her retained speed untouched. The name seems to have been coined by [Firethief's "Retention Tech Gym"](https://gamebanana.com/mods/354620), which was the first showcase of many of these interactions.

>[!NOTE]
>The term "retention tech" is often mistakenly applied to entity interactions that "store" a state of either Madeline (especially her state machine) or another entity she interacts with, such as cutscene storage and dashless dashes. This page is intended only to cover interactions involving retained speed.

# Retained speed

When Madeline horizontally collides with a solid while her speed retention timer is 0, the horizontal component of her speed is stored as retained speed (`wallSpeedRetained`), and the speed retention timer (`wallSpeedRetentionTimer`) is set to 4 frames. On subsequent frames, if Madeline has retained speed and there is not a solid one pixel in the retained speed's direction, Madeline's speed's horizontal component is set to that retained speed.

When the speed retention timer reaches 0, Madeline's retained speed is set to 0. This can happen when the timer naturally runs out, or it can be triggered immediately by Madeline doing any of the following:
- exiting StNormal or StClimb
- having speed in the opposite direction of the retained speed

Thus, interactions considered "retention tech" typically involve colliding with a wall while in a state other than StNormal or StClimb, then interacting with an entity and/or changing Madeline's state, then getting out from behind the wall. ([Using retained speed to keep grounded ultra speed](Ultras#Grounded-ultra-retained-speed) is rarely labeled as retention tech despite falling under this definition.)

# Related terminology

## Booster/Bubble retention tech

Refers to getting retained speed, colliding with a booster, then clearing the wall such that the retained speed is restored while Madeline is in StBoost. Boosters still move Madeline to their center when she dashes out of them, no matter how far away her retained speed carries her beforehand, but as always, this movement cannot go through solids.

Since being moved to a booster's center is independent of Madeline's speed, booster retention tech can be used to perform high speed dashes from boosters.

>[!NOTE]
>Be careful not to confuse this term with "booster/bubble storage", a.k.a. "dashless dashes". Booster retention tech does *not* involve changing Madeline's state before she dashes out of a booster.

## Cornerglide

Refers to high speed up-diagonal dashes in which Madeline collides with the wall, then StDash ends, then she clears the wall quickly enough to get that retained speed restored.

Saying that a retention tech interaction starts with a cornerglide often gets the point across, but is rarely accurate, as many such interactions involve entities that cancel StDash whereas cornerglides rely on the dash naturally ending.

## Launch dash redirect

Refers to getting retained speed while in StLaunch, then dashing (usually vertically) such that the retained speed will be restored while Madeline is in StDash. Note that changing speed during a dash does not affect its DashDir.