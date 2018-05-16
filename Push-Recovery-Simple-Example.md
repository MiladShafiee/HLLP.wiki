In the name of God  
This document is a summery of the following link,  
http://choreonoid.org/en/manuals/latest/simulation/howto-implement-controller.html  
We implemented the algorithm in the "SR1MinimumController". This class inherits from the "SimpleController" class. This class has two main methods:  
virtual bool initialize(SimpleControllerIO* io)  
virtual bool control()  
The first method is used to initialize the controller parameters based on retrieving the information from "io". The "SimpleControllerIO" class inherits from "ControllerIO" class. The main characteristics of the "ControllerIO" class are as follow,
```

    Body* body()

    Returns the body object used for input/output.

    std::string optionString() const

    Returns the option string given to the controller.

    std::vector<std::string> options() const

    Returns a space-delimited breakdown of the option string.

    std::ostream& os() const

    Returns an output stream of messages output from the controller.

    double timeStep() const

    Returns the time step. Given in seconds.

    double currentTime() const

    Returns the current time. Given in seconds. At the start of the simulation, the time is 0.
```  
The "body" contains body model information. It keeps the joints and devices attached to the robot. Rigid bodies in the robot represented by the Link class objects. The joint class has 4 main methods as follow,
```

    double& q()

    Returns a reference to a joint displacement value. Works with JOINT_ANGLE, JOINT_DISPLACEMENT. Units are [rad] or [m].

    double& dq()

    Returns a reference to a joint velocity value. Works with JOINT_VELOCITY. Units are [rad/s] or [m/s].

    double& ddq()

    Returns a reference to a joint velocity value. Works with JOINT_ACCELERATION. Units are [rad/s^2] or [m/s^2].

    double& u()

    Returns a reference to a joint torque (translation) value. Works with JOINT_TORQUE and JOINT_FORCE. Units are [N, m] or [N].
```  
These variables are input and output. However, which value is treated as an actuator command value and which is read as input varies by the type of actuator and control method. We can set which state of joint could be used as a command value. Following are the actuation modes,  
```
NO_ACTUATION   	 
JOINT_EFFORT
JOINT_FORCE
JOINT_TORQUE
JOINT_DISPLACEMENT
JOINT_ANGLE
JOINT_VELOCITY
JOINT_SURFACE_VELOCITY
```  
