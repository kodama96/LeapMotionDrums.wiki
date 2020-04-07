# Developer Diary
## Getting the Leap Motion Controller working with Unity3D
Getting the Leap Motion Controller up and running with Unity3D was the first thing that I had to do. 
I had to download three things from the Leap Motion developer website:
* The Leap Motion V4 (Orion) SDK https://developer.leapmotion.com/setup/desktop 
* The Unity Core Assets (4.4.0) SDK https://developer.leapmotion.com/unity#5436356
* The Leap Motion Interaction Engine (1.2.0)


I then installed the Leap Motion SDK and successfully got it running on my laptop.



After this, I created a blank Unity3D project and imported the Core Assets and Interaction Engine into the project.
I followed a tutorial to get some very basic in-game movement working with the Leap Motion controller.



[Tutorial used for getting Leap Motion working with Unity3d](https://www.youtube.com/watch?v=8KeZxfPh8TE)


## Building the game
I created three objects in the game and assigned a sound to play upon collision. These act as a foundation for the drum-kit to be built on

![drum1](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(3).png)

[This tutorial was used for playing a sound upon collision](https://www.youtube.com/watch?v=yE0JdtVTnVk)

[A short video for progress at this stage in the project can be found here](https://github.com/kodama96/LeapMotionDrums/blob/master/video/drum1.mp4)

Next, I created a few more game objects and added sound on collision to map out the full drum-kit.

The Interaction Behaviour script in the Leap Motion Orion Core assets pack allowed the virtual hand to interact with the drums and make a sound upon collision to the mesh collider. 

![drum2](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(4).png)

I then followed a tutorial to create a drum-kit using Blender, an open source program for creating 3D models. I exported the drum kit models and replaced my previous models with the ones created in Blender

![drum3](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(8).png)

Blender: https://www.blender.org/


[Tutorial for using Blender:](https://www.youtube.com/watch?v=2COC-qdjnBE&list=TLPQMjMwMzIwMjDv5M1OXsObcA&index=2)

At this stage, I have a working drum-kit but no other functionality.

A few things I want to implement next are
* Recording functionality to record beats made
* Replace hand models with drum sticks
* Change background
* Implement some sort of menu system


### Materials
I added some materials to the drums in unity to make them look a bit better and created prefabs of each drum/cymbal
![drum4](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(9).png)

[A video for progress at this stage can be found here:](https://github.com/kodama96/LeapMotionDrums/blob/master/video/drum2.mp4)

## Updating Drum kit and making mesh collider

![drum10](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(10).png)

I rearranged the drum-kit to make it easier to interact with while using the Leap Motion Controller.

I also went back into blender and created some custom mesh collider shapes for each drum/cymbal as the ones supplied by Unity3D didn't really work for what I want them for.

I added some code in my drum script to randomise the pitch of the drums between two variables to make them sound a bit better and less monotonous when their played.

`source.pitch = Random.Range(0.8f, 1.2f);`

I'm now pretty happy with the layout of the drums and I'm going to move onto a menu and some other functionality

## Menu

![menu1](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(11).png)

I created a new scene and added some object to act as buttons on a menu. This is working but as I only have 1 other scene so far, the other two buttons are not functional yet. There's still a good bit of work to do to make it look better.

I used the SceneManagement API to load in the next scene when the button is pressed. 

` SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex + 1);`

![menu2](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/menu.png)

Added in a background image to menu, some header text and changed material on buttons.

## Updated Menu
I decided to change around how the menu system works. Instead of the user changing scene by pressing a button, I added in two different gestures by using the Extended Finger Detector script from the Leap Motion Orion Core assets pack in which the user can choose from.

I also added gesture based navigation controls into the in-game modes. The user can escape to the main menu by using a gesture and can change to previous/next Drum Hero difficulties using different gestures.

[Video I used to learn Extended Finger Detector script](https://www.youtube.com/watch?v=HDMHyMYNEkA)

![menu](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(40).png)

If the user uses the gesture to go into the Drum Hero game mode, a sub-menu appears that gives the choice of three different difficulty levels. 

Instead of using the same gesture based decision making as the main menu, I used the Finger Direction Detection script from the Leap Motion Orion Core assets pack for the sub-menu. 

The user points their finger towards the difficulty level in which they want to play.

[Video I used to learn Finger Direction Detector script](https://www.youtube.com/watch?v=E3UwBlXPNf0)

![submenu](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(39).png)

## Background of drums scene

![drums_6](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(14).png)

Changed the texture of the plane and added another plane as a background for the drums scene. May change it again later to a proper 3D scene but this will do for now

[Free asset materials used for background](https://assetstore.unity.com/packages/2d/textures-materials/prototype-materials-pack-65136)

[A video for progress of this change can be found here](https://github.com/kodama96/LeapMotionDrums/blob/master/video/drumvideo3.mp4)

## Drum Hero Scene
This scene contains the main game format which is inspired by Guitar Hero and Rockband. There are colour-coded blocks which correspond to the colour on the drum skin which are spawned by a string that tells the player which drum to hit and when. I also added a trail render to each cube spawned to make it look better.

An example of a drum transcript written in this string form is a simple 4/4 rhythm like this:

![4/4beat](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/4_4beat.png)

1 = cube spawns, 0 = No cube is spawned


> Hi-hat: 1111111111111111

> Snare : 0010001000100010

> Bass  : 1010101010101010


## Different Difficulties

I created 3 different difficulty levels for the player to choose from. 

[I used this video for block spawners](https://www.youtube.com/watch?v=c4By5083_Rw)

### Easy Difficulty

![easymode](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/easymode.png)

In this difficulty, only 3 drums are active and only 3 different types of blocks spawn. The speed is also slow to give the player more time to react. 

### Medium Difficulty

 ![mediummode](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/mediummode.png)

I made 5 drums and block spawns active for this level and increased the speed slightly

### Hard Difficulty

![hardmode](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/hardmode.png)

In this difficulty, all seven drums and block spawns are made active and the speed in which they spawn is also increased.

### Freestyle Mode

![freestylemode](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/freestylemode.png)

For this mode, I got rid of the colour coded drums and block spawns. The player is free to play what they want on the drums


## Things to implemenent

I'm now coming up on the deadline for the project and have most of the main functionality I want but theres a few more things I'd like to add

* Add some more gestures, e.g. draw a circle to turn on/off volume, swipe finger in a straight line to go to a different scene.
* Add some particle system effect for when the indicator block get destroyed
* Ability to check if the drum was hit at the same time the indicator block reached the end of the backboard and implement a score system - I've been trying to figure this out but no success so far
* Add some music to menus
* Settings page


## Things I tried to implement but couldn't figure out in time/ Stuff for future development
* Recording functionality to record beats made


