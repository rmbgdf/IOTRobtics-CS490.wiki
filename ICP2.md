1 ) Introduction

We had 4 people working on this project. Myself (Reed Bader) ,and my 3 team members (Luis Usseglio, Tonderia Kambarami, John Purk). We were tasted to create a heart rate monitor, which used an arduino, lcd monitor, a heartbeat sensor and thingspeak which was done online to create out results and tally them

2 ) Objectives

a) Part 1:
* Create a heartbeat module which should display heartbeats on LCD.
* Change the delay between heartbeats and compare the results.

b) Part 2:
* Connect Wifi Module which should be able to transmit the data to cloud.
* Using ThingSpeak API key, try to fetch the sensor data.
* Using ThingSpeak, visualize the data.

c) Part 3:
* Integrate project 1 with the current.
* If the heartbeat goes above 170, the red LED light should blink.
* If it drops below 100, the green light should blink.
* Have three functioning buttons. One to to reset, one to turn it off, and one to turn on the LCD.

d) ICP Bonus Points:
* When there is no finger on the pulse sensor the reading should be reset to zero. For example if the BPM drops below 50 or boosts above 300 the BPM rate should be reset to zero or you can make your own scenario according to your feasibility.
  
3) Approaches and methods:

This project forced us to jump from a simple task like making lights go in a certain order, to something much more complicated. We connected the Ardunio to the LCD, wifi, pulse sensor and had to send it all to Thingspeak to be able to compare what information was being told. We connected it through the breadboard and we had to connect to the wifi with a pin. Par of it downloading a new program to work with what we needed. We had to ad a library to the code to work with the additional connections and are shown in in the source code below.

[Source code](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/ICP2/ICP2_SourceCode.txt)

4) Workflow-
We split into teams of 2 to try and figure out how to put the darn thing together. two people on wifi, two on lcd. After that, we worked on the code to get the thing to run and see what was wrong

5) Cirguit diagram:
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/ICP2/Documentation/Capture+_2019-08-30-08-20-10.png?raw=true)

6) Paramaters:
none

7) Evaluation:
![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/ICP2/Documentation/photos/20190831_232707.jpg?raw=true)

![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/ICP2/Documentation/photos/20190831_232811.jpg?raw=true)

Video:

https://vimeo.com/357280615

8) Conclusion: While the project was changeling, it let us explore the range of what we needed and can work on. We were able to not break it and make it work in time
