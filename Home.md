# Project Intent
This project was completed for EE5900: Introduction to Robotics at Michigan Tech and is intended to be used the Clearpath Jackal robots as configured by the university. The goal of the project was to create a ROS package that performs the following:
* Map the environment that the Jackal is placed in.
* Explore the area to identify Easter baskets containing a plush rabbit, plastic eggs, and an alvar tag.
* Return to the robot's starting location and wait to be presented with an alvar tag that matches one of the tags that was found in one of the hidden baskets.
* Proceed to the baskets location.
* Count the number and color of the eggs in the basket.
* Once again return to the robot's starting position.
* And finally, display the number and color of the eggs in a pleasant way. 

# Implementation
This project contains two pieces of software intended to be run in conjunction with each other. One to run on the robot to perform the majority of the work and a separate node to run on a laptop to see the egg count.

## Primary Package 
This package was implemented as a state machine using smatch. A graphic of the state machine and a description of the states is displayed below.

![](https://github.com/jtradwil/hypnotic_babbling/blob/master/new_state_machine.jpg)

### init_state
Performs initialization stuff.

### map_state
In the map_state the robot's environment is mapped. The robot explores the environment using a wall following algorithm that incorporates a PID controller to maintain an appropriate distance from walls and obstacles. When the robot has returned to the point from which it started it is determined that the entire environment has been navigate.

If an alvar tag is encountered during mapping its location is recorded. If all of the markers are found during the 
map_state it will proceed to the go_home_state. If all of the rabbits are not found it goes to the explore_state.

### explore_state
The explore_state is a last ditch effort to find the location of the rabbits. This node works by dividing the map into four quadrants, then picking an unoccupied spot in each quadrant to visit. At each location the robot will achieve poses in 90 degree increment.

If this state successfully identifies all of the rabbits, it will proceed to the go_home_state. If it does not, it will try again.

### go_home_state
The go_home_state uses move base to return to the robot’s starting position. Once the robot has reached its destination the state machine will proceed to the wait_state.

### wait_state
In the wait state the robot waits to be presented with an alvar tag indicating its target. Once a tag is presented, the state concludes and proceeds to the nav_to_target state.

### nav_to_target_state
The nav_to_target state uses move base to navigate to the desired rabbit’s location. Once it has reached the target it will go on to the count_eggs_state.

### count_eggs_state
The count_eggs_state tries to determine the number and color of the eggs in the cameras frame. The algorithm that was developed to do this works in several steps. First the entire image is masked to determine locations with high saturation and value. These locations are used to crop the height of the image, hopefully to remove the basket and the plush rabbit. Then the image is masked for each individual color. The size of each potential egg is used to calculate an average size. The potential eggs that are within a certain percentage of the average size are deemed to be eggs, their quantity and color are recorded.

After the count has been determined the values are published to the parameter server to be displayed in the count display utility. And the state machine goes back to the go_home_state.

### error_state
The error_state can only be reached if initialization fails or there is a problem counting eggs.

## Egg Display
The egg display node is meant to run on a laptop to display the number of eggs that the robot finds at each location. It displays the rabbit ID, and a count for each of the six possible color eggs.

# Instructions and Use
To use this project, clone this repository on one of the MTU Jackals or a similarly configured one and build the workspace.

`cd <your directory>/hypnotic_babbling/final_ws`

`catkin_make`

Then source the setup file:

`source ./devel/setup.bash`

Finally to launch the package:

`roslaunch egg_hunt jackal.launch`

To start the execution press the 'O' button on the controller. The execution will end by pressing the 'X'.

To run the egg display node on your laptop you need to similarly clone the repository and build the workspace. You also need to source the remote-jackal.sh file to set the ros_master to the robot. Then to run the node, simply:

`rosrun egg_hunt DispCnt.py`

# Credit and  Contributions
The project was completed by:

Surya Chittiboyana 

Derek Chopp

James Radwill

For EE5900 Introduction to Robotics.