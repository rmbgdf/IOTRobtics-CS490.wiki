Welcome to the CS-490-5/IoT-Robotics Wiki
1)Introduction
This is the fifth project of Module 2 we did as a group of 4 people (Luis Usseglio, Tonderia Kambarami, Reed Bader, and Tarik Salay). For this project, we developed a simple mobile application by using MIT App Developer and Arduino platform which allow us to navigate the car.

2)Objectives
The objective is to use the robot chassis to create a moving robot, motion sensors to detect the object coming in front and to make sure robot changes its direction when an object detected. This moving robot car also should be accessible by the mobile app developed with MIT App, and it should be able to take pictures every two seconds, and store it locally in order to reach them from the mobile app.

3)Approaches/Methods
Link for source code for Arduino shown below:
[Arduino](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Source%202.txt)
Link for Raspberry Py shown below:
[Rasp](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Source%20code.txt)

Photos of our approach and source code can be found below.
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/code1.png?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/code2.png?raw=true)  
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/code3.png?raw=true)
4)Workflow
MIT App Developer
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/Capture.png?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/Capture2.png?raw=true)


Camera Configuration + Code  

5)Circuit Diagram
None.

6)Parameters
None.

7)Evaluation
We had problem with one of the wheels and power-related issues. After we were able to solve them and making sure the code is working, navigating with the app needed some troubleshoot.
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/IMG_3971.jpg?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/IMG_3972.jpg?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/IMG_3973.jpg?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/IMG_3974.jpg?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/IMG_3975.jpg?raw=true)
     

Some cute images from Raspberry Py shown below:     

![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/sensor%20(4).png?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/MC%20ICP4%20and%205/Pics/sensor%20(1).png?raw=true)

Project Video:
[Video 1](https://vimeo.com/376704990)
[Video 2](https://vimeo.com/376705262)

8)Conclusion
At overall, it was hard yet informative project. Since this project has motion sense embedded, it is open to any kind of improvement. You can develop more on it to add other features as needed, or just to make it fancier!But at the end, we managed to meet all the requirements of the project. We have a robot car that can be controlled by an App or by a sound sensor, and we configured the Raspberry Py with python code to take pics every 2 seconds and save the photos to a file that later can be share with other applications in the system or via the internet.