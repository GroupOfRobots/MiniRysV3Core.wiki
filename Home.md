#RobotCore documentation
Repo contains Eclipse project. Import it and configure cross-compile toolchain. Install gcc-arm-linux-gnueabihf and g++-arm-linux-guneabihf. Next add library patch in project properties->build settings.  
##Battery Class
Include Battery/battery.h and use methods described in battery.h to read battery state. 
##Controller Class
Include Controller/controller.h and use methods to turn self balancing regulator. 
##IMU Class 
Include Imu/imu.h and use methods described in imu.h to read angle and other data from MPU6050 sensor. 
##Motors Class 
Include Motors/motors.h to use methods described in header to set speed for both of motors on robots with speed limitations and acceleration limitations. 
##Sonar Class
Include Sonar/sonar.h and use their methods to read distance from sonars in millimeters. 

