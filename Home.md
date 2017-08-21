		



Date of Submission:
22 Aug 2017
Prepared for:
Dora
Class:
DIT/FT/3A/41
Submitted by:


Student ID
Name
1514531
Gabriella Sussman
1529731
Tan Yong Wee
1551693
Weng Zhi Wei

Table of Contents

Section 1
Overview of project	2
Section 2
Hardware requirements	8
Section 3	8
Setup	8
Section 4
How to Setup IBM Bluemix	9
Section 5
How to Setup the Light Control	10
Section 6
How to Setup the LDR	18
Section 7
How to Setup the NCF card reader	19
Section 8
How to Setup the Chat	21



Section 1
Overview of project



Where we have uploaded our tutorial

https://github.com/Po-Ta-To/NoName



Why have we chosen to upload to this site

As github is a large community with a lot of passionate developers wanting 



What have we uploaded

Project Files Uploaded:

How to set-up the web interface:

Step 1: Install Watson IOT into your RPi

Open a Terminal window and install the following Node‐RED nodes on your RPi  using this code:
 sudo npm i -g node-red-contrib-ibm-watson-iot 

Once installation is successful, reboot your RPi using this code:
 sudo reboot now 

Open a Terminal window and start Node‐RED on your RPi  
node‐red start 

If it is successful, it will show a log similar to this in the terminal:

To access the node-red in your raspberry pi, enter <YOUR IP>:1880 and you will be shown this page:



Step 2: Creating your IBM Watsons IOT Web App

Go to: https://console.bluemix.net/catalog/ and navigate to the Internet of Things page and click on the Internet of Things Platform




There are 3 table you will need to create in your database:

Create table account(
	cardId text not null,
	userId text not null
)

Create table cardAccessLog(
	id int not null identity(1,1),
	cardId text not null,
	classId text not null,
	logDataTime datetime not null
)

Create table temperature(
	id int not null identity(1,1),
	datetime_value datetime not null,
	celsius text null,
	fahrenheit text null
)



What is the application about?

The application is a smart classroom application that allows teachers to automatically turn on the lights



Summary of the steps that will be described

Provide a bullet list of the steps that will be covered in the other parts of this tutorial



Section
Description



Overview








Sections x to x provides the step-by-step instructions to set up the application



Hardware requirements
Provides overview of hardware required



Setup
Provides overview of how to setup the application



How to Setup IBM Bluemix
Provides overview of how to setup the application



How to Setup Light Control
Provides overview of how to setup the controlling of the lights
6)
How to Setup LDR
Provides an overview of how to setup the LDR and collect the real time light levels
7)
How to Setup the Database for NCF card reader
Provides an overview of how to setup the database and the NFC card reader
8)
How to Set up Chat 
Provides an overview of how to create the chat app 



How does the final RPI set-up looks like?

Provide a photo of your final RPI set-up



How does the web or mobile application look like?


Classroom webpages: 
http://noname2.eu-gb.mybluemix.net/classroom_gabby
http://noname2.eu-gb.mybluemix.net/classroom_zw



Section 2
Hardware requirements 

Hardware checklist

2 x RaspBerryPi
4 x LED
1 x LDR
2 x Card Reader
2 x 
Section 3
Setup






Section 4
How to Setup IBM Bluemix

Org: pxn6i3
Url: https://pxn6i3.internetofthings.ibmcloud.com
Node-red flow for IBM Bluemix: https://noname2.eu-gb.mybluemix.net/red/#

Step 1: In the bluemix IoT console, goto devices and click on add device. Then click on create device type and create a new device type.



Step 2: Then create devices according to the device ID as shown below, with auth token as: authtoken-gw-name





Section 5
How to Setup the Light Control



Step 1: Copy and Paste the flow from the file named “LightControl-IBM.text”:

An example of the result of the flow is shown below:


DOCUMENTATION/EXPLANATION:

HTML Input Node (LOCALHOST Node-Red)


This will display each template in a different page as shown below.


Template Node (IBM Bluemix Node-Red)

To control the status of the light, we will be using a form using the “POST” method AJAX request to inject the values into the URL. Below is what the form’s code looks like for classroom 1 (Zhi Wei)



(The HTML output)

WatsonIoT Input Node (LOCALHOST Node-Red)

