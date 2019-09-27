Welcome to the CS-490-5/IoT-Robotics Wiki

1)Introduction.-

For this project, our group was conform of 3 students(Luis Usseglio, Kavin Arumugan, and Tonderia Kambarami). Building Sample Flow on NodeRed and accessing Web-service.

2)Objectives.-

* Create your own credentials for open weather map and twitter web service.
* Wire the necessary nodes for building the flow and post the weather details on twitter, and sent email to gmail account.
* Extra exercise and bonus point questions will be announced during the class.

3)Approaches/Methods.-

We integrate the block code with node red, and got the local weather information from a website. For these, we had to use API keys from the website, twitter, and gmail. Once done with the set up, we were able to update the weather in twitter and an email with the same information.

4)Workflow.-

For this project, we decided to work with our own computers, and try to find a way to build a workable code. We were helping each other and comparing our solutions until we come up with a final solution for all the objectives.

5)Circuit Diagram.-
None.

6)Parameters.-
None.

7)Evaluation.-

A photo of our code can be found below.

![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/ICP5/Doctumentation/Capture.PNG?raw=true)

[{"id":"18c7cd05.f214f3","type":"tab","label":"Flow 1","disabled":false,"info":""},{"id":"d7717ab1.1506c8","type":"inject","z":"18c7cd05.f214f3","name":"","topic":"","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":80,"y":220,"wires":[["eb7c4a42.c06a08"]]},{"id":"2cb93140.e351be","type":"debug","z":"18c7cd05.f214f3","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg","x":610,"y":140,"wires":[]},{"id":"3ca180ba.34a","type":"twitter out","z":"18c7cd05.f214f3","twitter":"","name":"Tweet","x":630,"y":240,"wires":[]},{"id":"ac6626dd.6d94f8","type":"e-mail","z":"18c7cd05.f214f3","server":"smtp.gmail.com","port":"465","secure":true,"tls":true,"name":"firedrake372@gmail.com","dname":"Gmail","x":630,"y":200,"wires":[]},{"id":"eb7c4a42.c06a08","type":"openweathermap","z":"18c7cd05.f214f3","name":"","wtype":"current","lon":"","lat":"","city":"Kansas City","country":"United States","language":"en","x":250,"y":220,"wires":[["61e79c2e.446bd4","2cb93140.e351be"]]},{"id":"61e79c2e.446bd4","type":"function","z":"18c7cd05.f214f3","name":"Sort","func":"msg = {payload: msg.payload['description']};\nreturn msg;","outputs":1,"noerr":0,"x":450,"y":220,"wires":[["ac6626dd.6d94f8","3ca180ba.34a"]]}]


Images of our results can be found below.

![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/ICP5/Doctumentation/Annotation%202019-09-20%20122036.png?raw=true)

![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/ICP5/Doctumentation/Email.PNG?raw=true)



Project Video:

 [LINK VIDEO](https://vimeo.com/361446241)

8)Conclusion.-

Node-RED offers a simple way to build quick flows that integrate with different IoT hardware devices and sensors, APIs and online services. Before this project, I haven't have any experience with Node red, and it was easy to learn. We did manage to finish all the objectives of the project.