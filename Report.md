## Introduction
The goal of the project is to build a small robot that demonstrates the [pledge algorithm](https://en.wikipedia.org/wiki/Maze-solving_algorithm#Pledge_algorithm). The pledge algorithm is a simple maze solving algorithm. The robot was assembled using parts from a simple [robot building kit](https://www.amazon.com/dp/B01CXVA6IO?ref=ppx_yo2ov_dt_b_fed_asin_title) and custom 3D printed parts made in the King Library Maker’s Space. The demonstration used a real maze made of cardboard. The form of the maze is shown in the following figure.

<img width="1278" height="999" alt="Screenshot 2026-05-05 163034" src="https://github.com/user-attachments/assets/ce143d5e-2984-438c-992d-c7c726f2b96e" />

## Implementation
The robot implemented a number of components controlled by an Arduino Uno microcontroller. The robot used two actuators and an unpowered wheel for balance. The movement implemented a closed loop controller, using wheel encoder readings and distance sensor readings as inputs. 
  
The pledge algorithm was added to the state machine built for the obstacle avoidance lab. A left turn state and right turn state were added. When the robot is in the drive forward state it will use the distance sensors to change states in accordance with the pledge algorithm protocol. It is also important to note that the pledge algorithm keeps track of the robot's orientation.  
  
In order to follow the wall effectively a p-controller was implemented using readings from the wheel encoders. This enabled the robot to drive in a straight line. The robot also includes a simple wall following algorithm. The two point distance wall following algorithm corrected the angle of the robot every 314mm.  

## Observations
Getting the robot to complete consistent runs through the maze proved to be challenging due to the inconsistencies of the lower quality parts. It was not enough to program the robot to go through the maze without a wall following algorithm.  

Before adding the wall following algorithm the robot would veer away from the wall, causing it to lose the wall completely around halfway through the maze. The wall following protocol allows the robot to correct its trajectory. This is especially important after completing a turn because the robot may not turn exactly parallel with the maze wall.


https://github.com/user-attachments/assets/f80e2082-b34e-448f-9173-2f8c9d25ba87



  
<img width="1668" height="999" alt="Screenshot 2026-05-05 170448" src="https://github.com/user-attachments/assets/9403a9c1-c27b-4db6-9644-4064ec6eb4db" />

