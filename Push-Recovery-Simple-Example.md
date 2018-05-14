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
The "body" contains body model information. It keeps the joints and devices attached to the robot.