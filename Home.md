# Welcome to the 387_final_phpoc wiki!

On this page, I will introduce PHPoc shield 2 and the goal of this project. 
I will then walk you through how you can rebuild this project, including the Arduino circuit, the step-by-step execution and compilation of the code, and the description of the software and hardware. I will also include the difficulties that I met and tasks that I failed to do during the final project. 


# Introduction of PHPoc shield 2:
![Image of PHPoc Shield 2](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/phpoc_back_front.jpg)
PHPoC Shield 2 (P4S-348 R2) can connect Arduino to the internet. It looks like a "hat" on Arduino since it has 32 needles sticking out and goes into the 32 I/O's of Arduino perfectly. This is a schematic of how the Arduino and the PHPoC Shield 2 connected: 
![connect PHPoC shield to Arduino](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/phpoc_to_arduino.jpg)
PHPoC Shield 2 allows users to use the NET remotely (wifi) and locally (Ethernet). It has Ethernet Port, Micro USB port, USB port, MicroSD Socket, Built-in Battery, SETUP Button, RESET Button, SPC Port. The demonstration graph is presented: 
![phpoc ports](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/phpoc_ports.png)
In the photo, we can see: 

1. Ethernet Port (It supports 10M Ethernet)

2. Micro USB Port (reserved port)

3. USB port (supports IEEE 802.11b/g wireless LAN)

4. MicroSD Socket (Arduino can communicate with Micro SD card directly through SPI)

5. Built-in Battery (for RTC feature)

6. SETUP Button (initiate environment)

7. RESET Button (reset)

8. SPC Port (for other PHPoC smart extensions)

PHPoC Shield 2 has an SPI interface and uses it to communicate with Arduino. It is also equipped with an embedded Web server, WebSocket server, and a PHPoC interpreter. This project will be largely built on WebSocket Server. The WebSocket Server makes it possible for us to create real-time controlled games in this project. It is also embedded with applications that allow us to initiate and change the web settings before implementation. 
After purchasing, the company should also send you a USB wifi part in the package. The picture is as followed: 
![wifi part](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/USB_wifi_part.jpg)

# Introduction of this project:
The original proposal of this project is to use PHPoC shield 2 to achieve gaming purposes on any smart device that can connect to wifi. To start, I will calibration the PHPoc shield 2 (connected on Arduino) to create a wifi connection when provided power. After calibration, the name and the password should both be personalized and it should be able to be seen on any smart device. Secondly, I will get access to the embedded codes on the PHPoc shield 2 chip using _phpoc debugger_. After, I will upload an existing program. After writing Arduino code and the circuit to connect the output of the sensors (four buttons) to phpoc shield, it should be able to run the gaming program on any device with a wifi connection. After the successful implementation, I will create two more games using javascript and upload them to the PHPoC shield. 

