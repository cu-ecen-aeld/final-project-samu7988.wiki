# Overview

This page provide's an overview of Sayali Mule contribution to the AESD Final Project Smart Environment Monitor

# Video Outline
See https://drive.google.com/drive/folders/1U2pH_hTtpxil_0Sf6QuF8l6YnwMljtAL?usp=sharing

The video demonstrates:
* Setup of sensor(temperature and light) with beaglebone black
* How client communicates with beaglebone to request temperature and light values
* How the entire system works
* Also includes other details like how logging works, how timer collects sensor values periodically.

## Challenges
My most difficult challenge when implementing this project were:
* Booting the image: So I had generated the custom image but wasn’t able to boot the board because I did not had the hardware FTDI .
* I2c detect was not working at the start because I did not add the I2c packages to the build root after adding the packages the issue got resolved.
* I was not able to establish the server client communication so the issue I solved by taking the proper build root base code again and tried to implement the server client functionality.
* I did not place the mutex lock for i2c and msg que because of that I was facing data race conditions so the issue I solved by placing the mutex lock.

## Lessons Learned
The most important topics I learned from this project were:
1. The application of the project is to concurrently monitor two sensors such as light and temperature sensor and log the temp and light values in the file for the future analysis Where I have learnt how to implement message que which is acting as a communication medium between temperature and light sensor thread and logger thread.
2. I have even learnt about the server client communication via sockets.
3. As the I2c bus is shared between the temp and light sensor thread so to protect that I have
used mutex locks so have learned about how to apply mutex lock.
4. I have learnt how to log data into log files
5. I have also learnt how to do inter thread communication in multithreaded environment.
6. Also learnt how to use buildroot to develop or build a custom linux image for target
board(i.e beaglebone black in this case).
7. I also learnt how to develop I2c driver using I2c-tools on beaglebone black.


