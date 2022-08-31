# Modify the Effects.nbo File

.nbo files are made to serialize and deserialize objects which stand in relation to each other.
It is pretty similar to JSON and NBT and stands, almost like NBT, for "Named Binary Objects".

```
sound := Sound{
  sound: "minecraft:entity.firework_rocket.blast", 
  volume: 1f, 
  pitch: 1f
}

effect := Effect{
    particles: [...]
    sounds: [
      &sound, # <---- reference to previously declared sound object
      Sound{sound: "minecraft:entity.firework_rocket.blast", volume: 0.5f, pitch: 1.4f}
    ]
}
```

The structure of the file divides into includes, imports and objects. It is important to keep in mind, that the files are interpreted and read from top to bottom. It is not possible to access an object, that has not yet been declared.

Includes are references to other files, which are loaded first and whose results are therefore loaded. This means, you can reference any object, that you declared in an included file. This also accounts for imports. You can move all your imports to an imports.nbo file and start each other file with `<includes imports.nbo>`.

Imports are formatted like here: `<with someShortName as some.pretty.long.package.and.class.name>`.
It can be understood as an alias