In the name of God  
Choreonoid has an example named "SR1WalkPush" in which a python code is used to exert force in t=1s on a humanoid robot. In this page, we want to describe how to implement this code in c++. "SimulatorItem" is class which handles the simulation behaviour. This class has method which exert force on a specific link of a body. This mehtod is "setExternalForce". The force is exerted when this method is called and last for a time specified in the inputs. In this code, we wanted to exert force in t=10s, so we need to know the simulation current time. "SimpleControllerIO" has a mehthod named "currentTime" which gives the current time of the simulation. However, this class object is the initialize input variable, to use this variable in the control method we defined a global variable in our class named ioG and in the initialize method we assigned the io to it. Since we want to exert force on the body, first it is necessary to fin the proper body, to so following codes is written,
```
        currentBodyItem = RootItem::instance()->findItem("World/SR1");
        currentBodyItem1 = RootItem::instance()->findItem<BodyItem>("World/SR1");
```
Now we want to exert force on the waist with a specific amount of force in specific position on the waist link for 0.1 seconds,  
```
        Link* waistLink = ioBody->joint(26);
        Vector3 force;
        force << 200, 0.0, 0.0;
        Vector3 point;
        point << 0.0, 0.0, 0.0;
        if(ioG->currentTime() == 10){
            activeSimulator = SimulatorItem::findActiveSimulatorItemFor(currentBodyItem);
            activeSimulator->setExternalForce(currentBodyItem1, waistLink, point, force, 10);
        }
```
The whole code is shown in the following sentences,    
```
/**
   @author Shin'ichiro Nakaoka
*/

#include <cnoid/SimpleController>
#include <cnoid/RateGyroSensor>
#include <cnoid/SimulatorItem>
#include <cnoid/RootItem>
#include <vector>
#include <iostream>

using namespace cnoid;
using namespace std;

const double pgain[] = {
    8000.0, 8000.0, 8000.0, 8000.0, 8000.0, 8000.0,
    3000.0, 3000.0, 3000.0, 3000.0, 3000.0, 3000.0, 3000.0,
    8000.0, 8000.0, 8000.0, 8000.0, 8000.0, 8000.0,
    3000.0, 3000.0, 3000.0, 3000.0, 3000.0, 3000.0, 3000.0,
    8000.0, 8000.0, 8000.0 };

const double dgain[] = {
    100.0, 100.0, 100.0, 100.0, 100.0, 100.0,
    100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0,
    100.0, 100.0, 100.0, 100.0, 100.0, 100.0,
    100.0, 100.0, 100.0, 100.0, 100.0, 100.0, 100.0,
    100.0, 100.0, 100.0 };

class SR1MinimumController : public SimpleController
{
    BodyPtr ioBody;
    double dt;
    std::vector<double> qref;
    std::vector<double> qold;
    RateGyroSensorPtr waistGyro;
    double waistGyroOffset = 0;
    double K_shoulder = 0.01;
    double K_pelvis = 100;
    ItemPtr currentBodyItem;
    BodyItem* currentBodyItem1;

    SimulatorItem* activeSimulator;
    SimpleControllerIO* ioG;


public:

    virtual bool initialize(SimpleControllerIO* io) override
    {
        ioBody = io->body();
        dt = io->timeStep();

        ioG = io;
        for(auto joint : ioBody->joints()){
            joint->setActuationMode(Link::JOINT_TORQUE);
            io->enableIO(joint);
            qref.push_back(joint->q());
        }
        qold = qref;

        DeviceList<RateGyroSensor> sensors(ioBody->devices());

        if(!sensors.empty()){
            waistGyro = sensors.front();
            waistGyro->clearState();
        }
        io->enableInput(waistGyro);
        waistGyroOffset = waistGyro->w()(1);
        currentBodyItem = RootItem::instance()->findItem("World/SR1");
        currentBodyItem1 = RootItem::instance()->findItem<BodyItem>("World/SR1");
        return true;
    }

    virtual bool control() override
    {
        Link* waistLink = ioBody->joint(26);
        Vector3 force;
        force << 200, 0.0, 0.0;
        Vector3 point;
        point << 0.0, 0.0, 0.0;
        if(ioG->currentTime() == 10){
            activeSimulator = SimulatorItem::findActiveSimulatorItemFor(currentBodyItem);
            activeSimulator->setExternalForce(currentBodyItem1, waistLink, point, force, 10);
        }
        for(int i=0; i < ioBody->numJoints(); ++i){
            Link* joint = ioBody->joint(i);
            double u;
            double q = joint->q();
            double dq = (q - qold[i]) / dt;
            Vector3 waistGyroVal = waistGyro->w();

            double waistFeedback = waistGyroVal(1);
            if((i == 6) || (i == 19) || (i == 26)){
                qref[i] += K_shoulder*(waistFeedback) - (waistGyroOffset);
            }

            u = (qref[i] - q) * pgain[i] + (0.0 - dq) * dgain[i];
            qold[i] = q;
            joint->u() = u;
        }
        return true;
    }
};

CNOID_IMPLEMENT_SIMPLE_CONTROLLER_FACTORY(SR1MinimumController)

```  
