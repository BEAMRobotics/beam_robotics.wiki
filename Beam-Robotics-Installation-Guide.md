Beam Robotics contains installation scripts to automatically install and configure the environment for certain packages. The currently supported automatic installation scripts can be divided into:
   *  Beam Robotics full installation
   *  Inspector gadget installation to collect scans
   *  Beam Robotics full installation on robot (to work with hardware)
   *  Component install scripts

**Note: A computer with four or more processors and eight or more gigabytes of RAM is required. Ubuntu 16.04 is required for installation. More recent versions are not compatible with our software.** 

## General Recommendations

1. Clone packages into a folder titled projects (e.g. `~/projects`)
2. Clone any software required into a software folder (e.g. `~/software`). The automated install scripts used for beam robotics will store necessary software files in this location.

## Instruction for Installations

Before you install any beam code from github, you will need to generate an ssh key on your machine and add this key to your github account. Please see the following for [instructions](https://help.github.com/en/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

### Beam Robotics full installation
0. You will likely need to setup an ssh key on your computer to get started with Beam. Follow Github's tutorials for [generating an SSH key](https://help.github.com/en/enterprise/2.16/user/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and [adding an SSH key to your Github account](https://help.github.com/en/enterprise/2.16/user/articles/adding-a-new-ssh-key-to-your-github-account).

1. Clone the Beam Robotics repo somewhere on your machine using:  
`$ git clone  --recursive https://github.com/BEAMRobotics/beam_robotics.git`
   - It is recommended to clone this under a projects folder, so the location is: ~/projects/beam_robotics
2. Navigate to the beam_robotics folder  
   - E.g. `$ cd ~/projects/beam_robotics` if following recommended file structure
3. Run `$ bash ./scripts/install.bash`

Note: There are currently two installs that are commented out in install.bash
1. `install_gflags_from_source`
2. `install_libwave`

ros-cartographer (an open-source SLAM solution outside of beam_robotics) depends on (1.) and should be uncommented if ros-cartographer is to be installed. (2.) is a legacy library and is currently not in use. 

### Ros_drivers install to collect scans with inspector gadget  
1. Clone the ros_drivers repo on the robot computer  
`$ git clone --recursive https://github.com/BEAMRobotics/ros_drivers.git`  
   - It is recommended to clone this under a projects folder, so the location is: ~/projects/ros_drivers  
2. Navigate to the ros_drivers folder  
   - E.g. `$ cd ~/projects/ros_drivers` if following the recommended file structure  
3. Run `$ bash ./scripts/install_ig.bash`  

### Additional optional installations to improve the robot 
1. **Robot Upstart:** setup the robot to automatically be able to drive on startup (via. <http://docs.ros.org/jade/api/robot_upstart/html/>)  
`$ rosrun robot_upstart install husky_base/launch/base.launch`  
Once robot_upstart is installed base.launch should launch on startup. It can also be controlled manually using:  
`$ sudo service husky start`  
`$ sudo service husky stop` 

### Beam Robotics full installation on robot (outdated)  
1. Clone the Beam Robotics repo on the robot:  
`$ git clone  --recursive https://github.com/BEAMRobotics/beam_robotics.git`  
   - It is recommended to clone this under a projects folder, so the location is: ~/projects/beam_robotics  
2. Navigate to the beam_robotics folder  
   - E.g. `$ cd ~/projects/beam_robotics` if following recommended file structure  
3. Run `$ bash ./scripts/install.bash robot`  
   - The flag robot will tell the install script to install necessary requirements for working on the robot computer  

### Component install scripts (in development)
* Each major component inside beam_robotics should have its own install script. 
* If you want to install a single component without installing all of beam_robotics, clone that component and run the script using
`$ bash scripts/install.sh`
* The script should install all the dependencies you need for that component. Please open an issue in [beam_install_scripts](https://github.com/BEAMRobotics/beam_install_scripts) if that is not the case for the component you are trying to install.


