**Welcome to the Autowalk-for-Google-VR-SDK-with-Unity wiki!**

This script moves your player automatically in the direction he is looking at. You can 
activate the autowalk function by pull the cardboard trigger, by define a threshold angle 
or combine both by selecting both of these options.
The threshold is an value in degree between 0° and 90°. So for example the threshold is 
30°, the player will move when he is looking 31° down to the bottom and he will not move 
when the player is looking 29° down to the bottom. This script can be easally configured
in the Unity Inspector. 

How to get started with this script?: 

1. Haven't the Google VR SDK yet, follow this guide https://developers.google.com/vr/unity/get-started
1. Import the example package, downloaded in step 1 (GoogleVRForUnity.unitypackage).
1. Load the GVRDemo scene.
1. Attach a Rigidbody to the "Player" GameObject.
1. Freeze X, Y and Z Rotation of the Rgidbody in the inspector. 
1. Attach a Capsule Collider to the "Player" GameObject.
1. Attach the Autowalk script to the "Player" GameObject.
1. Configure the Script in the insector for example: 
   - walk when triggered   = true 
   - speed                 = 3  
1. Make sure your ground have a collider on it. (Otherwise you will fall through it)
1. Start the scene and have fun! 
1. (See also the picture below and check out the demo project: http://bit.ly/2igHAK4)

![](https://github.com/JuppOtto/Autowalk-for-Google-VR-SDK-with-Unity/blob/master/config.png)
