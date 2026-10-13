# Version 1.0.5 verification

Tested on October 13, 2026 with Java 21, Minecraft 1.21.1, NeoForge 21.1.248,
Reliquified Twilight Forest 0.5.3, Relics 0.12.8, Twilight Forest 4.8.3345,
Curios 9.5.1, OctoLib 0.6.2, and Architectury 13.0.11.

## Cause and fix

The add-on already marks its rendering methods `@OnlyIn(Dist.CLIENT)`, but
its item classes also implement a legacy rendering interface. The compatibility
mod rewrites that interface to `LegacyRenderableCurio`, which extends the current
Relics renderer and exposes client types. NeoForge's event bus reflects item
supertypes during automatic subscriber registration. On a dedicated server,
reflection on that interface resolves absent client types and fails loading.

Version 1.0.4 reproduced a fatal `PoseStack` invalid-distribution error in the
dedicated-server test. The reported `LayerDefinition` error refers to another
signature on the same interface.

The coremod now attaches `@OnlyIn(value = Dist.CLIENT,
_interface = LegacyRenderableCurio.class)` to the four implementing classes:
Deer Antler, Lich Crown, Minotaur Hoof, and Scaled Cloak. NeoForge's
`RuntimeDistCleaner` runs after the coremod and removes this interface only on
the dedicated server. The original client rendering methods are preserved.

## Automated bytecode checks

Run `./verify.ps1` from PowerShell 7. The existing build scripts use local JAR
paths under the CurseForge installation; adjust them for another machine.

- All 87 add-on classes are inspected; 26 are transformed.
- 1,343 Relics/bridge member references resolve, including nine redirected
  legacy superclass calls.
- The actual JavaScript coremod executes through NeoForge's scripting engine.
- The actual NeoForge `RuntimeDistCleaner` is tested on CLIENT and
  DEDICATED_SERVER for all four renderer items. The client retains its
  interfaces and methods; the server loses the renderer interface and all
  method signatures containing Minecraft client or Blaze3D types.
- This regression check fails on the old 1.0.4 JAR with
  `Dedicated server loads renderer interface ... DeerAntlerItem`.
- Ride Along's activation mixin remains registered only on the client.

## Dedicated-server test

An isolated production server profile under `build/server-regression` uses
the dependency versions above, binds to `127.0.0.1:25576`, and has a disposable
world. Its libraries were copied from the existing local NeoForge test server;
the dependency JARs are not distributed in this repository or the release.
Use the normal NeoForge Java 21 server launch command with `nogui` from this
profile after accepting Minecraft's EULA.

The 1.0.5 server loaded the mods, generated its world, and reached:

```text
Done (15.848s)! For help, type "help"
```

The debug log confirms removal of `LegacyRenderableCurio` from all four
implementing item classes. All four affected relics were also spawned as item
entities through server commands, followed by `save-all flush` and a graceful
`stop`; item creation and world saving completed successfully.
Existing nonfatal client-mixin discovery warnings
from dependencies are outside this patch. The checks verify loading and side
separation; they do not simulate player ability usage or visually inspect models.
