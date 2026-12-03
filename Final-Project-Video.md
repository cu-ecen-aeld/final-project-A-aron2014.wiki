##Video Outline
[Project Demo Video](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/aapi3713_colorado_edu/IQC7Kw1PrCgeSIZ-I7w_uwjnAUnjAU9Gckk-jwvIdAwYJRQ?e=ZeMINf)

## Video Outline
This video demonstrates: 
 - Overview of the project layout
 - Connecting to the Raspberry pi and reading system status
 - Published Lidar scans in Rviz2 and subscriber node

## Challenges
My most difficult challenges when implementing this project were: 
- Navigating ROS2 Middleware to enable communication between machines
- Writing driver code in C that needed to also be used inside of a C++ ROS2 Node
- Writing a custom parser for a lidar

## Lessons learned
- It's often better to use an open-source driver
- Troubleshooting Kernel module issues is quite tricky and tedious