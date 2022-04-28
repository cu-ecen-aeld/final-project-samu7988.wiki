# **Overview**

## **Goal**

The goal of the project is to implement and develop smart environment monitoring station using beaglebone green development board with the two sensors (temperature and light sensor).Application of the project is to concurrently monitor two sensors using the same I2C bus and log the data. Also there would be provision for extrenal system or task to query/monitor the status of the system. The external interface would query the state of system using preferably a socket based protocol.

## **Motivation**
The project is intended to use the concepts that I have learnt in the course of Advanced Embedded System Design.<br />
It will give me an opportunity to get a hands-on experience on implementing the theoretical concepts taught in the class and explore various hurdles that are encountered during its implementation.
Following are the learnings that I will learn by the end of the project:<br />
1) Understand how to use Inter process communication method such as Queues/sockets <br />
2) Use cross-compilation toolchain like buildroot <br />
3) Implementing I2C driver for temperature and light sensor <br />
4) Implement startup test for testing the functionality of entire system.<br />

## **Hardware Block Diagram**
![alt text](https://github.com/cu-ecen-aeld/final-project-samu7988/blob/main/Hardware_Block_Diagram.png)

## **Software Architecture**
![alt text](https://github.com/cu-ecen-aeld/final-project-samu7988/blob/main/softwareflow_project.png)

 # **Target Build System**
 Buildroot
 
 # **Hardware Platform**
 1)Beaglebone Green or black.<br />
 2)Additional sensors :<br /> 
       a)Temp Sensors: TMP102(Qwiic)<br />
       b)Light sensor: ADAfruit 4162 VEML7700 Lux sensor(I2C light sensor)<br />
 
 
 
 # **Open Source Project Used**
 No open source Project used except buildroot
 
 
 # **Previously discussed content**
 Following are the previously discussed contents that I m going to use for my project:<br />
 1)Pthread<br />
 2)Sockets<br />
 3)Synchronization primitives like mutex <br />
 4)timestamp and logging techniques<br />
 5)Signal handlers<br />
 
 
 
 # **New Content**
 Following are the new content topics:<br />
1)Use of I2C driver for temperature and light sensor.<br />
2)Use of various IPC mechanism preferably a queue to share data between different threads/tasks.<br />
3)Start-up test: Startup test is to verify hardware or software is in working order. <br />
4)Interrupt-Driven Functionality for sensors.<br />
 
 
 
 # **Shared Material**
 I will be reusing the temperature sensor TMP102 which is used in another ESE coursework, ECEN 5823: IOT Embedded Firmware. 
 
 
 
 # **Source Code Organization**
 1) [Buildroot repository](https://github.com/cu-ecen-aeld/final-project-samu7988)
 2) [Smart Environmental monitoring system application repository](https://github.com/samu7988/Smart_enviroment_monitoring)
 
# **Project Video**
Click [here](https://github.com/cu-ecen-aeld/final-project-samu7988/wiki/Sayali-Mule's-Final-project-Video) to see project video
 
 
 
 
 # **Team Project Members**
 Sayali Mule
 
 # **Scheduled Page**
[Click here to go to schedule page](https://github.com/cu-ecen-aeld/final-project-samu7988/wiki/Project-Schedule)