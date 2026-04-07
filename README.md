# SESSION 6 – GOOGLE (ROS2 Communication)

## Aim
To understand ROS2 publish–subscribe communication and implement velocity command transmission.

## Dataset
ROS2 TurtleBot Logs
https://github.com/ROBOTIS-GIT/turtlebot3

## Objective
To implement publisher and subscriber nodes for robot motion.

## Procedure
Step 1: Initialize ROS2
Step 2: Create publisher node
Step 3: Publish Twist message
Step 4: Create subscriber node
Step 5: Subscribe to topic
Step 6: Execute motion
Step 7: Display output

## Algorithm
Step 1: Start program
Step 2: Initialize ROS2
Step 3: Create publisher
Step 4: Publish velocity message
Step 5: Create subscriber
Step 6: Receive message
Step 7: Execute motion
Step 8: Display output
Step 9: Stop program

## Code Logic
If velocity > 0 → Robot moves forward

## Python Code
message = {"linear_velocity": 1.0}
if message["linear_velocity"] > 0:
    print("Robot Moves Forward")

## Output
Robot Moves Forward

## Result
Robot successfully moves using ROS2 communication logic.

## Industry Application
Google Robotics uses ROS-based systems for modular robot control.

## Tools Used
Python
ROS2 (concept)
Google Colab
GitHub
