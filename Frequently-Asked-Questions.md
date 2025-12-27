**1. Why did you make a complicated plugin?** <br/>
Honestly I have no idea what went through my mind but I think it came out rather neat, except for the bugs that I'm unable to solve with my limited understanding of Unreal.<br/>

**2. My cube doesn't get attached to the character properly when picked up.** <br/>
I know but I'm unable to solve it at this time. Apologies. If you know how to do it, read my source code then send me a text on discord! <br/>

**3. I can't use buttons when I have the portal gun equipped.** <br/>
Yes unfortunately that's one of the few limitations that comes with the interaction system by Ant. It's out of my control, therefore, I've made the BP_LevelTrigger to detach and drop the gun to its original spot. The caveat is you have to use this BP_Gun's actor (You can modify the mesh if you want) to get the trigger to work. You can find its set up in [this page](https://github.com/isntpythonasnake/Gateweaver-UE5/wiki/Setting-Up#level-trigger-setup). <br/>

**4. Your levels had a different third person camera setup. How did you do that?** <br/>
By doing [these steps at the bottom of the page](https://github.com/isntpythonasnake/Gateweaver-UE5/wiki/Configure-Your-Project#enable-camera-rotation--allow-walking-off-edge-)! <br/>

**5. The cube doesn't seem to be teleporting through the portal consistently. Is it a bug?** <br/>
Unfortunately I forgot to account for cube sizes... You can manually fix this by moving the DestinationTP arrow, within BP_Portal, a little bit forward away from the portal's surface. <br/>

**6. I'm a lecturer. How would I grade this assignment?** <br/>
Probably a placement opportunity would be better than a grade. :) <br/>

**7. How do I contact you?** <br/>
I'm always available on discord! _@ninya.dev_ <br/>