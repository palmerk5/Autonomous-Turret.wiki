Welcome to the Autonomous-Turret wiki!

Here is a complete guide to creating your own Autonomous Face Tracking Turret. After completing this guide you will have a turret that aims itself at a face and begins to fire. 

What you will need:
- One Arduino Uno
- One Raspberry Pi
- One Breadboard
- Two Servos
- One LED
- One Web Cam
- Wires
- One Weapon (a toy gun)

To Start:

Build the circuits found in the resources section for the Arduino and the Raspberry Pi. The Arduino circuit diagram is named https://github.com/palmerk5/Autonomous-Turret/blob/master/3EAC0DCA-AA27-4DDF-A3CC-D979320038B5.png. The Raspberry Pi circuit diagram is named (insert name). The Raspberry Pi controls the Servos that control the motion of the gun as well as the webcam. Notice how the Arduino and Raspberry Pi are connected. The Raspberry Pi is also responsible for sending a signal to the Arduino. The Arduino uses that signal from the Raspberry Pi to control the operation of the gun.

The Software:

Upload the code for the face tracking software to the Raspberry Pi found in the resources section titled runFanBot.py & runFanBoy.py. This is what controls the Servos and sends a signal to the Arduino when a face is spotted. Now download the file for the Arduino named GroupProject.ino. Upload the code to the Arduino, this is responsible for taking in the signal from the Raspberry Pi, interpreting it, and sending the power to the gun when necessary. 


That's it! You should now have a working final project. 

Here is a demonstration of the final product:

https://youtu.be/mZFFlayDfBg