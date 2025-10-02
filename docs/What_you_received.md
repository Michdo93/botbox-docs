# Quick Start Guide

Here it is a list of the things you should have received:

1. A strong plastic suitcase with three Fastbot PRO wheeled robots inside
3. Six white cubes with QR codes
5. A floor layout
6. Thirty panels with 50 connectors
7. A white robot arm with a Raspberry Pi controller and a platform (only in `ULTIMATE` version)
3. A conveyor belt with a Raspberry Pi controller (only in `ULTIMATE` version)
4. Two additional floor layouts (only in `ULTIMATE` version)
5. A set of 6 batteries (received on a separated package)
6. Several EXTRAS

![](images/botbox_all.JPG)

Check that you received all the material

# Setting the lab up

All the robots are ready to work with ROS2 from minute one. But first, **you need to connect them to your wifi**

After unpacking all the elements, do the following

## I. Mount the physical lab

You need to get the physical lab mounted. Check this video to learn how to do it (very simple process)

<iframe width="560" height="315" src="https://www.youtube.com/embed/pCXmkhq6qFs" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>   

## II. Set the wifi for each robot

### Setting the wifi for the wheeled robots

The wheeled robots are called Fastbots.

To set the wifi of the Fastbots:

* Remove the SD from Fastbot-1. You can find it here:

<img src="images/sd_card.JPG" width="400">

<div class="warning" style='background-color:#E9D8FD; color: #69337A; border-left: solid #805AD5 4px; border-radius: 4px; padding:0.7em;'>
<span>
<p style='margin-top:1em; text-align:center'>
<b>IMPORTANT</b></p>
<p style='margin-left:1em;'>
Do not mix the SD cards. Each SD card is specifically configured for a given robot.
</p>
</span>
</div>

#### Steps for wifi connection:
1. Insert the SD card in your computer, and look for writable device that appears in your PC

![](images/system-boot.png)


2. Access the SD at the folder `/writable/etc/netplan`
3. Open the file `60-cloud-init-dhcp.yaml`. You must have permissions to modify it.
4. Look for wifis and replace the `REPLACE_WITH_YOUR...` with your WiFi network (SSID) and password.


```
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    renderer: networkd
    version: 2
    wifis:
        wlan0:
            access-points:
                "REPLACE_WITH_YOUR_SSID":
                    password: "REPLACE_WITH_YOUR_PASSWORD"
            dhcp4: true
            nameservers:
                addresses:
                - 8.8.8.8
                - 1.1.1.1
                - 180.76.76.76 # Baidu
            optional: true 
```

5. Save the changes, remove the SD from your computer and insert it back into the robot

<div class="warning" style='background-color:#E9D8FD; color: #69337A; border-left: solid #805AD5 4px; border-radius: 4px; padding:0.7em;'>
<span>
<p style='margin-top:1em; text-align:center'>

<p style='margin-left:1em;'>
Repeat the same process with all the robots, including the robot arm and the conveyor belt
</p>
</span>
</div>

## III. Switch the robots on

### 1. Switching the wheeled robots on

The switch to switch on the Fastbots is located here

![](images/switch_on.JPG)

* Once switch on, wait until they completely boot up. Once they boot up, you can do an `ssh` to them and check that everything is working
* But first you need to know their IP address

#### Get FastBot IP address
Now that the FastBot connected to your WiFi, you need to know its IP so you can access it.

* For this, download the app Network Scanner on your phone, available in Android and iOS.
* Turn on the Raspberry Pi and wait around 2 to 3 minutes for it to boot.
* In the app, scan your WiFi network and look for a hostname with the name fastbot. Make sure that your phone is connected to the same wifi network as the Fastbot.
* Write down the IP below it.


* All Fastbots have the same `username` and `password`

`username: fastbot` <br>
`password: theconstruct`

> ssh  fastbot@\<your\_robot\_IP\>

* Then check that all the topics are there

> ros2 topic list

