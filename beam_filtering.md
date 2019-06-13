# beam_filtering

This module contains objects for filtering point clouds. Point clouds can be single scans, or full point cloud maps.

## Classes

### CropBox

This class has functionality similar to the PCL cropbox filter that can be found here: http://docs.pointclouds.org/trunk/classpcl_1_1_crop_box.html

This filter removes points inside or outside of a preset cube. The cube dimensions are set by the user using min and max x, y, and z parameters.

The filter was implemented instead of using PCL's filter since we were having issues with that filter. Different people were getting different results with the same exact code (maybe versioning was messing things up). Also the interface isn't very easy to understand/use.

Example usage:

```cpp
#include "beam_filtering/CropBox.h"
#include "beam_utils/math.hpp"

PointCloud::Ptr input_cloud = boost::make_shared<PointCloud>();
PointCloud::Ptr output_cloud = boost::make_shared<PointCloud>();
beam_filtering::CropBox cropper;
Eigen::Vector3f min_vec(-1, -1, -1);
Eigen::Vector3f max_vec(1, 1, 1);
cropper.SetMinVector(min_vec);
cropper.SetMaxVector(max_vec);
cropper.Filter(*input_cloud, *output_cloud);
```

### DROR