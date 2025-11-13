### Unreleased v0.12.1111
1. Portal gun now spawns in X intervals.
2. Linked portal's render target now updates when new portals are placed via the portal gun.
3. Portal gun can only spawn one portal at a time, existing portals spawned will be removed with a neat scale down animation.
4. Other physics-enabled actors are now able to interact with portals, with their velocity kept.
5. An object spawner has been added to spawn other physics-enabled actors.

### Unreleased v0.11.0611
1. Portal gun now detects if a surface has space before spawning a portal on that aimed location.
2. Added a custom collision channel (PortalPassthrough). This allows players to pass through walls that inherit this channel when they walk through a portal placed against this wall.