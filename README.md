# Cyberduck-Robot

<p align="center">
    <img width="350" src="img/robot.jpeg">
</p>

## Disclaimer

The information displayed here is provided as it is, you are using it at your own risk. Under no circumstances shall the author be liable for any kind of damages resulting from the use, misuse or inability to use of this code and information even though if the author had previously advised of the possibility of such damages.

## Summary

The principal goal of this project is to develop a line follower robot based on Arduino which uses 2 infrared sensors to keep on the track of the black 2cm wide line drawn on a white board. The original goal was to deploy a PID controlled robot, yet it became unattainable due to the constrained timeframe, since it was designed to compete at <a href="https://www.oshwdem.org/">OSHWDem (Open Source Hardware Demonstration)</a> 2023, where it won 2nd plaze in the line follower competition.

<p align="center">
    <img width="450" src="img/podium.png">
</p>

Nevertheless, the potential option (not illustrated in the circuit diagram) to incorporate additional IR sensors for the purpose of executing a refined PID algorithm exists.

## Components

Almost all components were repurporsed from previous projects or recycled from different objects, it would be an ardous task to track the origin of all of them.

<details>
    <summary>Arduino Uno (with Direct Soldering)</summary>
    It is a small microcontroller <a href="https://en.wikipedia.org/wiki/Open_source">Open Source</a> board based on the <a href="https://en.wikipedia.org/wiki/ATmega328">ATmega328P</a> chip.
    <br>
    It acts as the brain of the project, processing the input from IR sensors according to the algorithm (explained below) and controlling accordingly the motors. It also controls the servo that works as a "neck"
</details>

<details>
    <summary>DC Gear Motor with Tire Wheels</summary>
    Mine were Gear rate 1:48. 240 rpm. It was a somehow arbitrary choice because of the repurposing previously mentioned.
</details>


<details>
    <summary>L298n Motor Driver</summary>
    DC motors need a motor driver to be controled. <a href="https://www.flyrobo.in/blog/l298n-driver">The L298N driver</a> allows to control the speed and direction of up to two DC motors.
</details>

<details>
    <summary>2 IR Sensor module</summary>
    IR sensors detect the presence of an object with the help of the reflection said object produces when light falls upon it.
    <br>
    The modules I used contain both the infrared LED that emits said light, and the photodiode that receives it. They also incorporate the LM393 comparator, which converts the reading into a digital value dependent on whether or not a certain set threshold is exceeded. 
    <br>
    Our eyes detect light, black objects are those that absorb all colors from a white light whereas white objects reflect all colors equally. <a href="https://www.chem.purdue.edu/gchelp/cchem/color.html">This same fundamental Physics concept</a> is being exploited on this project, using these sensors to detect when the robot strays from the line.
</details>

<details>
    <summary>SG90 Servo</summary>
    We can indicate <a href="https://en.wikipedia.org/wiki/Servomotor">servomotors</a> a desired angle, and their entire mechanism will be responsible of positioning itself to said goal.
    <br>
    They typically have a movement range of between 0 and 180°. Mine had a maximum bound of 90° though.
    <br>
    I've used one in my project for cosmetic reasons, enabling me to move the rubber duck's neck, but they are so convenient that they are widely used in robotics arms, legged robots,...
</details>

<details>
    <summary>Laser pointer</summary>
    Cosmetic only.
</details>
 
- 6 AA battery holder + 6 AA batteries
- Caster Wheel
- Rubber Duck
- Plastic piece to tuck inside the duck's head (An old plastic gear was used for this task) 

Other:

- Various wires
- Soldering tin
- Glue sticks

The chassis is made out of old notebook covers stuck together with hot glue. Duct tape was used to embellish it. Afterwards, the rubber duck (Cyberduck from now on) was cut into three pieces: one from the head and two from the body.

The head of Cyberduck contains a laser pointer coming out from its beak and it is filled by a thick gear, which is needed to attach the whole head to the servo that will serve as its neck.

The bumper that joins the IR sensors with the whole chassis is made from defective 3D printed pieces. Finally, the hubcaps in the robot's wheels are made from to plastic bottle caps.

## Circuit
<p align="center">
    <img width="550" src="img/circuit.png">
</p>

<details>
    <summary>Easter egg</summary>
    <img width="550" src="img/legacy_circuit.png">
    This was the previous archive shown here. I decided to keep it as a legacy and homage to my humble beginnings since I had only been for ~3 years programming hardware, and this was my first "serious" Open-Source contribution, and I didn't know as much as I do now (Although I'm still learning, and always will be). 
    
</details>

## Algorithm 

A very straightforward and basic algorithm was implemented. Given that sensors are positioned on both sides of the line, whenever one of the sensors detects the line, the robot immediately steers in the opposite direction. In other words, the robot is constantly avoiding getting over the line with the IR sensors.

The whole code is implemented in the Cyberduck-Robot.ino file.

### Instructions of use

Connect the batteries to the robot and place it on the floor with the line between the sensors. 

## License

This project is protected by the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) license.

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa]: https://creativecommons.org/licenses/by-nc-sa/4.0/

### Extra Usage Restrictions

The use of this project's materials for training, fine-tuning or developing Artificial Intelligence (AI) and Machine Learning (ML) models is expressly prohibited without prior written permission from the original author.

This restriction applies to the entire project, including but not limited to:
- Source code (.cpp, .h and other files)
- Hardware designs and wiring diagrams.
- Documentation and README files.
- Images, illustrations and other project assets.

Accessing, downloading or reproducing this project does not constitute permission to use its materials for AI training.

## Acknowledgments

I extend my sincere gratitude to Carlos G. S. and Carmen G. M. for their invaluable assistance throughout the project.
