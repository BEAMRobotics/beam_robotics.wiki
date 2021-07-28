# Instruction for Installations

## Preliminary

### Minimum PC requirements
A computer with four or more processors and eight or more gigabytes of RAM is required.

### Supported Linux Distributions
As with all robotics software development, Ubuntu is required. Our installation supports:
1. Ubuntu 20.04, 18.04, and 16.04 for development machines (i.e. your laptop)
2. Ubuntu 16.04 for beam robots. Support for newer versions of Ubuntu are in developement

### Required Apt Packages
This installation guide assumes you have the following installed on your Ubuntu machine
1. git
- `sudo apt-get install git`
2. openssh-server (This is required when installing software on a beam robot) 
- `sudo apt install openssh-server`

### SSH key
Before you install any beam code from github, You will likely need to setup an ssh key on your computer. Follow Github's tutorials for [generating an SSH key](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and [adding an SSH key to your Github account](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

## Installation
Beam Robotics contains installation scripts to automatically install and configure the environment for certain packages. The current installation procedure follows:
1. Clone the `beam_robotics` repository into a folder titled projects (e.g. `~/projects`). The projects folder should be seen as a destination for other cloned repositories, though you are not required to follow this naming convention. 
- `$ git clone  --recursive git@github.com:BEAMRobotics/beam_robotics.git`
2. Navigate to the `beam_robotics/scripts` folder. If following recommended file structure:
- `$ cd ~/projects/beam_robotics/scripts/` 

If installing on a development machine (i.e. your laptop):

3. Run `$ bash install.bash`
- optional commandline flags for additional software installs include: 
    - `-p` installs pytorch

If installing on a beam robot:

3. Run `$ bash install.bash -r BEAM_ROBOT`
- where `BEAM_ROBOT` is the name of a beam robot. Currently, the following robots are supported: `ig2`

### Component install scripts (in development)
* Each major component inside beam_robotics should have its own install script. 
* If you want to install a single component without installing all of beam_robotics, clone that component and run the script using
`$ bash scripts/install.sh`
* The script should install all the dependencies you need for that component. Please open an issue in [beam_install_scripts](https://github.com/BEAMRobotics/beam_install_scripts) if that is not the case for the component you are trying to install.


