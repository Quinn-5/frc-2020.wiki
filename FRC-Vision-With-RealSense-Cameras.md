# FRC Vision With the RealSense Camera
This page exists to document the process used to set up, program, test, and implement the Intel RealSense Depth Camera for use in the FRC 2020 game, Infinite Recharge.

Please note that reading through everything here is not necessary. This only exists to document the process I went through. It may or may not be relevant to your use case.
## Contents
* Prerequisites
* Setting up the environment
* Testing with OpenCV and GRIP
* Raspberry Pi
* Robot communication and video feeds
* To be expanded upon
## Prerequisites
Hardware - An Intel RealSense camera, a Raspberry Pi, and a computer are all the hardware you'll need for testing, other than your robot itself

Python - Though the RealSense API, as well as OpenCV have support in other languages (Namely C++), Team 166 opted to use python for our purposes. Should you opt to use another language, you will find ample support online.

Linux - Prior knowledge of GNU/Linux operating systems and the command line, while not explicitly necessary, will aid greatly in troubleshooting issues once testing moves to the Raspberry Pi. Looking up online tutorials may help with this, or you can set up a virtual machine to experiment safely with a GNU/Linux system.
## Setting up the environment
Assuming you have a Python environment properly configured, you should be able to install all necessary python libraries with the following command
### Windows
`py.exe -m pip install -U pyrealsense2 opencv-python numpy pynetworktables`
### Linux
`python3 -m pip install -U pyrealsense2 opencv-python numpy pynetworktables`

If neither of these commands work, ask a mentor about adding Python to your PATH, They'll know what to do.

Next, to get the camera up and running. From the Intel RealSense [Website](https://www.intelrealsense.com/sdk-2/#tools), download the Intel RealSense Viewer, and plug the camera into a USB 3.0 port on your device. From here, you can view the camera feed, manually change the camera's settings, and take pictures with the camera. However fore now, all you need to figure out is how to turn off auto-exposure. once completing this, you can move on, though you may want to spend some time in the program, learning the camera's features, and the program's interface.

One final program you will want to install is called [GRIP](https://github.com/WPIRoboticsProjects/GRIP/releases). This is a visual interface for OpenCV - An image processing library you will most likely end up using heavily for your vision system.