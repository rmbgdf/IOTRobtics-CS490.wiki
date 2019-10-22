Welcome to the CS-490-5/IoT-Robotics Wiki

1)Introduction.-

For this LAB # 1, our group was conform of 3 students(Luis Usseglio, Tonderia Kambarami, Reed Bader, and Tarik Salay). The Lab assignment is based on Smart IOT system that will have the capability of designing the Weather station and Pulse beat monitoring. In order complete this project you will be required to use pulse sensor, Temperature sensor, Light sensor, UV Sensor, Barometer sensor and the dust sensor. Finally all the sensors data should be visualized in the adafruit dashboard as an alternative visualization for ThingSpeak server.

2)Objectives.-

The main objectives are:

*Make your own configurations for sensor. The safe limit sensor data will blink the green signal Led while the danger should blink the red LED. Both of the LED’s should be installed with every sensor.
*All readings should be displayed on the LCD one after the other.
*If there is an alerting situation “Warning message should be displayed on the LCD screen”. For example if the humidity goes up above 70%, the warning message on the LCD should be “Warning: Take Precautionary measures, the humidity is more than 70% now”.
*All sensor data should be read in MIT app inventor.
*If there is an alarming situation you should get a notification on your phone using MIT App inventor.
*Adafruit Dashboard should have some good visualization.
*The better the visualizations the better the grade.

3)Approaches/Methods.-

For this # 1 lab, we decided to use our old ICPS since this lab was based on all the work we had done in the past in each ICP.

[source](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/source.txt)

4)Workflow.-

Everything was working well until we tried to upload the data to Adafruit, and we got stuck in this part. We spend several days trying to figured a way to upload the data to Adafruit and other frameworks, but we couldn't finish that part. We managed to integrate all the sensors from the past ICPS, and we also created an app to manipulate the data readings in our LCD screen. Our results are shown below.

5)Circuit Diagram.-

Heartbeat pulse sensor: 

Weather sensors circuit diagrams show below: 











6)Parameters.-

None.

7)Evaluation.-

Images of our set up with Adafruit and results in LCD and Serial monitor
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/AdadfruitPhoto.png?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/LCD.png?raw=true)
Images of our set up and how we connected the Arduino board and the breadboard with the Sensors, cable connections, and resistors can be found below.
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/Board1.jpeg?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/Board2.jpeg?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/Board3.jpeg?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/Board4.jpeg?raw=true)

Some photos of our code for the app can be found below and how it looks.
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/app1.png?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/app2.png?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/app3.png?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/app4.png?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/app5.png?raw=true)
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/LAB1/pictures/app6.png?raw=true)











LAB Video:

 [Adafruit video](https://vimeo.com/367669418)

 [Bluetooth](https://vimeo.com/367669941)

 [LCD](https://vimeo.com/359996588)

8)Conclusion.-
For this lab, we had some problems with uploading the data to Adafruit, we got a connection, but we couldn't upload the data consistently. Other than that, we manage to put all the sensors together and print the results to an LCD screen and control the views with our app.