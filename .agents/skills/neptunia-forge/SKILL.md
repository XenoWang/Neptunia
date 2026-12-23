---
name: neptunia-forge
description: Maintain the Neptunia Forge mod's goddess state, HUD, disks, recipes and assets. Use when tracing a gameplay change between server state, client rendering and mod resources.
---

# Neptunia Forge

For a gameplay change, start with the matching entry in the [mod documentation](../../../docs/README.md). Use the [development guide](../../../docs/development.md) for network and save paths. Match API details to the Minecraft and Forge versions in [gradle.properties](../../../gradle.properties).

- For goddess selection, transformation or expiry, trace the server-side state change through synchronization to the HUD. Evaluate death, reconnect or restart only where the change affects that lifecycle. The [character and UI guide](../../../docs/client.md) covers client assets and layout.
- For disk and JEI behavior, distinguish recipe registration from visibility in the recipe book or JEI. See the [disk guide](../../../docs/disks.md).
- For texture and model edits, use the relevant [art tooling notes](../../../docs/art-tools.md). When present, the local `AI_Skills/Pitfall/ThingsShouldBeAvoided.md` indexes prior state, integration and asset failures.
