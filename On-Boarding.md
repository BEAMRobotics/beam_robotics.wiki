# On-Boarding

Welcome on board new Beamer! This page will help you learn everything you need to get started here at Beam Robotics. We will go over the programs we use and how you can get access, as well as the general software structure including how to contribute and how to access all our data. Please read through this carefully, do all the steps, and have a skim through this whole wiki. If you have any questions about the on-boarding process, please feel free to ask the founders (Steve, Evan, or Nick). Feedback will also be appreciated so we can make this process easier for future staff.

## Programs:

### Slack
* We use Slack for all internal communication (wohoo no emails)
* If you have never used Slack, it's pretty easy to use, but here is a quick [intro video](https://youtu.be/9RJZMSsH7-g)
* For now, we are using the SDIC lab slack team (uw-sdic.slack.com)
* Ask Nick Charron for an invite to the channel. The invite will ask you to install the program if you don't already have it, and will refer you to the proper link. It will also ask you to create an account.
* Once you have installed it, created an account and join the SDIC team
* Basecamp can be installed on your phone and/or computer. We suggest installing it on all your devices.

### Google Calendar
* We have our own Beam Robotics Google calendar where we add all events/meetings
* Please request access from one of the founders on your first day to view all Beam events
* If you schedule any meetings, please add them to this calendar and add a location

