# Table of Contents  
- [Portal Setup](#portal-setup)  
- [Level Trigger Setup](#level-trigger-setup)  
- [Portal Gun Setup](#portal-gun-setup)  

# Portal Setup

**Note!! When placing portals against a wall, place the panel NOT THE PORTAL against the wall! It's due to some Z-fighting thing I'm not exactly sure why?**

Portals need to be in pairs in order to work, obviously! Drag 2 portals into the game world. 

New portals will look like this. Don't be too intimidated by the unassuming textures. <br/>
<img width="535" height="726" alt="Screenshot 2025-11-23 000930" src="https://github.com/user-attachments/assets/f13a483e-8024-4b26-b302-c3a22beb73a6" /><br/>

In the details panel of said portal, you'll find the Portal Setup and the Is Portal For Gun categories:<br/>
<img width="479" height="245" alt="Screenshot 2025-11-23 001328" src="https://github.com/user-attachments/assets/f3f09f25-2f13-4b83-a401-fc64ff1f506d" /><br/>
**Portal Setup**
1. Point the Exit Portal to the destination portal.
2. Panel colour: Colour of the portal's panel. 
3. Frame colour: Colour of the portal's noisy border. The colours don't correspond to the exit portal, meaning you have the freedom to colour them however you wish!
4. Is Panel Hidden: By default, panels are not hidden unless you'd like them against a wall.
5. Is Portal Default Hidden: If you'd like the portals to show on level load because by default, the portals are hidden to reduce lag.<br/><br/>

**Is Portal For Gun?**
1. Is Portal For Gun?: Set to true if you'd like to link this portal to a portal gun.
2. BP Portal Gun: If (6) is set to true, select the portal gun to link this portal to.

# Level Trigger Setup
Level Triggers deactivate portals and/or destroys the cube if it exists in the world.

In the details panel, change these values to whatever you need: <br/>
<img width="506" height="297" alt="image" src="https://github.com/user-attachments/assets/6f78afc7-4750-411d-8af5-0599889f9bf3" />


**Setup**
1. Type Of Trigger: Use Enter for level start, Exit for level end. Enter activates portals, Exit deactivates them. Simple!
2. Just Spawn Portals?: Set to true if you'd like it to only spawn portals not deactivate other portals. Useful for when you're putting triggers inside a level without the need to deactivate any portals.
3. Has Portal Gun?: Set to true if you'd like to detach the picked up portal gun. It'll teleport back to its original transform in the world.<br/><br/>

**Just Spawn Portals?**
1. Portals to Spawn: Add all the portals within the level that you'd like to activate automatically. Note: The portals have to be in the world!<br/><br/>

**Has Cube Spawner?**
1. Has Cube Spawner?: If a cube spawner exists in the level, set to true. This destroys the spawned in cube when player walks through.
2. BP Cube Spawner: Set this to the cube spawner in the level.

**Portal Gun**
1. BP Gun Ref: Select the gun in the world. 

# Portal Gun Setup
The portal gun is optional. Portals will work without the gun. However, the gun is an exit portal-only gun! Which means you need to tie it to an existing portal for it to work. This is due to meet the requirements of the ICA. You need to hold down E or LMB to spawn portals in intervals. <br/>
<img width="512" height="248" alt="image" src="https://github.com/user-attachments/assets/186da6b2-f887-4918-a1dc-2c64b7c4b71a" />

**Gun Setup**
1. Player Character: Link this to your player character blueprint!
2. Exit Portal: Link this to an existing exit portal.
3. Gun Socket: If your character's skeleton has its own gun socket, rename this to your socket.
4. Interval in Seconds: Change this if you'd like a custom spawning interval.<br/><br/>

**Portal Setup**
Same as [Portal Setup](#portal-setup) but for the portal the gun will spawn.
