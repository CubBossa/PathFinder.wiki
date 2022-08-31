## What is NBO and how does it work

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
It can be understood as an alias. As you can see in the example above, Sound Objects are declared with `Sound{attributes...}`. To make sure, that the applications can interpret the sound as an actual code object, you have to tell it which Sound is meant. This has to be done with an import.

## Which objects are possible?

In context of this plugin, the following imports are valid, where the alias after "with" can be named however you like:
```
<with ActionBar as de.cubbossa.pathfinder.serializedeffects.effects.ActionBarPlayer>
<with Cooldown as de.cubbossa.pathfinder.serializedeffects.effects.Cooldown>
<with EffectPlayer as de.cubbossa.pathfinder.serializedeffects.effects.EffectPlayer>
<with Message as de.cubbossa.pathfinder.serializedeffects.effects.MessagePlayer>
<with ParticleLine as de.cubbossa.pathfinder.serializedeffects.effects.ParticleLinePlayer>
<with Particle as de.cubbossa.pathfinder.serializedeffects.effects.ParticlePlayer>
<with ResetActionBar as de.cubbossa.pathfinder.serializedeffects.effects.ResetActionBar>
<with ResetTitle as de.cubbossa.pathfinder.serializedeffects.effects.ResetTitle>
<with Sound as de.cubbossa.pathfinder.serializedeffects.effects.SoundPlayer>
<with Title as de.cubbossa.pathfinder.serializedeffects.effects.TitlePlayer>
<with WorldEffect as de.cubbossa.pathfinder.serializedeffects.effects.WorldEffectPlayer>
```

Each of these objects plays an effect to a player. For example, the Message object will send the player a certain message. Which message to send has to be defined as parameter, like so: `Message{text: '<green>You have been notified about something.</green>'}`

Here are all types of effect players with their parameters explained:

Type | Example
--- | ---
x | y

## And now?

The names of some view effects are reserved for the plugins use. For example, the effect 'discover' will always be called when a player discoveres a discoverable location ingame. You can now change everything so that the discovering has the effect that appeals most to you.