### Basecamp
* We use Basecamp for high level project management
* Here is an [introduction video](https://youtu.be/su5xAZHF114) to Basecamp
* Since Github is also used to track tasks, Basecamp should be used for tasks which:
   * Will be more than 3 weeks in duration
   * Have many sub-tasks
   * Are not programming tasks (e.g., getting ready for demos, organisational tasks, hardware work)
* It is especially important to track all deadlines in Basecamp (make a project for each task that has a hard deadline)
* It is also useful for documenting meetings, documenting task specific conversations (instead of Slack)
* Ask any of the founders to add you to the Basecamp team. Once it has been installed, your account has been created an account, and you have joined our team, please spend a few minutes going through our projects/teams and getting familiar with everything. 
* Basecamp can be installed on your phone and/or computer

### Server (NAS) Access

All of our data is stored on the SDIC's Network Attached Storage. There is a Universal folder which is where we keep all shared data. Everyone should have access to this folder. If you are temporary staff, please ask Nick Charron for access to this folder. You will get a Guest username and password. 

To use the NAS, make sure you are on the school network. If you are on campus and connected to Eduroam, SDIC_Robots or hardwired, you should be good. If you are off campus, you will need to connect to the network through VPN. See [UW's instructions](https://uwaterloo.ca/information-systems-technology/services/virtual-private-network-vpn) for connecting through VPN.
  
Once you are on the network, you can connect to the server using one of the following addresses (along with your username and password):
   * Windows: \\\sdiclab.uwaterloo.ca\Universal
   * Ubuntu: smb://sdiclab.uwaterloo.ca/universal

If asked for the Domain, use CIVIL

All temporary staff, please use the following credentials:
   * username: sdiccoop
   * password: SD!Cl@b2019

Please be careful to follow the same storage structure and file naming convention that is used. Spend some time looking around to get familiar with where/how everything is stored. You will find the following things stored on the NAS (among others):
   * ROS bags
   * Maps
   * Videos
   * Photos

### Github

At this point, you should already be aware we use Github for all our code management. You should also be a part of our BEAMRobotics Organization (if not, ask one of the founders to add you). This section will briefly go over some important things to know before starting to contribute.

**Organization of Repositories**
   * The core repositories are all contained within the [beam_robotics](https://github.com/BEAMRobotics/beam_robotics) repo.
   * Make sure you are familiar with submodules before working with beam_robotics (See tut. [1](https://github.blog/2016-02-01-working-with-submodules/), [2](https://git-scm.com/book/en/v2/Git-Tools-Submodules))
   * The beam_robotics repo also contains [this Wiki](https://github.com/BEAMRobotics/beam_robotics/wiki). All instructions should be in this wiki and not in any other repository's wiki.
   * There are instructions for installing beam_robotics and any other beam repository [here](https://github.com/BEAMRobotics/beam_robotics/wiki/Beam-Robotics-Installation-Guide)

**Task Management with Github**
   * We also use Github for task management / project management similar to Basecamp.
   * The tasks we manage with github are very specific coding tasks. These tasks should be do-able within 1day to 3 weeks. If any one tasks would take longer than 3 weeks, it should be divided into sub-tasks and added to Basecamp.
   * Each task should be tracked as follows:
      1. Create a new issue for the repo you are editing 
         * This issue should start with add or fix to denote whether the task is an enhancement or a bug fix (see top Fig. below)
         * Each issue should be labelled accordingly and assigned to a project
         * You also need to manage where each issue/task is in the project. Go to projects and make sure the task is under one of the following 4 categories: To Do, In Progress, Complete, Backlog (See middle Fig. below)
         * You may need to create a new project, if so please add the 4 categories above and drag and drop your issue from the _Add cards_ section on the right (see lower Fig. below)
      2. Open a new branch for each issue you are working on.
         * The branch should be named similar to your task and should start with add_ or fix_ (e.g., fix_transform_bug)
         * You can commit as much as you want to this branch
      3. Create pull request to merge this branch to the master
         * Only merge this branch to the master once you have completed the issue and performed testing (see testing section)
         * All merges to master branches should be done by issuing a pull request
         * The pull requests need to be reviewed by at least one person, so please assign someone you think is capable of reviewing the pull request
      4. Merge the branch
         * The reviewer will review the code, but it is up to the person who made the changes to merge the branch once reviewed
         * Once the branch has been merged, delete the branch and update the task under projects to be in the _Complete_ column

<p align="center">
<kbd>
<img src="https://github.com/BEAMRobotics/beam_robotics/blob/master/figures/Tasks.png" alt="Tasks" width="600"/>
</kbd>
</p>
<p align="center">
<kbd>
<img src="https://github.com/BEAMRobotics/beam_robotics/blob/master/figures/Task_Tags.png" alt="Task Tags and Project" width="600"/>
</kbd>
</p>
<p align="center">
<kbd>
<img src="https://github.com/BEAMRobotics/beam_robotics/blob/master/figures/Project.png" alt="Project" width="800"/>
</kbd>
</p>

**Testing** 
   * Testing is a crucial component of software development
   * Testing should be performed as much as possible **while** writing your code
   * We understand that some code is hard to test (e.g., integration tests and system tests), so not all things need to be tested, but please consult one of the founders if you cannot think of an appropriate test for your work
   * We use Catch2 for all of our testing, for more info see [here](https://github.com/catchorg/Catch2/blob/master/README.md)
   * See libbeam for testing examples ([using with CMake](https://github.com/BEAMRobotics/libbeam/blob/master/beam_calibration/CMakeLists.txt), Example Test [1](https://github.com/BEAMRobotics/libbeam/blob/master/beam_calibration/tests/pinhole_test.cpp), [2](https://github.com/BEAMRobotics/libbeam/blob/master/beam_defects/tests/get_delam_test.cpp))

   **Note** All code in libbeam needs to have tests

**Other Important Resources**
   * [C++ writing guidelines ](https://github.com/BEAMRobotics/beam_robotics/wiki/CPP-Writing-Guidelines)
   * [Code formatting](https://github.com/BEAMRobotics/beam_robotics/wiki/Clang-Formatting)
   * If you need to learn ROS, see [ROS Tutorials](https://github.com/BEAMRobotics/beam_robotics/wiki/ROS-Tutorials)
   * [3D geometry notation guidelines](http://paulfurgale.info/news/2014/6/9/representing-robot-pose-the-good-the-bad-and-the-ugly)
