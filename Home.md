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
This package was implemented as a state machine using smatch. A graphic of the state machine and a description of the states is displayed below.

![](https://github.com/jtradwil/hypnotic_babbling/blob/master/new_state_machine.jpg)

### init_state
Performs initialization stuff.

### map_state
In the map_state the robots environment is mapped. The robot explores the environment using a wall following algorithm that incorporates a PID controller to maintain an appropriate distance from walls and obstacles. When the robot has returned to point from which it started it is determined that the entire environment has been navigate.

If an alvar tag is encountered during mapping its location is recorded. If all of the markers are found during the 
map_state it will proceed to the go_home_state. If all markers are not found during the map_state, the resultant map is analyzed for possible rabbit locations. If possible locations are found it will go to the interrogate_state. If all of the rabbits are not found and no likely rabbit locations can be found in the map it goes to the explore_state.

### interrogate_state
The interrogate_state is reached when the location of all of rabbits is not known but there are known likely locations. Each of these likely locations is visited by the robot and poses are achieved in 90 degree increments around the possible rabbit. If any alvar tags are encountered their location is recorded.

If all of the rabbits are found the state machine will proceed to the go_home_state. If none of them are found it will go to the explore_state.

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
The count_eggs_state tries to determine the number and color of the eggs in the cameras frame. The algorithm that was developed to do this works in several steps. First the entire image is masked to determine locations with high saturation and value. These locations are used to crop the height of the image, hopefully to remove the basket and the plush rabbit. Then the image is masked for each individual color. The size of these potential eggs are gathered and the median is found. The outliers are then discarded and the average size is calculated. The potential eggs that are within a certain percentage of the average size are deemed to be eggs, their quantity and color are recorded.

After the count has been determined it is displayed in pleasant pop up window. And the state machine goes back to the 
go_home_state.

### error_state
The error_state can only be reached if initialization fails or there is a problem counting eggs.


# Instructions and Use

Will including operating instructions later.

# Credit and  Contributions
The project was completed by:

Surya Chittiboyana 

Derek Chopp

James Radwill