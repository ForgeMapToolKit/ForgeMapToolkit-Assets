# Wave Generators — Advanced

## Binary serialization

`WaveGenerator.cs` serializes in this order:

```
TextureName    : null-terminated string
RampName       : null-terminated string
Position       : Vector3 (3× float32)
Rotation       : float32
Velocity       : Vector3 (3× float32)
LifetimeFirst  : float32
LifetimeSecond : float32
PeriodFirst    : float32
PeriodSecond   : float32
ScaleFirst     : float32
ScaleSecond    : float32
FrameCount     : float32
FrameRateFirst : float32
FrameRateSecond: float32
StripCount     : float32
```

Total fixed-size data: `68 bytes` (17× float32 / int32). The two null-terminated strings before it are variable length. The `Skip()` method confirms this:

```csharp
public static void Skip(BinaryReader Stream)
{
    Stream.SeekSkipNull();   // skip TextureName
    Stream.SeekSkipNull();   // skip RampName
    Stream.BaseStream.Position += 68;  // skip all floats
}
```

![Binary layout diagram](water/generators-binary.svg)

## Property ID caching

```csharp
propertyID = Shader.PropertyToID(TextureName + RampName);
```

On load, a Unity shader property ID is cached from the concatenation of both texture names. This is a performance optimization — `Shader.PropertyToID` is faster than string lookups at runtime. If you have generators sharing the same texture+ramp combination, they'll share the same `propertyID`.

## All fields are float32, not int

Note that `FrameCount`, `FrameRateFirst`, `FrameRateSecond`, and `StripCount` are all declared as `float`, not `int`:

```csharp
public float FrameCount;
public float FrameRateFirst;
public float FrameRateSecond;
public float StripCount;
```

When writing custom parsers, don't read these as integers — they serialize as IEEE 754 float32, even if their logical values are always whole numbers.

## Randomization model

The generator uses uniform random ranges for three properties:

- Lifetime: `random(LifetimeFirst, LifetimeSecond)` per sprite
- Period: `random(PeriodFirst, PeriodSecond)` between emissions
- Scale: `random(ScaleFirst, ScaleSecond)` per sprite

Each emitted sprite gets independently randomized values. This is done at the engine particle system level, not in the shader. The shader only handles rendering the resulting sprites.

## Velocity vs. Rotation

`Velocity` is a world-space 3D drift vector, not a per-axis rotation speed. It determines how spawned particles translate over time after emission. `Rotation` is the orientation of the emitter itself in the world — it likely affects the initial spawn direction or the sprite orientation, depending on the particle system implementation.

## What's in the map file vs. runtime

`WaveGenerator` data is part of the `.scmap` binary (saved/loaded per the Save/Load methods). The `propertyID` field is marked with `[System.Serializable]` but is computed at load time, not stored in the file — it's a runtime cache only.

## Count encoding

Wave generators are stored as a counted array in the scmap format. The count (uint32) precedes the generator block. To add or remove generators, update the count prefix accordingly — mismatches will corrupt the file or cause silent truncation.
