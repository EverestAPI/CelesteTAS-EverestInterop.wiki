Unlike other TAS editors, CelesteTAS simply reads a text file where each line indices what inputs should be pressed. The format is quite simple:

```
(Frames),(Actions)
```

That means a line like `123,R,J`  means the TAS should hold Right (`R`) and Jump (`J`) for `123` frames (see [Available Actions](#Available-Actions)).

## Understanding how Inputs are read

It is important to consider that a TAS file specifies what inputs should be ***held down*** at any specific point in time. It ***does not*** indicate what inputs should be _pressed_!

Given the following example:

```
1,R,J
1,R,J
```

one might think this means that jump is pressed twice, however this only means that on the first frame both Right and Jump are held down, and on the second frame, both are _still_ just held down.
It is equivalent to just writing `2,R,J`.

Only the _change in the holding state_ is considered a press/release, so to achieve two jumps, one would have to write:

```
1,R,J
1,R
1,R,J
```

Or even better, using the 2nd Jump input:

```
1,R,J
1,R,K
```

## Writing Inputs

The only requirement to write a TAS is a text editor and following the format described above.
However it is **strongly recommended** to use the purpose-built TAS-Editor [Celeste Studio](Celeste-Studio), as it provides numerous useful features and quality-of-life improvements for writing a TAS.
Refer to the [Quick Start Guide](Quick-Start) on how to get everything set up and running.
## Available Actions

- `R` = Right  
- `L` = Left  
- `U` = Up  
- `D` = Down  
- `J` = Jump / Confirm  
- `K` = Jump Bind 2  
- `X` = Dash / Talk / Cancel  
- `C` = Dash Bind 2 / Cancel Bind 2  
- `Z` = Crouch Dash  
- `V` = Crouch Dash Bind 2  
- `G` = Grab  
- `H` = Grab Bind 2  
- `S` = Pause  
- `Q` = Quick Restart  
- `F` = Analog
  * Format: `F,(Angle),(Optional Magnitude)` (default magnitude is `1`)
  * Example `32,F,29.5`
  * Use [AnalogMode Command](Commands#AnalogMode) to change how angle is interpreted  
- `O` = Confirm Bind 2  
- `N` = Journal / Talk Bind 2  
- `A` = Dash Only Directional Modifier
	- Format: `A(Direction)`
	- Example: `15,R,X,ALU`
	- Generally used to manipulate camera with [Bino Control Storage](Binoculars#Bino-Control-Storage-BCS)
- `M` = Move Only Directional Modifier
	- Format: `M(Direction)`
	- Example: `15,X,AL,MR`
- `P` = Custom Button Press Modifier
	- Format: `P(Button)`
	- Example: `15,R,PE` after binding `Set, CommunalHelper.DeployElytra, E` at the beginning
	- Allows pressing modded inputs after binding them to a button with a [Set Command](Commands#Set)

> [!NOTE]
> To keep TAS files easy for other people to work with, only ASCII letters A through Z should be used with the `P` action. If more than 26 custom inputs are needed or input checks hardcoded to certain keys/buttons are needed, please use the [`Press` command](Commands#press) instead.
>
> <details><summary><b>Click or tap here for details.</b></summary> Using other characters with the <code>P</code> action is impractical for Studio users because Studio prevents typing anything other than ASCII letters<sup><a href="https://github.com/EverestAPI/CelesteTAS-EverestInterop/blob/6045d9ec1e39eadce2632502dbbe7d878cd9203b/Studio/CelesteStudio/Editing/Editor.cs#L1011C122-L1011C145">[1]</a></sup> (which are automatically converted to uppercase<sup><a href="https://github.com/EverestAPI/CelesteTAS-EverestInterop/blob/6045d9ec1e39eadce2632502dbbe7d878cd9203b/Studio/CelesteStudio/Editing/Editor.cs#L989">[2]</a></sup>) and renders many other characters in incorrect colors. However, technically, CelesteTAS's parsing will accept any ASCII or extended ASCII character other than <code>,</code> (comma) or <a href="https://learn.microsoft.com/en-us/dotnet/api/system.char.iswhitespace#remarks">whitespace</a>, and CelesteTAS will find the corresponding key if that character's <a href="https://www.ascii-code.com/">code point</a> has a matching member in the <a href="https://docs.monogame.net/api/Microsoft.Xna.Framework.Input.Keys.html"><code>Keys</code></a> enum<sup><a href="https://github.com/EverestAPI/CelesteTAS-EverestInterop/blob/6045d9ec1e39eadce2632502dbbe7d878cd9203b/CelesteTAS-EverestInterop/Source/TAS/Input/InputFrame.cs#L49">[3]</a></sup>. (This enum does not have keys corresponding to lowercase letters, so they are again automatically converted to uppercase<sup><a href="https://github.com/EverestAPI/CelesteTAS-EverestInterop/blob/6045d9ec1e39eadce2632502dbbe7d878cd9203b/StudioCommunication/ActionLine.cs#L79C60-L79C80">[4]</a></sup>.)</details>

## Special Inputs

The format above describes "action lines". There are also other types of lines to improve the TASing experience and make the file more readable! Refer to the linked pages for more detailed information.

- Comments: Any line starting with `# ` is ignored by the tools and can be used to write out thoughts, suggestions, etc. to other people (or your later self) reading the file.
- [Breakpoints](Breakpoints): Easy way to quickly get back to the relevant part of the TAS you are currently working on.
- [Commands](Commands): Perform special actions, either transforming the played inputs or interacting with the game directly.
- Labels: Lines starting with `#` (no space immediately after) are considered "labels". These appear like comments, but are expected to be used by certain commands such as [`Read`](Commands#read) or [`Play`](Commands#play), so they will appear in the autocomplete suggestions for those commands.