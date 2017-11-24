In order to get a feeling for the use of MPC in general and DENMPC in particular,
I prepared a turtlesim scenario.
The basic idea is to control the position of a holonomic ground robot (in this case the turtle of the Turtlesim package) with DENMPC. This allows you to play around with the NMPC settings.

For the Tutorial, follow following steps are required:

1. Download the tutorial_turtlesim branch of DENMPC to the source of your catkin workspace e.g. catkin_ws/src
2. For the tutorial you also need to download the "turtlesim" ROS package.
      http://wiki.ros.org/turtlesim 
3. Compile your workspace 
4. Start roscore
`roscore`
5. Start the turtle
`rosrun turtlesim turtlesim_node`
6. Start the DENMPC controller
`rosrun denmpc scenario_scenario_node`

That's it!
You will see how the turtle DENMPC moves from its initial position to the position x=1 y=1.
You can give any desired position by publishing it to the /turtle1/desiredpose.
For example, for the new target x=5, y=5 type
`rostopic pub /turtle1/desiredpose turtlesim/Pose "{x: 5.0, y: 5.0, theta: 0.0, linear_velocity: 0.0, angular_velocity: 0.0}"`

You can find the control scenario and the controller parameters in the scenario.cpp file in the DENMPC source:
`denmpc/src/scenario.cpp`
Have fun!
Best regards,

Jan


