# Types of plugins

Rysy supports two kinds of plugins:
* [Lönn](https://github.com/CelestialCartographers/Loenn) Plugins (recommended)
* C# plugins

## Lönn Plugin support
By default, Rysy loads Lönn plugins for entities and triggers, and tries its best to support them. However, it's a **non-goal** to support 100% of lönn's api's, **especially**:
* Anything using love2d, like `entity.draw` or `drawableFunction`
* Anything from Lönn's UI branch, including OlympUI
* Anything in the `fonts/`, `input_devices/`, `save_sanitizers/`, `scenes/`, `tools/` and `ui/` folders.
* The http library

This list is definitely non-exhaustive, and there are also many api's that should be supported that aren't currently.
If your Lönn plugin requires the use of more internal api's, consider wrapping your code in a check like this:
```lua
local inLonn = _MAP_VIEWER == nil

if inLonn then
-- some code using Lönn-specific apis
end
```
This way, Rysy can still load your plugin, just without all the features.

## C# Plugins
NOTE: It's heavily recommended to write Lönn plugins whenever possible for better portability.

### C# Plugin Setup
To start, create a `Rysy/` folder in your mod's root (In the same place as Lönn's `Loenn/` folder).
Now, you can simply start adding `.cs` files here to create your plugin - Rysy will compile them for you, printing any compilation errors in the console.

If you want better IDE support though, you can create a `.csproj` file. Here is the simplest file that will work: (replace `PATH_TO_RYSY.dll_HERE` of course)
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net7.0</TargetFramework>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <Reference Include="Rysy">
      <HintPath>PATH_TO_RYSY.dll_HERE</HintPath>
      <Private>False</Private>
    </Reference>
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="MonoGame.Framework.DesktopGL" Version="3.8.1.303" />
  </ItemGroup>
</Project>
```

Note that even if you build the mod yourself, Rysy will compile it on its own anyway - this is for a few reasons, most notably - Rysy might switch from MonoGame to FNA later, and your mods would break if that happened.

Rysy also implicitly adds a bunch of **global usings** to the compilation. For the full list, check [here](https://github.com/JaThePlayer/Rysy/blob/master/Rysy/Helpers/CodeCompilationHelper.cs#L15). If you're using a `.csproj`, your IDE won't know about these, so you should also add a `GlobalUsings.cs` file that is a copy of [this file](https://github.com/JaThePlayer/Rysy/blob/master/Rysy/Helpers/CodeCompilationHelper.cs#L15). When your mod has a `GlobalUsings.cs` file, Rysy won't implicitly add the global usings to avoid compilation errors.

### Sample C# Entity
```cs
// same as the CustomEntity attribute in Everest
[CustomEntity("FrostHelper/IceSpinner")]
public sealed class FrostCustomSpinner : LonnEntity { // we want to extend from LonnEntity to allow the lonn plugin to take over for things the Rysy plugin doesn't have.

    // Simillar to Lonn's entity.sprite(room, entity)
    public override IEnumerable<ISprite> GetSprites() {
        var rainbow = Bool("rainbow", false); // reads the "rainbow" property (defined in the EntityData) as a bool. Defaults to false if its not set.
        var color = RGBA("tint", Color.White); // Either an XNA color name, or a RGBA hex color. Defaults to Color.White in case the color is invalid/the property is not set.
        var directory = Attr("directory", "danger/FrostHelper/icecrystal");
        var suffix = Attr("spritePathSuffix", "");

        // creates a sprite instance. Check other methods defined on `ISprite.` in your IDE, there's many useful functions there!
        var fgSprite = ISprite.FromTexture(Pos, $"{directory}/fg{suffix}").Centered();

        // To return a sprite for Rysy to render, you need to `yield return` it. 
        // We'll use the 'with' C# keyword to create a copy of our sprite, with the color changed.
        yield return fgSprite with {
            Color = rainbow ? ColorHelper.GetRainbowColor(Room, Pos) : color,
        };

        if (Bool("drawOutline", true)) {
            // the border has to be a seperate sprite to render it at a different depth
            yield return fgSprite with {
                Color = Color.Transparent,
                OutlineColor = RGBA("borderColor", Color.Black),
                Depth = Depth + 2,
            };
        }
    }
}
```


