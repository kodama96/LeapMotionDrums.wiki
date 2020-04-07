[Click here for the developer diary which includes more pictures, references and explanations](https://github.com/kodama96/LeapMotionDrums/wiki/Developer-Diary)

## Purpose of the application
The application is a drum-kit simulator to be used with the Leap Motion Controller. I took inspiration from games such as Rockband and Guitar Hero for the game element in that colour-coded blocks are spawned that correlate to colours on the drums. The blocks move down a backboard and when they reach the end the player should hit the correct drum. There are three different levels to give the player an easier or more challenging time depending on the difficulty they choose. There is also a freestyle game type where the player can play any rhythm they want on the drum-kit.

I played around with a couple of different way in which the user can  interact with the drum kit. These include have a pair of drum sticks anchored to the players hands. I decided against this design type for the final product as I felt the sticks weren't responsive enough to play the drums. The other interaction for the drum kit I used, and used for the final submission, was the capsule hands that are included in the Leap Motion Controller Core Assets package. I found these extremely responsive and it also gave the player the ability to hit multiple drums at once by tapping different fingers on different drums.

The design for the main menu is very simple. It has three interactive buttons that the user touches and they load the scene of choice. I researched other UI options that the Leap Motion Controller has available. One of these was the Leap Motion handWAVE package that tracks hand movements and watches for gestures. I was considering implementing a gesture such as the user clapping their hands together to start the game. Unfortunately, this package is deprecated and is not supported on the Leap Motion v4 (Orion) that I was using to develop my application on. I've been trying to develop my own gesture recognition for the clapping motion but so far am unsuccessful.

I'm also trying to implement a gesture where the user circles their finger and the volume is increased or decreased depending on which direction they go. I may not have time for this however as the project in nearing the submission date.

## Gestures identified as appropriate for this application.
### Playing the drums
The gestures that I used for interacting with the drums in the application are the movement  of each hand to simulate hitting the drums. The Leap Motion controller tracks the users hands and when they hit each drum, a sound clip is played. I used a script included in the Leap Motion Controller Core assets pack called Interaction Behaviour that allows the user to interact with mesh colliders in the application. I then wrote a script for the drum kit to play a specific sound upon collision. This simulates the playing of a real drum kit.

### Main Menu
The main menu detects two gestures that the user can make. When the user makes a certain unique gesture, the freestyle game mode is loaded. When they make another unique gesture, a sub-menu is loaded that prompts the user to choose between three different difficulty levels.

These gestures are recognised by the Extended Finger Detector script from the Leap Motion Orion Core Asset pack. It can be used to detect which fingers the user has extended and which it does not have extended. I customised this to detect a certain gesture for the user to make. 

### Sub-Menu
For the difficulty sub-menu, I decided to use a different gesture-based system. Instead of the user making a certain gesture, they point their finger to a certain area of the screen. I used the Finger Direction Detector script from the Leap Motion Core assets pack. 

### In-Game Navigation
I implemented a similar gesture-based navigation system as the main menu for in-game. The user can make a certain unique gesture to exit to main menu and go to the next/previous difficulty level.


## Hardware used in creating the application
The hardware used for the application was a Leap Motion Controller and a laptop. The Leap Motion Controller is a small USB device that is designed to be plugged into a desktop or laptop. It supports hand and finger motions as inputs but requires no physical touching  of the device. It observes a distance of about a metre using two monochramatic IR cameras and three infrared LEDs. The device can also be mounted onto a virtual reality headset.

https://en.wikipedia.org/wiki/Leap_Motion
http://blog.leapmotion.com/hardware-to-software-how-does-the-leap-motion-controller-work/

Similar types of hardware to the Leap Motion Controller include the Kinect, which is designed by Microsoft to be used with the XBOX ONE. The Kinect is much more powerful than the Leap Motion Controller and is mostly used for console gaming and fitness purposes. It has full and partial skeletal tracking, depth sensing and audio tracking. It also has a heart sensor and can track up to 6 users at a time. It is physically much larger than the Leap Motion controller making it less portable. It also has a less accurate sensor when compared to the Leap Motion Controller.

The SoftKinetic is another similar product to the Leap Motion Controller. These have two different sensor types, one for short range hand tracking and another for long range, full-body tracking. This is a more costly alternative however.

## Architecture for the solution
I designed the application to be easily navigated. From the main menu, there is two options for the user. The first is to go to the freestyle mode and the other is to go to the drum hero mode. When the user chooses the drum hero mode, a sub-menu is loaded that then gives the user the choice of three difficulty settings.

From any of the in-game modes and difficulties, the user can make a certain gesture that returns them to the main menu. In the drum-hero mode, the user also has the ability to go to the next or previous difficulty depending on what difficulty setting they are currently on.

### Navigation system

* Blue arrows: gesture to go into game mode or sub-menu
* Black arrows: gesture to return to main menu
* Orange arrows: Finger direction is detected for difficulty setting


![appstructure](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(42).png)

### Outline of user/Leap Motion Controller/computer interaction

![ulmcc](https://github.com/kodama96/LeapMotionDrums/blob/master/picture/Screenshot%20(43).png)

### Hardware
* Leap Motion Controller
* Laptop

### Programs
* Unity 2018.2.9f1
* Leap Motion Orion 4.0.0

### Libraries and Packages
* Leap Motion Core Assets 4.4.0
* Leap Motion Interaction Engine 1.2.0
* iTween by PixelPlacement (used for animating blocks)


## Conclusions & Recommendations
In conclusion, I really enjoyed using the Leap Motion Controller for this project. I found it extremely responsive most of the time and the scripts included in the Core assets pack helped a lot when it came to having resources for gestures that I wanted to make such as hitting the drums, using gestures for scene navigation and for finger direction which I used in the sub-menu. One feature that I implemented but ultimately decided to remove was anchoring a pair of drum sticks to the users hands as I found that the game was much more responsive while using the hands prefabs included in the assets pack.

As I was using the newest version released by Leap Motion, Orion, which is still in beta mode, there was a lot of previous included features that were now deprecated. These included things such as swiping the screen and pinching objects that I would have liked to implement.

I also had considerable trouble in getting started on the project initially as the Leap Motion is not compatible with Unity on Mac. I got around this by using an old windows laptop I had but ran into more problems as I had a version of Windows 10 installed in which certain changes had to be made when installing the Leap Motion software. When I figured this all out, however, it was smooth sailing and I really enjoyed developing with the Leap Motion and Unity and I'm happy with the outcome of the game.

For future development, there are a few features that I did not have time to implement. These include adding a recording functionality for the freestyle game mode in which the user can make a gesture and start recording the beat they play. Then some playback functionality to heard back the beats.

I also was unable to implement a score system due to time limitations. I was hoping to detect when the cube GameObject was destroyed and compare that against when the user hit the drum and add increase a score if they hit it at the correct time.

I'd also like to have a backing track play instead of the sounds made by the user when hitting the drums. This would make the game more similar to Guitar Hero and Rockband which I based my game off.

