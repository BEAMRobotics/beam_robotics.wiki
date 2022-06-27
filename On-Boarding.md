# On-Boarding

Welcome on board new Beamer! This page will help you learn everything you need to get started here at Beam Robotics. We will go over the programs we use and how you can get access, the general software structure including how to contribute and how to access all our data, and our current approach to meetings. Please read through this carefully, do all the steps, and have a skim through this whole wiki. If you have any questions about the on-boarding process, please feel free to ask the founders (Steve, Evan, or Nick). Feedback will also be appreciated so we can make this process easier for future staff.

## Owners and Admins
When on boarding, Alex Thoms will set you up with access to everything you need. You can reach him on slack or via email at adthoms@ucla.edu

## Google Drive
Everything related to our research (with the exception of code) is stored in a shared UCLA google drive folder named [sri_lab](https://drive.google.com/drive/folders/1TKIdou8RNMLiDs5FIZoOEUqAVBobKboS?usp=sharing). Please see the [readme](https://drive.google.com/file/d/1-35PsumEKM3B1hVMbw9HFNWf5nE8_Q9Z/view?usp=sharing) for file naming and storage conventions. UCLA staff/student's have unlimited upload storage, with guest uploads limited to their personal storage. According to IT, this should not be the case, though a fix has not yet surfaced.   

## Slack
Slack is used for all internal communication. Channel's are created on a per-project basis, with other channels serving admin or general purposes

## Asana
Asana is used for project management as it currently offers the most features for free. Since our lab is relatively small, project leads may choose to use Asana though sometimes its best to hold meetings and keep track of things on paper.

## Matlab
Matlab 2020a or later is required with the following [toolboxes](https://drive.google.com/file/d/1rvK4oXq7SL6JFhwHe_3XsN-BUEG5Z6dx/view?usp=sharing). Though Matlab is only required for a small component of our [calibration procedure](https://github.com/BEAMRobotics/beam_robotics/wiki/Calibration-Procedure-for-Beam-Robots), we recommend installing all toolboxes as these come in handy for course work and/or software prototyping.

## Microsoft Teams
* We use Teams for all internal communication (wohoo no emails)
* If you have never used Teams, it's pretty easy to use, but here is a quick [intro video](https://youtu.be/2Ojm-SkL_zE).
* Ask Nick Charron for an invite to the team. Nick will need your email address to add you.  If you are using an email address not on the uwaterloo.ca domain, you will appear as a guest.
* All channels are private by default, meaning that you will need to communicate with Nick to join channels that are relevant to you.

#### Calendar
* Calendars and events are also managed through Teams.  Teams events integrate with Office, so you'll see the events in your Outlook calendar and will use the familiar invite system.
* Teams events are created in the Calendar tab.  If you schedule any meetings, please add them to this calendar and add a location
* You can invite individuals to a meeting, or you can include a channel.  Only include private channels, as the inclusion of a public channel will send an email to every single member of the SDIC team.

#### Project Management
* Tasks are kept track of through Trello and GitHub issues, which integrate with Microsoft Teams.
* Robotics - General has a Trello integration, which can be found under "Time Management" in the channel's nav bar.  Trello is a lightweight, web-based Kanban implementation.
* GitHub issues are used to track codebase tasks, provide detailed information, get help, and link pull requests.  Further information on GitHub workflow is found below.

## Github

At this point, you should already be aware we use Github for all our code management. You should also be a part of our BEAMRobotics Organization (if not, ask one of the founders to add you). This section will briefly go over some important things to know before starting to contribute.

**Organization of Repositories**
   * The core repositories are all contained within the [beam_robotics](https://github.com/BEAMRobotics/beam_robotics) repo.
   * Make sure you are familiar with submodules before working with beam_robotics (See tut. [1](https://github.blog/2016-02-01-working-with-submodules/), [2](https://git-scm.com/book/en/v2/Git-Tools-Submodules))
   * The beam_robotics repo also contains [this Wiki](https://github.com/BEAMRobotics/beam_robotics/wiki). All instructions should be in this wiki and not in any other repository's wiki.
   * There are instructions for installing beam_robotics and any other beam repository [here](https://github.com/BEAMRobotics/beam_robotics/wiki/Beam-Robotics-Installation-Guide)

**Task Management with Github**
   * We also use Github Issues for task management / project management.
   * The tasks we manage with GitHub are very specific coding tasks. These tasks should be do-able within 1day to 3 weeks. If any one tasks would take longer than 3 weeks, it should be divided into sub-tasks and added to Trello.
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

## Server (NAS) Access

All of our data is stored on the SDIC's Network Attached Storage. There is a Universal folder which is where we keep all shared data. Everyone should have access to this folder. If you are temporary staff, please ask Nick Charron for access to this folder. You will get a Guest username and password. 

To use the NAS, make sure you are on the school network. If you are on campus and connected to Eduroam, SDIC_Robots or hardwired, you should be good. If you are off campus, you will need to connect to the network through VPN. See [UW's instructions](https://uwaterloo.ca/information-systems-technology/services/virtual-private-network-vpn) for connecting through VPN. 
  
Once you are on the network, you can connect to the server using one of the following addresses (along with your username and password):
   * Windows: \\\sdiclabn.uwaterloo.ca\Universal
   * Ubuntu: smb://sdiclabn.uwaterloo.ca/universal
   
**Note:** When connecting to the server on Ubuntu, you may encounter the following error: 
> Unhandled error message: Failed to mount Windows
> share: Connection timed out

If this is the case:
   1. install samba: https://ubuntu.com/tutorials/install-and-configure-samba#2-installing-samba
>   sudo apt-get update && sudo apt-get install samba

   2. within /etc/samba/smb.conf enter:
>       [global]
>       client min protocol = SMB3
>       client max protocol = SMB3

If asked for the Domain, use CIVIL

All temporary staff, please use the following credentials:
   * username: sdiccoop
   * password: SD!Cl@b2019

Please be careful to follow the same storage structure and file naming convention that is used. Spend some time looking around to get familiar with where/how everything is stored. You will find the following things stored on the NAS (among others):
   * ROS bags
   * Maps
   * Videos
   * Photos

## Meetings

Meetings are divided into three main categories: stand-ups, project specific meetings, and whiteboard sessions.

#### Stand-ups
* Stand-ups occur at the beginning of each week.  Stand-ups are high-level and meant to communicate information that is relevant to most or all of the team.  
* Each person is expected to give a brief summary of what they're working on so everyone is aware of what's happening around the team, and blocks can be cleared up.
* Stand-ups are short and to the point so people can get to work.

#### Project specific meetings
* Each project team within Robotics has a one hour time slot designated each week for a project specific meeting.  These meetings are attached to project channels, so you will receive invites based on your channel membership.
* The team lead is responsible for communicating whether the meeting is necessary each week, and for leading the meeting.
* These meetings are meant to keep the project on track and block out time each week that the team lead knows the whole team will be available.

#### Whiteboard sessions
* Whiteboard sessions are weekly learning opportunities intended to give the team a chance to learn about something new together.  Each week, a presenter is designated to pick a topic and present in a seminar format. 
* Topics can include programming, methods, math, or anything that is relevant to people working on the team.

## Other Important Resources
   * [C++ writing guidelines ](https://github.com/BEAMRobotics/beam_robotics/wiki/CPP-Writing-Guidelines)
   * [Code formatting](https://github.com/BEAMRobotics/beam_robotics/wiki/Clang-Formatting)
   * If you need to learn ROS, see [ROS Tutorials](https://github.com/BEAMRobotics/beam_robotics/wiki/ROS-Tutorials)
   * [3D geometry notation guidelines](http://paulfurgale.info/news/2014/6/9/representing-robot-pose-the-good-the-bad-and-the-ugly)
