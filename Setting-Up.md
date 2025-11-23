# Portal Setup

**Note!! When placing portals against a wall, place the panel NOT THE PORTAL against the wall! It's due to some Z-fighting thing I'm not exactly sure why?**

Portals need to be in pairs in order to work, obviously! Drag 2 portals into the game world. In the details panel of each portal, select the Exit Portal as the other portal. This will automatically teleport the player to the other portal when they step into one.

New portals will look like this. Don't be too intimidated by the unassuming textures. <br/>
<img width="535" height="726" alt="Screenshot 2025-11-23 000930" src="https://github.com/user-attachments/assets/f13a483e-8024-4b26-b302-c3a22beb73a6" /><br/>

In the details panel of said portal, you'll find the Portal Setup and the Is Portal For Gun categories:<br/>
<img width="479" height="245" alt="Screenshot 2025-11-23 001328" src="https://github.com/user-attachments/assets/f3f09f25-2f13-4b83-a401-fc64ff1f506d" /><br/>
1. Point the Exit Portal to the destination portal.
2. Panel colour: Colour of the portal's panel. 
3. Frame colour: Colour of the portal's noisy border. The colours don't correspond to the exit portal, meaning you have the freedom to colour them however you wish!
4. Is Panel Hidden: By default, panels are not hidden unless you'd like them against a wall.
5. Is Portal Default Hidden: If you'd like the portals to show on level load because by default, the portals are hidden to reduce lag.
6. Is Portal For Gun?: Set to true if you'd like to link this portal to a portal gun.
7. BP Portal Gun: If (6) is set to true, select the portal gun to link this portal to.