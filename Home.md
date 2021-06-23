Welcome to the R09521715 & R09521616 \\ICG2021_ProjectC wiki!

Asset link: https://drive.google.com/drive/folders/1HlxvpeCW5GdyyHuoQTJ0BgNGPXx7cC3S?usp=sharing

# Contents 

***


## **Major Functions**
* Crane Model and Physics: 
Crane motion is modelled according to the FBX model, with limitations on the movement of the hook and trolley 
implemented to prevent glitching behavior.   

* Key Board (Operations) Control:
W (outwards) and S (inwards) keys are for moving the trolley along the jib. 
Q (pull) and E (lower) keys are for the hook operations. 
A (anti-clockwise) and D (clockwise) is used for rotating the jib with the axis at the top of the tower. 
Space is used for attaching and detaching items. 
C is used for changing between first, third and free camera views. 

* Lifting Task: 
A staging area is set up with a simple box collider that detects successful placement of detached objects, 
the objects will turn green when dropped in the staging area.   

![](https://github.com/ASeau/ICG2021_Proj_B/blob/main/Reportpics/box_collider.PNG)

***

## **Additional works** 
* Scene Rendering:
Additional 3D assets are imported to supplement the scene. 

![](https://github.com/ASeau/ICG2021_Proj_B/blob/main/Reportpics/completescene.PNG)

* Collision detection:
If the lifted object collided with the surrounding buildings, the buildings will be destroyed.  

![](https://github.com/ASeau/ICG2021_Proj_B/blob/main/Reportpics/collisiondestroy.gif)

* Lifting task placement notification 
When the object is successfully placed, a console message "object placed" will be displayed. 

![](https://github.com/ASeau/ICG2021_Proj_B/blob/main/Reportpics/liftingtask.gif)

* Camera Changing 
The camera perspective can be changed to first, third and free camera view using the C key.

![](https://github.com/ASeau/ICG2021_Proj_B/blob/main/Reportpics/camerachange.gif)
  
***


## **Team Work Division and Code snippets** 

_R09521715 **Seau Chen Houng**_: 
* Crane Model and Physics
* Lifting Task and placement notification 

***

_R09521616 **Jiawen Yu**_:
* Crane Model and Physics 
* Scene Rendering
* Collision Detection 
* Free Camera
* Camera changing 
