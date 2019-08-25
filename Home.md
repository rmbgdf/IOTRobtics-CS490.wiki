ICP-1

Github links: https://github.com/rmbgdf/IOTRobtics-CS490

Introduction:For the first lab, we were told on paper to be able to make the lights flicker the way laid out. After that we were told to make the led's make a sort of Stoplight pattern. To do this we downloaded a resource to allow us to program out Arduino.

Objective: Recreate a traffic light using the tools given (Lights, wires, button and board)

Approaches/Methods:First, we downloaded the source code given and expanded upon it. We gave the Source code a 3rd part at the bottom of loop to be able to cycle all 3 lights. Next, we changed the the first if statement, making it for High instead of low so it activates when we press the button. Doing so changed a bool function we added to true, which switches on the second if statement, creating the loop (we kept the delay's high, due to thinking that it didn't matter if it was fast or slow. It was just the same deal)

Workflow: When we started, we forgot to add one of out wires, resulting in our program running too soon. When we figured that out, it was mostly smooth sailing other than some technical errors. We swapped the design given to the traffic light and went about the rest

circuit diagram: ![](https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/ICP1/documentation/20190823_130653%5B2241%5D.jpg?raw=true)

Paramaters: Added a toggle command, added an extra step to the lighting and changed the ordering that it happens in
Evaluation and discussion: We had the issue of the phantom button for a bit. Before we realized what was happening we were confused. After we got it solved though, all we had were some minor code issues. Due mostly because we tried to find a way to make the code stop too

Conclusion: We struggled slight in the initial set up, but as we progressed, we found ourselves overthinking things, bringing us to a slower end to our project. But by the end, we learned out to set up and program the arduino with simple commands and I was able to grasp the concepts of high and low voltage moving to analoug and digital

Video link: https://github.com/rmbgdf/IOTRobtics-CS490/blob/master/ICP1/documentation/20190823_124432.mp4?raw=true