There are several things you need to do **BEFORE IMPORTING THE PLUGIN** to get the portals to work correctly. It shouldn't clash with your existing setup, except maybe the portal gun's hand socket might be redundant if you have that already.

### **Collision & Trace Channels** <br/>
You need to make these channels in your project settings for dynamic objects and pawns to be able to walk through portals placed against walls.
1. Go to Edit -> Project Settings -> Under the Engine tab on the left, click on Collision. 
2. Add these entries into the Collision and Trace channels. **Note: They have to be the exact same names and are case sensitive.**
3. **IMPORTANT NOTE!!!!!** To place portals against any wall, that wall needs to have its collision preset set to Custom and object type to PortalPassthrough!
<img width="779" height="336" alt="image" src="https://github.com/user-attachments/assets/e2467a11-5761-469d-8f41-f72e873ab12e" />
<br/>
<br/>

### **Portal Gun Socket** <br/>
The player has to have a socket in its skeletal mesh to hold the portal gun.
1. Open the BP_GAD2010 blueprint.
2. In the details panel, under the Mesh category, double click on the Skeletal Mesh to open it.
3. Pick a limb you'd like to use, typically you'd use the right hand. Search for "Hand" in the skeleton and click on the hand you'd like.
4. Right-click the Hand bone and choose Add Socket. Name it as "weapon_socket". You can name it whatever you like but you'd have to change the instance editable variable value on the BP_Gun as well.
5. Rotate and adjust the position of the socket if you'd like.
6. Save and close the skeleton window.
<img width="1134" height="440" alt="image" src="https://github.com/user-attachments/assets/1d3e9b2d-5ed9-40cf-9996-19094d8ee509" />
<br/>
<br/>

### **Clip Plane** <br/>
Important! Without this setting, the render target will clip into the portal surface and it'll look distorted. 
1. Go to Edit -> Project Settings -> Search for "clip plane".
2. Change Near Clip Plane to 0.1
3. Check the Support Global Clip Plane
4. Restart your editor.
<img width="753" height="317" alt="Screenshot 2025-12-14 171842" src="https://github.com/user-attachments/assets/32b97f26-b64c-4cf3-a6eb-f7a3b28c8e46" />
<br/>
<br/>

### **Enable Camera Rotation & Allow Walking Off Edge** <br/>
Optional: The template by default doesn't have camera functionality built in so this might be a good set of options to enable for your own project too!

<ins>Walk off Edges</ins>
1. In BP_GAD2010, click on Character Movement in the Components panel, type "edge" in the details panel -> Check Can walk off ledges.
<img width="396" height="202" alt="image" src="https://github.com/user-attachments/assets/0dd4237c-993c-4e4e-b3cb-a103a1dc7cda" />
<br/><br/>

<ins>Camera Rotation</ins>
1. In the BP_GAD2010, click on the SpringArm. On the Camera Settings in the Details Panel, check Use Pawn Control Rotaion
2. Create new Input Action -> Name it as "IA_Look".
3. In it, change Value Type to Axis2D (Vector2D).
4. Save and close.
5. In IMC_GAD2010 -> Add the new input action.
6. Set input as Mouse XY 2D-Axis.
7. Set modifier to Negate.
8. In BP_GAD2010, follow this blueprint below. (Note: split the Action Value struct): 
<img width="1005" height="343" alt="image" src="https://github.com/user-attachments/assets/45746c41-135c-4ef1-9614-1c7b0dead332" />

### **Persistent Actor** <br/>
Note! You need this BP_PersistentActor placed in the world for crosshairs to function on the portal gun! This file is conveniently located in the Actors folder within the plugin. Just drag and drop into the world, anywhere.