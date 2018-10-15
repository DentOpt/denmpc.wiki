The framework follows the following class architecture:
![Class architecture]( https://raw.githubusercontent.com/DentOpt/Wiki_Images/master/classStructure.png )

It consists of the five base class containers **Controller**, **Agent**, **Constraint**, **Coupling** and **Event** which provide the basic functionality. Each featured user agent, constraint, etc. is implemented as child-class of these base-class containers and therefore inherits the corresponding interface. This is required for the modular composition of the Optimal Control Problem (OCP). 

The **Scheduler** class is handling the communication of the agents
with the controllers.

The **Agent** class represents a generalization of user-defined agents. It interfaces the representations of system dynamics, cost functions, constraints. 
In order to subscribe to measurement data and publish control commands, the **Agent** class provides a ROS communication interface. 
In addition, the **Agent** class contains a list of pointers to additional constraints and/or couplings, which are acting upon it. 