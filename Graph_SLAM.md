# Graph SLAM

This wiki explains how to use the graph slam package located at: https://github.com/nickcharron/ig_graph_slam.git

ig_graph_slam was built specifically for inspector gadget data, however, it has been designed to be a generic graph slam solution. It has been tested on IG data and Autonomoose data. You should be able to use any platform with this code by only changing parameters in the config file.

## Dependencies

The following software is currently needed to run ig_graph_slam:
* kindr
* gtsam
* ceres
* geographiclib
* libwave

Install scripts for the above dependencies can be found in: https://github.com/BEAMRobotics/beam_install_scripts 

## Inputs

* rosbag path: string

  the rosbag must have the following topics:

  * localization scan topic: sensor_msgs/PointCloud2
  * mapping scan topic: sensor_msgs/PointCloud2

  And, at least one of the following:
  * odometry topic: nav_msgs/Odometry
  * gps/imu topic:  INSPVAX or sensor_msgs/NavSatFix + sensor_msgs/Imu

* T_LIDAR_GPS: 4x4 array (only if using GPS data)
* T_LMAP_LLOC: 4x4 array ( static transform from localization scan frame to mapping scan frame)

If you are only performing the mapping, using previous localization results, you will also need to input:

* poses_file path: string 

## Outputs

* params.txt: file containing all the params used to run the program
* init_traj.txt: file containing the initial pose estimates collected from the bag
* gtsam_graph.dot: graph file showing the gtsam graph used to solve the localization
* opt_traj.txt: file containing the final optimized poses
* map.pcd: final output point cloud using the mapping scan topic (see inputs)
* loc_map.pcd: the localization map generated using the localization scan topic (see inputs)

## Running ig_graph_slam

There are two important things to consider before running this program: (1) bag pre-processing, and (2) config file editing.

1. bag pre-processing:

Each bag needs to be pre-processed to ensure we can initialze the pose graph well enough to run the optimizer. If we don't have a 'decent' guess of the robot trajetory, the mapping will not work. The poses can either be initialized using odometry messages or gps/imu messages. The later is only recommended if you have a high quality GPS/IMU system such as the Novatel Span. Using regular GPS + IMU will usually not give accurate enough results to properly initialize the graph. The other alternative is to produce odometry messages using either one of the two options:
  1. EKF SLAM: 
  2. LOAM:

2. config file: 

_Last updated:_ March 21, 2019, 
_by:_ Nick Charron