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
To start, go to your mod's root (In the same place as the everest.yaml file).

Make sure you have the .NET 10 SDK.

Then, create the project by creating a new classlib project, then rename the created directory to `Rysy` so that it can be detected: 
```bash
dotnet new classlib -n YourModName.Rysy
mv YourModName.Rysy Rysy
cd Rysy
```
Then, change the csproj like this:
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Rysy" Private="false" Version="0.0.12" />
  </ItemGroup>

  <Target Name="CopyFiles" AfterTargets="Build"
          Inputs="$(OutputPath)\$(AssemblyName).dll;$(OutputPath)\$(AssemblyName).pdb"
          Outputs="bin\$(AssemblyName).dll;bin\$(AssemblyName).pdb">
    <Copy SourceFiles="$(OutputPath)\$(AssemblyName).dll" DestinationFolder="bin"/>
    <Copy SourceFiles="$(OutputPath)\$(AssemblyName).pdb" DestinationFolder="bin"/>
  </Target>
  
</Project>
```

The `Rysy` nuget package will also pull in all dependencies needed to write Rysy plugins.

### ModModule

Akin to `EverestModule` in Everest, `ModModule` is used in Rysy as the entrypoint of your mod.
```cs
using Rysy;
using Rysy.Mods;

namespace YourMod.Rysy;

public sealed class YourModModule : ModModule
{
    public override void Load()
    {
        base.Load();
        // Called when your mod is loaded.
        // Use ComponentRegistry to register additional components which will have the same lifetime as your mod.
    }
}
```

Now simply compile your mod like usual and Rysy will load it next time its loaded, and will hot-reload if the dll changes at runtime.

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


