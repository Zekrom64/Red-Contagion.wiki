## Preface

## Mod File
Mods are packaged in normal .jar files, and must contain a special file named modinfo.properties in its root directory. This file is used to determine some basic attributes about the mod including how to mount it. Primarily, this is specified with the `mod.class` property that names any mod classes in the mod file. Multiple mod classes may be used by separating their names with a semicolon.
### Examples:
`mod.class=com.examplemod.ExampleMod`  
`mod.class=com.examplemod.ExampleMod1;com.examplemod.ExampleMod2`
## Mod Classes
A mod class must be a non-abstract class with an empty constructor that implements the `IMod` interface. Further details of the mod class are marked with annotations read at runtime. Some notable annotations are:
* `Mod` - Specifies more detailed information about an individual mod.
* `ModInstance` - Must be put on a static non-final field that will receive an instance of the mod when it is mounted.
* `ModOnMount` - Must be put on a non-static method to be called when the mod is constructed and mounted.
* `ModOnPreInit` - Must be put on a non-static method to be called during mod pre-initialization.
* `ModOnInit` - Must be put on a non-static method to be called during mod initialization.
* `ModOnUnmount` - Must be put on a non-static method to be called before a mod is unmounted.