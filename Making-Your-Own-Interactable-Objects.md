This page is a tutorial for you to set up your own set of spawners, mainly to spawn the cube via the CubeSpawner actor, and spawning portals.
As you may have noticed, the release doesn't include the interactables such as buttons as they're already in the template given to us. All you have to do is rather simple; events! 

### Spawning Cubes
<img width="560" height="187" alt="image" src="https://github.com/user-attachments/assets/1c39bb1c-8717-49f4-b277-5b214680afe4" /><br/>
1. In your button, create an instance-editable variable and set it to the BP_CubeSpawner actor.
2. Then just call the Spawn Cube event to spawn a cube, and Destroy Cube event to delete the cube!
3. Do note that you can only spawn ONE cube at a time, meaning the previous cube (if any) will be destroyed upon spawn.

### Spawning Portals
Please note that you can only spawn one portal at a time (like the cube), only because it's linked to one portal. This is due to the limitations of the interaction system Ant made.
1. To spawn a portal, in your portal spawner (such as a gun), create an instance-editable variable and set it to the BP_Gun Actor. Yes you must have this in the world somewhere hidden even if you don't want to specifically use it. I know this is not the optimal setup but it was the best way I could do it at the time of creation and I don't think I've the time to redesign it.
2. Then call the SpawnPortalEvent from the variable. 
3. If you have a line trace, insert the hit result's transform into the event. Otherwise, put your own transform into the event. Do remember not to mess with the scale (Unless you really need that).

An example of spawning portals. Here I used my own algorithm to validate a surface before spawning a portal. In hindsight, I could've put this function inside the event as well but that is up to you to change it.
<img width="1337" height="465" alt="image" src="https://github.com/user-attachments/assets/38c2aa8d-dcc6-488b-9844-3769d007a5e6" />


