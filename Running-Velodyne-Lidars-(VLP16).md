Refer to the following notes for general instructions for running VLP16 Velodyne lidars. 

## Running VLP 16 Lite only:

1. How to config network:
      - Do not plug into a router or switch, as it will result in network disruptions
      - Plug in directly to computer
      - Manually set your ethernet port to an IP: 
             - `sudo ifconfig eth0 192.168.1.100`
      - Create a route to lidar’s IP: 
             - `sudo route add 192.168.1.201 eth0`
    
The above actions must be performed every time the connected computer or network is restarted; as well as in the case that the Velodyne itself is unplugged or restarted. **NOTE:** Ubuntu's network manager will sometimes try to reconnect randomly and will mess up the configuration. To avoid this, you can turn off the network manager once the lidars are connected by running: `sudo service network-manager stop`

2. To configure two lidars simultaneously, scripts have been made that can do this automatically
    - See: https://github.com/BEAMRobotics/ig_collect_scans/blob/36c998807ddc5519084b1fc22dcea9595ea539d1/scripts/config_eth_ig.sh
    - note that you need to input the proper name of each ethernet port into this shell
    script first using ifconfig and check where each lidar is plugged into. This will differ with each computer.

## How to run lidar in ROS and view data: 
1. Convert calibration file into .yaml format:
- `rosrun velodyne_pointcloud gen_calibration.py /path/to/Velodyne/VLP16_High_Res/VeloView-VLP-16-HiRes.xml`
- Run:
    - `roslaunch velodyne_pointcloud VLP16_points.launch calibration:=/path/to/velodyne/velodyne_pointcloud/params/VLP-16-Lite.yaml`
- Run:
    - `rviz with topic: /velodyne_points and fixed frame velodyne`

## Running two Velodynes:
1. When running two Velodynes, each lidar requires a different IP address and port number. The following configuration is feasible combination: 
- Vertical Lidar:
    - 192.168.1.201
    - Port 2368
- Horizontal Lidar: 
    - 192.168.1.202
    - Port 2369
2. Ensure that the port number is set correctly in the launch file as well as on the web server of the lidar (enter IP address of Lidar into the browser when you are connected to the sensor to view web server settings)

*Author: Nick Charron*

*Last Edited: 18 Feb 2019*