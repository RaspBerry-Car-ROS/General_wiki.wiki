# IMU GY-87

![here](https://github.com/RaspBerry-Car-ROS/General_wiki/blob/master/images/GY_87.jpg)

* The following table shows the address of each component in the GY-87. **Note** that the HMC5883L is a slave address, so it won't pop out when looking the I2C network. You must connect to it through the MPU6050 which is the master:

![here](https://github.com/RaspBerry-Car-ROS/General_wiki/blob/master/images/GY-87-I2C-ADDRESS.png)

You could see more details about address Master-slave I2C for GY-87 in the following [video](https://youtu.be/hvjNaIlHPV0?t=763) 

* Datasheet for the MPU6050 can be found [here](https://github.com/RaspBerry-Car-ROS/General_wiki/blob/master/pdf/MPU-6000-Register_datasheet.pdf)
* Datasheet for the HMC5883L can be found [here](https://github.com/RaspBerry-Car-ROS/General_wiki/blob/master/pdf/HMC5883L_3-Axis_Digital_Compass_IC.pdf)