## The original game: 
The original game found online is two-player brick tennis. Players get points when the opponent fails to catch the ball. This game also provides two automatic bricks in the middle that will add randomness and difficulty to the game. The ball will be bounced in the opposite direction when hit any objects. The demonstration is posted here: [demonstration of original game](https://youtu.be/_dn-KCJ1sn0)

## The first game:
The first game I created is largely based on the original game. I edited the code largely to present the game in a different way. First of all, I change the general rules of the game. The two players are now in charge of two "tennis bats" instead of one. The blue player will be in charge of the left and right bricks and the green player will be in charge of the up and down bricks. Secondly, I change the original two obstacles into three. The challenge of this part is adding new bricks and assigns the controls differently. Although the task seems to be limited, this gaming design allows me to study the existing functions in the existing program and thus helping me write another game on my own. The scoring is also essential in this change. The demonstration is posted here: 

![game1_demo_short](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/game_1_demo.gif)

## The second game:
The second game that I created is more original. This is a one-player game, and the player's goal is to control the ball and make sure it does not touch any bricks that keep falling down. Originally, the player will see a red ball in the middle of the screen, the seven bricks are in the air. The bricks will fall at a constant speed. Every time a brick reaches the bottom of the screen, the player will get a +1 in their score since they successfully avoided the brick until it disappears. Also, when a brick disappears, a new brick will appear at the top, and the position is random. Every time the player gets 10 points, he/she will gain +1 at the level, meaning that the bricks will speed up a little. The ball's speed will be incremented as well since the goal is to challenge the reflection speed of the player rather than making the game impossible. Every time the player is hit by a brick, the score will be zero, the player will lose one life, and the level will be down by one (unless the level is one already). If the player loses all his "lives" (he/she originally has 10 lives), he will go back to level one, having zero scores, and re-gain his/her ten lives. If the ball hits the edge of the screen, the player will be bounced back a little and will not be able to move further. The demonstration is posted: 

![game_2_demo_short](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/game_2_demo.gif)

# Implementation and calibration of PHPoC Shield
In this section, we will connect the PHPoc Shield to Arduino, set the internet information, and try to upload the existing code the PHPoC shield. Each step is easy but essential, failing to follow might cause unknown errors during the latter operations. 

## connect the PHPoC Shield to Arduino

You need to first connect the PHPoC Shield to Arduino. The demonstration picture is:
![Arduino connected to shield](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/phpoc_to_arduino.jpg)

connect your Arduino to your computer (supplying it with power). The demonstration picture is:
![PC connect (arduino)](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/connect_to_PC_arduino.jpg)

connect your shield to your computer. The demonstration picture is:
![PC connect (shield)](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/connect_to_PC_shield.jpg)

put the USB wifi (comes with the package) on the PHPoc Shield. The demonstration picture is:
![wifi USB connection](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/wifi_connect.jpg)

push the setup button once. The demonstration picture is:
![press setup button](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/set_up_button.jpg)

connect to the wifi with your phone. The wifi should start with PHPoC. The demonstration picture is:
![set up wifi connect to it](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/setupwifi/step1.PNG)

You can see that I have already made a change to the wifi, so the name is now "game_phpoc". You need now connect to it
![Already connected](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/setupwifi/step2.PNG)

It should look like a normal wifi connection. 

Go to "192.168.0.1" in your browser now.
![browser](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/setupwifi/step3.PNG)


Go to setting page:
![Setting page](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/setupwifi/step4.PNG)

Click NETWORK
![NetWork](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/setupwifi/step5.PNG)

change the name and password. The name is at "SSID" and the password is at "Shared Key"

## download PHPoC debugger. 
The demonstration picture is:
![initial look](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/phpocdebugger/step0.png)

Connect the PHPoC debugger to your PHPoC shield:
follow this step to connect to the PHPoC shield:
![connect_to_device](![initial look](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/phpocdebugger/step1.png))

After successful connection, the view should be similar to this:
![view](![initial look](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/phpocdebugger/step2.png))

## Upload the existing files
for this run, we will upload the file with the name "phpoc_shield_code__remote_game_php_.php". The demonstration picture is:
![Upload files](![initial look](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/phpocdebugger/step3.png))
After the above step, you should choose all .php files that you want to upload. You can upload all three files at this step, but it is only required to use "phpoc_shield_code__remote_game_php_.php" for now. 


# Re-creation of an existing project (Game 1)
In this section, we will run the giving project online. The step-by-step instruction is provided. 

## connect the sensor to PHPoC
Built the following circuit:
![circui_diagram](https://github.com/zangt2/387_final_phpoc/blob/main/graphs/circuit.jpg)

Note that you have to connect to the same ports on Arduino as shown in the picture. 
Open Arduino IDE 1.8.14. Download the "387_Selina_arduino_code.ino" and use Arduino ID to compile and run it. 
Open serial printer on Arduino, and you will see the address that we need for now. 
Connect your device to the wifi that we set before, type the address given in Arduino Serial Printer, and add "/+ the game file you want to use". 
For the existing project, it should be "192.168.0.1/phpoc_shield_code__remote_game_php_.php". Then, you need to hit the connection button on the screen. After it states from "connecting" to "connected", you can start the game. If it says "connection closed", check your Arduino connection. If it shows a blank page without any game image, it means there is something wrong with the .php file that you uploaded, please check if you have changed things. 

# Edition to create a new game:
Use the same circuit as above and use the same .ino code in Arduino. The only difference is that you need to upload the file "phpoc_edited_game.php" and when you open the browser, you need to type "192.168.0.1/phpoc_edited_game.php".   

# Build another new game:
Use the same circuit as above and use the same .ino code in Arduino. The only difference is that you need to upload the file "new_game.php" and when you open the browser, you need to type "192.168.0.1/new_game.php".   

# failed attempts
During this project, besides the successful attempts that I made here, I also tried other things. The main two branches that I failed are listed below: 

1. write PHPoC library on my own
   I was going for this attempt until I found that this is redundant since there exists Phpoc.h in arduino. I ended up using it directly. 

2. use PS4 controllers to control the game
   The PS$ controller process information remotely, and unfortunatly not through wifi. A PS2 controller might work but I ran into several stores and they do not sell ps2 controllers any more. 

# Demonstration Link:
https://www.youtube.com/watch?v=sGPNvT0oH4Y

# Referrence: 
1. https://www.phpoc.com/phpoc_shield.php
2. https://www.phpoc.com/support/manual/p4s-347_user_manual/contents.php?id=network_first_setup
3. https://create.arduino.cc/projecthub/khanhhs/arduino-web-based-two-player-game-584daa
