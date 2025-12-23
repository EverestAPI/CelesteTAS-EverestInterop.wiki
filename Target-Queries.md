Target Queries provide a powerful method to interact with the game's state and logic.  
They allow you to get arbitrary values, set arbitary values and invoke arbitrary methods.

> [!tip]
> The easiest way to use Target Queries is by exploring with Celeste Studio's auto-complete functionallity.  
> Otherwise, you will have to [decompile Celeste](https://github.com/EverestAPI/Resources/wiki/Making-Code-Mods#reading-the-games-code), to figure out the correct types/members.

## General Syntax

### Type

All Target Queries follow the format of `Type.Member`, roughly mimicking how it would be done in C#.  
There are multiple possible ways of specifying the `Type`, to target specifcally the one you want:
- `ShortName` (e.g. `Player`): Simply specify the name of the type
- `Namespace.FullName` (e.g. `Celeste.Player`): Specify the fully-qualified-name for the type, including its namespacce
- `ShortName@ModName` (e.g. `CustomSpinner@VivHelper`): Specify the name of the type, along with the `everest.yaml` name from the mod which provides it
- `ShortName@AssemblyName` (e.g. `CustomSpinner@FrostTempleHelper`): Specify the name of the type, along with the assembly name of the mod's `.dll` (use `@Celeste` for vanilla / Everest)

If the type-query matches multiple types (e.g. `CustomSpinner`), it'll attempt to perform the action on all those types in parallel.

> [!note]
> Nested types always need to have their base type explicitly specified. (e.g. `Audio.Banks` / `Celeste.Audio.Banks`)

### Member

With the type now specified, the member component is now just an arbitrarly long list of members to traverse.  
This could either be a single member (e.g. `Player.Position`) or a deeply nested chain (e.g. `Player.Collider.Bounds.Center.X`).

## Instances

By default, you can only access static members on the specified types, however CelesteTAS knows how to resolve instances for certain types, which allows you to also access instace members on them:
- All types which inherit from `Entity` resolve to the instances currently present in the scene.
- All types which inherit from `Component`resolve to the instances currently present on all the entities in the scene.
- All types which inherit from `Scene` resolve to the currently active scene.
- `Session` resolves to the currently active session
- All types which inherit from `EverestModuleSettings`/`EverestModuleSaveData`/`EverestModuleSession` resolve to the respective value for the target mod

The operation is performed across all instances in parallel, such that `Strawberry.Position` would give the position of all strawberries.

## Special Cases

For convenience, there are special cases implemented for certain scenarios:
- Accessing a value from vanilla `Settings`/`SaveData`/`Assists` does not require specifying the respective base type
- Accessing a modded setting is alised to `ModName.Setting`, where `ModName` is the name from the `everest.yaml`
- Accessing an extended variant is simplified with `ExtendedVariantMode.Variant`, where `Variant` is the internal name of the variant

## Special Syntax

Along with the general syntax, there are also some special syntax for specific scenarios:

### EntityID Filter

You can filter out exactly one entity instance, by providing a filter for its EntityID in the format of `Type[Room:ID].Member`, where `Room` is the current room name and `ID` a unique numeric ID for the entity in the current room.  
This will limit the query to just the entity which matches the filter. 

> [!note]
> You can find the ID of an entity by either:
> - Opening the [Debug Console](https://github.com/EverestAPI/Resources/wiki/Debug-Mode) and left-clicking on the desired entity. The ID will be shown in the top-left corner
> - Opening the [Info HUD](https://github.com/EverestAPI/CelesteTAS-EverestInterop/wiki/Info-HUD) and [watching](https://github.com/EverestAPI/CelesteTAS-EverestInterop/wiki/Info-HUD#watch-entity) the desired entity

### Component Access

You can access any component on an entity with the `:ComponentType.Member` syntax on an entity instance. The `ComponentType` is resolved just like regular types.  
This can either by directly after the entity type (e.g. `Player:StateMachine.State`) or in a longer nested chain (e.g. `Strawberry:Follower.Leader.Entity:Sprite`).

### Collection Access

You can access individual elements from a collection using `Value[Key]`, where `Value` is some collection-like instance and `Key` an approprite value to look up an element, usually a 0-index integer (e.g. .  
It alsos supports dictionaries with various key types, such as strings (e.g. `Player.Sprite.animations[runSlow]`).
