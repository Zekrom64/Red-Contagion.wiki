## Preface

## Mod File
Mods are packaged in normal .jar files, and must contain a special file named modinfo.properties in its root directory. This file is used to determine some basic attributes about the mod including how to mount it. Primarily, this is specified with the `mod.class` property that names any mod classes in the mod file. Multiple mod classes may be used by separating their names with a semicolon.

### Examples:
`mod.class=com.examplemod.ExampleMod`  
`mod.class=com.examplemod.ExampleMod1;com.examplemod.ExampleMod2`

## Mod Classes
A mod class must be a non-abstract class with an empty constructor and an `@Mod` annotation. Further details of the mod class are marked with annotations read at runtime. Some notable annotations are:
* `Mod` - Specifies more detailed information about an individual mod.
* `ModInstance` - Must be put on a static non-final field that will receive an instance of the mod when it is mounted.
* `ModOnMount` - Must be put on a non-static method to be called when the mod is constructed and mounted.
* `ModOnPreInit` - Must be put on a non-static method to be called during mod pre-initialization.
* `ModOnInit` - Must be put on a non-static method to be called during mod initialization.
* `ModOnUnmount` - Must be put on a non-static method to be called before a mod is unmounted.

## Mod Mounting
Mods are loaded via mounting by a launcher, then initialized by the game (this means you really shouldn't put anything in the constructor). Mods are mounted from an `IModSource`, which need only supply a way of getting a mod's properties, classes, and resources. Mods stored in files are loaded with a `URLModSource`, using a `URLClassLoader` to handle class and resource loading. The mod source is then used to find the mod classes, which are then wrapped in individual `ModWrapper`s that hold the mod instance and associated information. Once all possible mods are instantiated, any mods not enabled will be removed, and the remaining mods are sorted by dependency load ordering. If no valid load order can be found, the launcher will show an error and exit. If a valid load order can be found, the mods are then passed on to the game.