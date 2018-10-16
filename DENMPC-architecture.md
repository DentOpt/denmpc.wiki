The framework follows the following class architecture:
![Class architecture]( https://raw.githubusercontent.com/DentOpt/Wiki_Images/master/classStructure.png )

It consists of the five base class containers **Controller**, **Agent**, **Constraint**, **Coupling** and **Event** which provide the basic functionality. Every featured user agent, constraint, etc. is implemented as child-class of these base-class containers and therefore inherits the corresponding interface. This is required for the modular composition of the Optimal Control Problem (OCP). 

The **Scheduler** class is handling the communication of the agents
with the controllers.

The **Agent** class represents a generalization of user-defined agents. It interfaces the representations of system dynamics, cost functions, constraints. 
In order to subscribe to measurement data and publish control commands, the **Agent** class provides a ROS communication interface. 
In addition, the **Agent** class contains a list of pointers to additional constraints and/or couplings, which are acting upon it. 

The base classes **Constraint** and **Coupling** contain interfaces for stage costs, final costs, equality and inequality constraints functions. In contrast to the individual agent **Constraint**, the **Coupling** class functions are associated with two agents. This allows establishing interactions between agents and as a result, the extension to arbitrary multi-agent systems.

The **Controller** base class is serving as a dynamic interface between all system components and the MPC solver. For this purpose, it is concatenating all variables and function of every single agent, constraint and coupling in global vectors. The **Controller** base-class thereby combines all of these single scenario elements to a global Optimal Control Problem (OCP) at runtime. As a result, the solver only considers the solution of a single global OCP with global state and optimization variable vectors. 

The **Event** class handles the event-triggered online addition and removal of agents, constraints and couplings to the global OCP. Furthermore, it allows the online modification of parameters. The purpose of this is, for example, the online adjustment of tracking penalties, parameters of the agent dynamics or in constraints. The appearance of such an event is checked at the beginning of each control update and can be caused by ROS communication events, timers, etc. 
