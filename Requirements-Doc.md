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

## Conclusions & Recommendations