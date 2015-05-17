# Programming of embedded systems

# Wildlife / security camera

#### IIO17000 

#### Aatu Pitkänen G3315 

#### 23.4.2015

 
# Project description
Goal of this project was to make Wildlife camera with Raspberry pi and PiNoir infrared camera. According to the original plan, camera was supposed to have switch that would change between video recording and picture taking. Also automatic sending of the recorded footage to my email was part of the original plan. However I abandoned idea of the switch around February and decided to make this project more mobile. In the current version you can choose if you want raspberry to send you email with the footage, live stream video over network or just save the footage on your MicroSD card.

# Flowchart
  ![](http://student.labranet.jamk.fi/~G3315/Camera/FlowChart.JPG)

# Gantchart
 ![](http://student.labranet.jamk.fi/~G3315/Camera/Gant.JPG)

 

# Hardware and setup
#### 1.	Raspberry pi model B+
#### 2.	PiNoir infrared camera
#### 3.	PIR infrared motion sensor (HC-SR501)

##### Technical details:

* Input Voltage: 4.5V - 20V
* Current Draw: <50µA
* Digital Output: 3.3V (High)
* Digital Output: 0V (Low)
* Working Temperature: -15°C to 70°C
* Delay Time: 0.5 - 200 Seconds
* Sensing Angle: 100° Cone
* Range 5m - 7m

![](http://student.labranet.jamk.fi/~G3315/Camera/PIR.JPG)
![](http://student.labranet.jamk.fi/~G3315/Camera/PIR2.JPG)
_above pictures from modmypi.com_

 (HC-SR501) PIR infrared motion sensor was used for motion detection in this system. It was ordered from www.modmypi.com with price 2.99£. From screws in picture (2) you can adjust the sensitivity and detection range of the sensor between five and seven meters.  Red wire goes to PIR-VCC (3-5VDC in), Brow wire in the middle is PIR-OUT digital output and black wire is for ground (PIR-GND).


![](http://student.labranet.jamk.fi/~G3315/Camera/IO.jpg) 


From above picture you can see which io-pins you need to connect your PIR-sensor in order for this camera system to work. Sensor was configured and tested using code in picture (5). When the sensor detects movement, console prints out ”Motion detected!” and sleeps for one second before it activating again. Sleep is just for debugging so the console will not get spammed full of “Motion detected” messages.
![](http://student.labranet.jamk.fi/~G3315/Camera/testi.jpg)(5) 

# Software
* Python 2.7 imports
  * from Tkinter import *
  * time
  * picamera
  * RPi.GPIO as GPIO
  * socket
  * smtplib
  * email.mime <br>

Project code was written in python. I made several different functionalities for the camera. First I made simple video and picture taking to raspberrys sd-memory.  Next step was to research how to make program that sends email to me after it has taken new picture/video.

![](http://student.labranet.jamk.fi/~G3315/Camera/email.jpg)

With above code camera starts recording when sensor detects movement and records for 30 seconds. After recording is done it sends the recorded file to my email as an attachment. This version uses Googles smtp mail server for email handling. Thing that limits this email functionality the most is the size of the email attachment which cannot be bigger than 20mb when using gmail. You can send longer videos by cutting down the quality (line 15) and/or reducing recorded frames per second (camera.framerate = 20).
You can use this code by replacing sender/receivers on line 25/26 and username/password in lines 35/36 with your own. Email sending doesn’t work on JAMK school network since the ports have been blocked there.

I made two sides for streaming functionality, server side which runs on windows and plays the received video stream with VLC-player.  You need to tell exact path of your VLC-player in order for this to work on windows. I recommend NOT to install it on path name that has white spaces in it for example (“Program files”) since it causes problems when my script tries to launch it from the cmd line. 
(7) ![](http://student.labranet.jamk.fi/~G3315/Camera/server.jpg)

(8)  ![](http://student.labranet.jamk.fi/~G3315/Camera/client.jpg)

Code (7) is for server side where you can watch the video stream and code (8) is raspberrys side. If server side and raspberry pi are not in the same network you need to replace socket.gethostname() in both files with ip address of the Stream server in this case you need to start StreamServer from StreamServer.py file instead of exe since the changes won’t take place in the exe file.  Value in camera.wait_recording is the streaming time in seconds. Stream server in windows needs to be started before the raspberry side. I made .exe file for the server so you can start it on windows with just one double click. The main program script in Raspberry needs to be started from console but it has a simple graphical user interface and all of the functions combined and working. Main program can be found here:
https://github.com/AatuPitkanen/Valvontakamera/blob/master/gui.py
![](http://student.labranet.jamk.fi/~G3315/Camera/UI.jpg)
# Issues
* Gmail blocked my app as unknown source
  * Solution: Change google account security settings
![](http://student.labranet.jamk.fi/~G3315/Camera/googlesecurity.JPG)
* I'm using websockets for Streaming functionality and it doesn't work on JAMK network (ports blocked?)
  * Solution: ??
* Same thing with email sending

# Instructions
### First time
##### Setting up wifi: 
* go to raspberry Desktop --> click wifi config --> Scan --> Double click your wifi --> Enter your wifi password (PSK = password) --> add --> connect

##### 1. All of the Python files can be found here:
**_https://github.com/AatuPitkanen/Valvontakamera_**
##### 2. Download/copy the gui.py file to your Raspberry
#####    OR clone my repository: 
* _git clone https://github.com/AatuPitkanen/Valvontakamera.git_

##### 3. make folder on your desktop called: camera (all videos and pictures will be saved here)
##### 4. Open Linux terminal (LxTerminal)
##### 5. Do this if you want to control camera remotely (from another pc). otherwise skip to part 6
* sudo apt-get install tightvncserver
* (wait for the install)
* vncserver
* enter password you want to use
* install vncserver(viever) for windows http://www.uvnc.com/downloads/ultravnc/111-download-ultravnc-1205.html
* open ultraVNCviewer in windows --> enter raspberry pis ip address and port. Default port is 1. (for example 192.168.0.10:1) --> click connect --> give password you set earlier

##### 6. Go to the folder where gui.py is located: (For example Desktop)
* _cd Desktop_

##### 7. Run program:
* _sudo python gui.py_

You may need to install some missing libraries (console will tell you exact command "wget ..." when you try to launch the program)
##### 8. Program should run now!

*  Enter your email address and password for your email and receiver (Camera uses this to send email, can be same as receiver use Gmail address)
* Enter stream host name and port 8000 if you want to use live streaming
* Choose Which property you want to use (Record video, take pictures, Record video and send it as email attachment etc.)
* get dist folder from my repo to your windows and start StreamServer.exe from dist folder. First textbox is for stream hostname/address and second one is for port. Recommended 0.0.0.0 and 8000, listens to all connections. --> listen to stream and find your VLC player exe.
* Finally click “Start stream” button from raspberry ui.

You can find your hostname in windows cmdline:
* ipconfig -all
![](http://student.labranet.jamk.fi/~G3315/Camera/hostname.JPG)

### Coming back 
##### Start pi
##### open linux console and give following command:
##### vncserver
##### Connect to pi from another pc with vncviever
 
# Conclusions
* I might keep developing this as a hobby for my own purposes.
* Everything works as intended
* System would still need some kind of battery if I want to use it some place without power grid. 
* Graphical UI could need some improvement