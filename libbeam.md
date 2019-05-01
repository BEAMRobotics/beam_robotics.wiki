# libbeam
[![Build Status](https://travis-ci.com/BEAMRobotics/libbeam.svg?token=zshhVvp9R3DJ7YGGYs6z&branch=master)](https://travis-ci.com/BEAMRobotics/libbeam)

Private library for Beam's reusable internal software.

## Technical Requirements
`libbeam` is divided into modules which can be build separately or as a whole.

### Individual Dependencies

| Module                | Dependencies |
| --------------------- | ------------ |
| beam\_calibration     | beam\_utils, Catch2, Eigen3, JSON |
| beam\_colorize        | beam\_calibration, OpenCV, PCL |
| beam\_containers      | beam\_utils, Eigen3, JSON, OpenCV, PCL |
| beam\_defects         | Catch2, PCL |
| beam\_utils           | Eigen3, yaml-cpp |

### Installing Dependencies
All required depenedencies will be installed by the script `scripts/install.bash`.
Dependencies can also be installed independently. Instructions can be found online or by following the code lines in [beam_dependencies_install.bash](https://github.com/BEAMRobotics/beam_install_scripts/blob/master/beam_dependencies_install.bash).

### Dependencies Install Versions
Libbeam is tested using the automated installation script. 
[Click here](https://github.com/BEAMRobotics/beam_install_scripts) for the most updated list of Beam's installation versions.

## Use with CMake:

To use this library inside your program, add the following to your CMakeLists.txt file:


```
FIND_PACKAGE(beam REQUIRED utils [ADD ANY OTHER MODULES NEEDED])
TARGET_LINK_LIBRARIES(${PROJECT_NAME}_node
	[...]
	beam::beam
	[...]
)
```

Then you can include the headers in your .cpp and .hpp files, e.g.:

`#include <beam_utils/math.hpp>`