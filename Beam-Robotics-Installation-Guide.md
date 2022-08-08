# Instruction for Installations

## Preliminary

Our installation guide is stream-lined between development machines (i.e. your laptop) and beam robots (i.e. ig2, ig_handle, roben, pierre, etc.). This allows for seemless, conflict-free software development across all platforms.  

### Minimum PC requirements
1. four or more processors
2. eight or more gigabytes of RAM

It is recommended to have a hard drive with at least 60 GB of free space for development machines (i.e. your laptop) and 500 GB of free space for beam robots

### Supported Linux Distributions
As with all robotics software development, Ubuntu is required. Our installation currently supports [Ubuntu 18.04](https://releases.ubuntu.com/18.04/ubuntu-18.04.6-desktop-amd64.iso) for development machines and beam robots. Support for Ubuntu 20.04 is in our future plans.

### Required Apt Packages
This installation guide assumes you have the following installed on your Ubuntu machine
1. git: 
```bash
sudo apt install git
```

2. openssh-server: 
```bash
sudo apt install openssh-server
```

3. gdown
```bash
sudo apt install python-pip && pip install gdown && pip install --upgrade gdown && reboot
```

Items 2 and 3 are required when installing software and working with beam robots

### SSH key
Before you install any beam code from github, You will likely need to setup an ssh key on your computer. Follow Github's tutorials for [generating an SSH key](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and [adding an SSH key to your Github account](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

## Virtual Machine
If you cannot install Ubuntu onto a development machine or you are testing our installation scripts, we offer a simple virtual machine environment to develop within. The virtual machine is created in VirtualBox, which you may download [here](https://www.virtualbox.org/wiki/Downloads). Once downloaded and installed, download one of the virtual machines listed below
1. [Ubuntu 18.04](https://drive.google.com/file/d/1c2TcTd-GWshLHG7keqTDzkYxw16iwL_W/view?usp=sharing) 
2. Ubuntu 20.04 (TBD)

Virtual machines come with git and openssh-server, though you still need to run through the process of generating and adding an SSH key to your virtual machine.

## Installation
Beam Robotics contains installation scripts to automatically install and configure the environment for certain packages. The current installation procedure follows:

0. We recommend creating a folder titled projects (e.g. `~/projects`). 
```bash
mkdir -p ~/projects
```
The projects folder should be seen as a destination for other cloned repositories, though you are not required to follow this naming convention. We further recommend creating a personal Dropbox account and mounting the Dropbox folder to your machine to act as an extra back-up layer (e.g. `~/Dropbox/projects`). Once created, `cd` into the `~/projects` folder.
```bash
cd ~/projects
```

1. Clone the `beam_robotics` repository recursively.
```bash
git clone --recursive git@github.com:BEAMRobotics/beam_robotics.git
```

2. Navigate to the `beam_robotics/scripts` folder. If following recommended file structure:
```bash
cd ~/projects/beam_robotics/scripts/
```

3. If installing on a development machine (i.e. your laptop):

```bash
bash install.bash
```
optional commandline flags for additional software installs include: `-g` (installs GTSAM); `-p` (installs pytorch). These optional installations are not requied by the beam robotics stack, but do come in handy when working on other projects in the same software ecosystem.

If installing on a beam robot:

```bash
bash install.bash -r BEAM_ROBOT
```
where `BEAM_ROBOT` is the name of a beam robot. Currently, the following robots are supported: `ig-handle`, `ig2`, `pierre`

4. Create a symbolic link for beam_robotics in your catkin workspace. If following recommended file structure:

```bash
ln -s ~/projects/beam_robotics/ ~/catkin_ws/src/beam_robotics
```

5. Build your catkin workspace. If following recommended file structure:

```bash
cd ~/catkin_ws/src && catkin build -j4
```
where `-j4` specifies the number of processors to use, which we recommend to be no more than half of the total number of cores. For Ubuntu 18.04, your system may crash if you do not pass this command line argument.

At this point, the scripts should be sucessfully installed into your Ubuntu machine. However, to actually execute programs you must first execute the following commands:
```bash
cd ~/catkin_ws && source devel/setup.bash
```

Now you will be able to execute any files within beam robotics.
### Component install scripts (in development)
* Each package within the BEAMRobotics organization should have its own install script. 
* If you want to install a single component without installing all of beam_robotics, clone that component and run the script using
`$ bash scripts/install.sh`
* The script should install all the dependencies you need for that component. Please open an issue in [beam_install_scripts](https://github.com/BEAMRobotics/beam_install_scripts) if that is not the case for the component you are trying to install.