Copy and Paste the code from LightControl-LH.txt file into Imports > Clipboard


For each raspberry pi used, the input to be copied and pasted, which can be found here at this link: , should be copied and pasted to the localhost of each raspberry pi’s node-red.



Set the settings to connect as a “Gateway” and Subscribe to “Gateway commands”. The command will be “LED1C2” (aka for LED #1 in classroom 2, Gabby). 

Function Node (LOCALHOST Node-Red)


As the input will be sent in a string format (“1” or “0”) we use the parseInt() function to convert it into an integer such as 1 or 0, as the input needs to be an integer.

RPI-GPIO Out Node (LOCALHOST NodeRed)

In the rpi-gpio out node, it connects the function and input value and sends it to the led light that is connected to the selected GPIO pin, in this case, the led light is connected to Pin 16, GPIO23. For each LED’s flow, the rpi-gpio node should be configured so that it is connected to the LED’s respective pin.

Example

For example, when “on” is selected for the LED 1 (green) and “off” is selected for the LED 2 (red), once the form is submitted, it will send an AJAX Post request to the URL where the parameters “LightStatus1C1” and “LightStatus1C2” will be extracted from the URL visa POST, and published through the watsonIoT Out Node in the IBM bluemix node-red. The Raspberry Pi Subscribes to this topic/message by using the input watsonIoT Input node in the Raspberry Pi’s Localhost Node-Red to retrieve the data published by the watsonIoT Output node.






(Both lights are turned on, but when the form is submitted to turn on the green and turn off the red, the red light will be turned off once the form is submitted using POST Method and the page will refresh. Below is the debugger node’s logs, which shows the input values being sent from the watsonIoT node.


(The debugger log in localhost which shows the input values received from IBM Watson Node)


Section 6
How to Setup the LDR

Setup the LDR as shown in the diagram above.

Input (LOCALHOST Node-Red):
Copy and paste the contents of the file “LDR-LH.txt” and import the the clipboard of your RPi’s Node-Red. It will look like this:

The values of the LDR are sent to the blue watson IOT output node as an event with the following settings and inputs:

The function node, which converts the input into a json friendly input, will have its input published in the events log in the device log in the watsons IoT Dashboard, as shown below in the screenshot, where 210 is the LDR light value.




The light values are updated and shown in real time in the page /sensors/light on localhost:


Section 7
How to Setup the NCF card reader
Before we start, please download the source file from the github.

Step 1.
in your breadboard, follow this few diagram



Step 2. 
for your dbconnect.py to work with your mssql, in your raspberry Pi, 

install those python libraries :

sudo apt-get --assume-yes update
sudo apt-get --assume-yes install freetds-dev freetds-bin
sudo apt-get --assume-yes install python-dev python-pip
sudo pip install pymssql

source: https://docs.microsoft.com/en-us/sql/connect/python/pymssql/step-1-configure-development-environment-for-pymssql-python-development

Step 3.
Open dbconnect.py and enter your database info
conn = pymssql.connect(host='yourhost',database='yourdatabase',user='yourusername',password='yourpassword')

Step 4.
run python rfid.py at your raspberry console.

Section 8
How to Setup the Chat


copy and paste the file “chat.txt” by importing it into the IBM node-red flow.

In the first row, we have three nodes, WebSocket in, Function and WebSocket out

These are the blocks responsible for creating the communication channel and processing the messages in real-time using the WebSocket protocol. The Function block is very simple. It only removes the value for _session from the msg object so that the message is broadcast to all clients connected to the WebSocket.
The HTTP in node ([get] /chat) creates an endpoint to receive GET requests and forwards those requests to the Template. The HTTP out node creates the proper response to be sent back to the user after the template has been rendered.
The template can be broken into three parts: page structure, message handling, and visual.
The page structure is a simple HTML page that contains a div that will receive all the chat messages, and a footer that holds the fields for sending messages.
Message handling is done using JavaScript. First, we open a connection to the WebSocket endpoint we created using Node-RED.

Next, we register event handlers for the ws object to handle events such as opening and closing connections with the server and receiving new messages.

When the user sends a message we create an object with the username and the message, which is sent to the server using the send method in our ws object.
(source: https://www.ibm.com/developerworks/cloud/library/cl-rtchat-app/index.html)



-- End of CA2 Step-by-step tutorial --

