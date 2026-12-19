# Native Bait casting flow checks

Run from the repository root:

```powershell
dotnet run --project Tests/NativeBait/NativeBait.Tests.csproj -c Debug
```

This isolated .NET 10 console project links the actual `MultiLineFishingSystem.cs`
and `FishingRodBagAmmo.Patches.cs`. It has no game installation, package, deployment,
or production-project reference. A failed assertion produces exit code 1.

The 23 checks cover free and paid casts with two, three, and ten lines. They exercise
bag consumption, changes to Native Bait, missing generated bait, failed checks at
each casting stage, and isolation between attacks. With Native Bait active, an
earlier prefix can complete a single cast or cancel either type of cast. A different
item cannot authorize free additional lines. The burst checks execute the production
loop and observe its reservation and marker calls.

`GameStubs.cs` supplies boundary doubles. It does not copy the casting implementation.
The PoV adapter returns controlled contract states. The physical reservation boundary
records requested amounts, and the test explicitly accounts for the first bait that
vanilla `UseAmmo` consumes before the burst. This does not test actual inventory
removal, bag serialization, or the PoV reflection/IL/active-patch validation.

`MultiLineFishingFloat.cs` is not linked. Its Unity marker lifecycle, projectile-to-float
handoff, ZDO free-bait replication, return/refund handling, ownership transfer, and
destruction require separate original-runtime and gameplay checks. Harmony attributes
are doubles here; the ammo Prefix is invoked through reflection after supplying the
incoming values. Actual HarmonyX ordering and `__runOriginal` behavior also require the
separate Mono probe. These tests do not establish multiplayer compatibility.