* Then check that you can move the robot

> ros2 topic pub /fastbot\_1/cmd\_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}, angular: {z: 0.15}}" -r 10    



### 2. Switching the arm robot on

The robot arm has two elements that need to be switched on:

* The robot arm itself
* The Raspberry Pi that controls it

<div class="warning" style='background-color:#E9D8FD; color: #69337A; border-left: solid #805AD5 4px; border-radius: 4px; padding:0.7em;'>
<span>
<p style='margin-top:1em; text-align:center'>
<b>IMPORTANT</b></p>
<p style='margin-left:1em;'>
Make sure that the robot arm lies more or less flat (no joints turned over itself)
</p>
</span>
</div>

3. Power the arm robot with its power supply provided
4. Make sure that in the screen of the robot arm appears the message `Atom: ok`
	5. If it doesn't, press the right button, then press it again (that means `Exit -> `)
	6. If the screen still doesn't say `Atom: ok` then check the [myCobot 280 manual](https://docs.elephantrobotics.com/docs/mycobot_280_pi_en/) to debug the situation you are facing
7. Power the Raspbery Pi of the arm robot
2. Connect the provided USB cable from the Raspberry to the arm
3. Wait until the robot arm reaches the initial standing position automatically (may take a while)
4. At this moment, the robot is ready to be used

Once they boot up, you can do an `ssh` to the arm Raspberry Pi and check that everything is working.

The password and username for the robot arm Raspberry Pi are:


`username: theconstruct` <br>
`password: theconstruct`

> ssh  theconstruct@\<your\_robot\_IP\>

* Then check that all the topics are there

> ros2 topic list

* Then check that you can check that the robot is publishg the `joint states`

> ros2 topic echo /robotarm1/joint\_states  

### 3. Switching the conveyor belt on

The robot arm has two elements that need to be switched on:

* The conveyor belt itself
* The Raspberry Pi that controls it

3. Power the conveyor belt with its power supply provided
7. Power the Raspbery Pi of the conveyor belt
3. Wait until the Raspberry Pi has booted
4. At this moment, the conveyor is ready to be used

Once they boot up, you can do an `ssh` to the conveyor Raspberry Pi and check that everything is working.

The password and username for the robot arm Raspberry Pi are:


`username: theconstruct` <br>
`password: theconstruct`

> ssh  theconstruct@\<your\_robot\_IP\>

* Then check that all the topics are there

> ros2 topic list

* Then activate/deactivate the conveyor calling its service`

> ros2 service send_goal 
> 

The conveyor belt should start moving.

To stop the conveyor belt from moving just send another goal with oposite value

## IV. How to change the ROS\_DOMAIN\_ID

In case the Botbox Lab is interferring with other robots and labs that you may have, you can set the robots in a different domain and prevent the interference.

To change the ROS\_DOMAIN\_ID, you will need to change that in the docker configuration files of the robots. For that, you need to access the SD card of the robots:

* Remove the SD card from the robot and insert it into your computer
* Go to the writeable device mounted

![](images/system-boot.png)

* Go to the file `~/git-repo/fastbot/docker/docker-compose.yaml` and edit it
* Add a line below the line 
	
	`- ROBOT_NAME=fastbot_1`

That line you need to add is:

` - ROS_DOMAIN_ID=<YOUR DOMAIN ID>` 

substituing the `<YOUR DOMAIN ID>` by the number of the domain you want your robots to work on.

The file should look like this:

```
...
environment:
      - ROBOT_NAME=fastbot_1
      - ROS_DOMAIN_ID=<YOUR DOMAIN ID> # <- Add this line with your domain ID
      # Uncomment environment variables below if robot is registered with The Construct's Real Robot Service
      #- RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
      #- CYCLONEDDS_URI=/var/lib/theconstruct.rrl/cyclonedds_husarnet.xml
    group_add:
...
    
```
 
 * Repeat the process with the other robots of the lab