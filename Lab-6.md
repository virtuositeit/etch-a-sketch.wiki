# Lab 6  

Eric Jui-Chun Chien  
Net ID: jc3256  

## Part A. Node Canvas  

### Where in this code does the drawing occur?   
In the client.js file, where Javascript receives new x, y values from the sensor code and instructs the drawing on the canvas.  

### What are the inputs to the drawing function?   
The x, y position values received from the sensor code.  

### How can the screen be cleared?   
When the server code receives a string 'rst' from Arduino, it will send 'reset' to client.js. client.js will then clear the canvas container.  

## Part B. Etch a Sketch  

### Describe which sensors you are using as inputs and why.   
We are using two potentiometers and a force sensitive receiver. Potentiometers can generate a range of values, and the force sensitive receiver will only trigger reset message when a certain level of pressure is reached.  

### In what format does the server expect the X & Y values from the Arduino?  
A string with X, Y values separated by a comma ','.

### What else does the Arduino need to do? The sensorCode folder has an almost working example. 
Arduino continues to read analog data from the sensors, and sends new data to a pre-defined port on the server when certain conditions are met.  

### What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code? Why?  
The effective output range of X and Y should correspond to the screen or window size of the client. The input range from the potentiometers are fixed, so it'd be a good idea to do the mapping and conversion in the client-side JavaScript code, as client-side code can get the height and width of the client's screen and window.  

### How often do you need to be sending data from the Arduino? 
Only when new x value or y value is detected from the sensors.  

### Include a copy of the Arduino code, and a copy of your Server and client side code  
[sensorCode.ino](https://github.com/virtuositeit/etch-a-sketch/blob/master/sensorCode/sensorCode.ino)  
[client.js](https://github.com/virtuositeit/etch-a-sketch/blob/master/public/client.js)  
[index.html](https://github.com/virtuositeit/etch-a-sketch/blob/master/public/index.html)  

## Part C. Make it yours  

### Add a feature. (If you're working in a group, add as many features as you have people in your group.)
We added three optional colors on the webpage for users to choose from, and three stroke size to switch between.  

### Upload video of your Etch-a-Sketch in action, being used by someone else in the class!
[Video Link](https://youtu.be/EZtGggR00Pw)