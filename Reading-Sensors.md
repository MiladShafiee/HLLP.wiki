In the name of God  
In Choreonoid, there different type of sensors like: Force, Gyro, Acceleration and ....  
There is a complete tutorial about this subject in the following link,  
http://choreonoid.org/en/manuals/latest/simulation/howto-implement-controller.html  

To use these sensors, we need to find them, there are two ways to do so,  
AccelerationSensor* accelSensor = ioBody->findDevice<AccelerationSensor>("WaistAccelSensor");  
DeviceList<AccelerationSensor> accelSensors(ioBody->devices());  

In the initialization method, this sensor's input should be enabled with the following code,  
io->enableInput(accelSensor);  
Now, to get the sensors values, use the following,  
Vector3 dv = waistAccelSensor->dv();  
dv is for accelaration sensor. For example for force sensor, we can use the following code,  
Vector3 dv = ForceSensor->f();
