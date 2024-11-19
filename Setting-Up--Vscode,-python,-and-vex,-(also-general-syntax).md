INSTALLING VSCODE

Go to this link and download the version of vscode that fits your operating system!
https://code.visualstudio.com/download

once it is installed, open it and you should be greeted with a screen something like this:
![image](https://github.com/user-attachments/assets/44cfd8fa-62a4-4f72-828e-886b0a94ec2b)

click cntrl+shift+x to go to the EXTENSIONS tab on the left (or click the blocks) and search and download the following extensions:
VEX Robotics
Python

Then, create a file folder somewhere on your computer to store your stuff! the more accessible the better, I store mine on my desktop, name it appropriately ("code" or something)

Then, back in vscode, go to file -> save workspace as... and save it into your newly created file! congrats you have the basics downloaded!




INSTALLING PYTHON


Go to this link and download the version of python that fits your operating system!
https://www.python.org/downloads/

make sure its installed and youre done!

CREATING VEX PROJECT

Click the V icon on the left of vscode, click new project and click V5, click the base template, name it something and start it!

SYNTAX



(assuming you know basic python:
(variable types, if statements, while statements, typecasting, for loops, understand what a method is, defining and running functions, math))

all things can be cross referenced with the vscode gui and vexcode documentation, try poking around and see what you can find!

in general, all your code should be in a function definition that has a while true loop, at the bottom of all your code, run this function (this is to keep it constantly updating)

some helpful variable definitions to create instances of vex parts

motors:
motor1 = Motor(Ports.PORT1) 
change port to the one it is in!
this works the same for all other components, rotation sensor is Rotation, controller is Controller, brain is Brain() and doesnt need a port as it IS the container


YOU NEED DEFINED ALWAYS:

controller = Controller()
brain = Brain()



Movement:
forward and backwards

direction is ether FORWARD or BACKWARD
Velocity is a percentage of 100, for top speed of motor
PERCENT defines it as a percentage, dont change that

motor.spin(DIRECTION, VELOCITY, PERCENT)

If you leave this, it will move forever, so use 
motor.stop() when you want it to stop



USER INPUT:

controller.axis1.position() returns the value between -100/100 of a stick on the controller in a direction, change it to axis1,2,3,4 for different directions

This is good for if statements where you want the robot to move in a direction if youre moving your stick






