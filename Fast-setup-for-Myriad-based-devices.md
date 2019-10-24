This page guides you in a step by step fast setup to get your Myriad based device working with ROS!<br>
***Compatible devices:***
- Intel Neural Compute Stick (Myriad2);
- AAEON AI Core (Myriad2);
- Intel Neural Compute Stick 2 (MyriadX);
- AAEON AI Core X (MyriadX).
<br>

**N.B.** Steps are the same for all devices
<br>

## 1. What do you need?

- a computer or SBC with Ubuntu 16.04 or 18.04 and ROS Kinetic Kame or Melodic Morenia respectively;
- a supported device.

During development two configurations had been fully tested using OpenVINO from 2018 R1 to 2019 R3:
- AAEON UP Squared with AI Core X (check this [kit](https://up-shop.org/home/307-up-squared-robomaker-developer-kit.html));
- Generic laptop (Intel Celeron N4100) with Intel Compute Stick.
 
## 2. Setup

### 2.1 Install OpenVINO

Follow official "getting started" guide linked [here](https://software.intel.com/en-us/articles/get-started-with-neural-compute-stick).<br>

**IMPORTANT:** when run `./install_GUI.sh` please run as `sudo ./install_GUI.sh` and setup everything in `/opt/intel` <br>

**NOTE:** when run `./demo_squeezenet_download_convert_run.sh -d MYRIAD` you will get some errors; please run `sudo ./demo_squeezenet_download_convert_run.sh -d MYRIAD` instead.<br>
You will get an error at the end but you can test that Myriad interface works.<br>
Check following image, something similar will happen:
![terminale_error](https://user-images.githubusercontent.com/9216366/67529601-e7844280-f6bc-11e9-9cfc-da49c5fb52ea.png)<br><br><br>

### 2.2 Install ros_openvino
Assuming your ROS workspace is initialized and called "catkin_ws", open terminal and type:
`echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc` <br>
`echo "source /opt/intel/openvino/bin/setupvars.sh" >> ~/.bashrc` <br>
`source ~/.bashrc` <br>
<br>
At this point your environment variables are setted.<br>
<br>
Type:<br>
`cd catkin_ws/src` <br>
`git clone https://github.com/gbr1/ros_openvino` <br>
`cd ..` <br>
`catkin_make` <br>
`catkin_make install` <br>
<br>
Now power-off or restart your computer, it is required to get everything working.<br>
<br>

## 3. Test
If you have a realsense camera, plug into your computer, open a terminal and type:<br>
`roslaunch ros_openvino myriad_demo_realsense.launch`<br>
<br>

Or if you have a webcam, test by typing:<br>
`sudo apt-get install ros-kinetic-usb-cam`<br>
`roslaunch ros_openvino myriad_demo_webcam.launch`<br>
<br>
<br>
Enjoy!


