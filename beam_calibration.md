# beam_calibration

This module contains the camera and distortion models to model real world cameras.

## Classes

### CameraModel (Parent)

`CameraModel` is the parent class to all camera models in libbeam. It provides implementations for common functionalities across models and methods for creating models from .json, .conf and from manual input. The class also has abstract methods that must be implemented separately by each model (relating to projection and backprojection)

### Ladybug (Subclass)

`LadybugCamera` implements our CameraModel API using the SDK from Flir found here: https://www.flir.ca/products/ladybug-sdk/

### Radtan (Subclass)

The `Radtan` model utilizes the classic pinhole projection model and a separate distortion function to model radial and tangential distortion. https://www.mathworks.com/help/vision/ug/camera-calibration.html

Parameters: `[fx, fy, cx, cy, k1, k2, p1, p2]`

### KannalaBrandt (Subclass)

`KannalaBrandt` implements the camera model proposed in: https://ieeexplore.ieee.org/document/1642666/;jsessionid=skL5qfmEEZ0OVxcnD29ayY7TpxHmQmihsFY_Z1a-6HioUfVdmXzI!-793196492

Parameters: `[fx, fy, cx, cy, k1, k2, k3, k4]`

### DoubleSphere (Subclass)

`DoubleSphere` implements the camera model proposed in: https://arxiv.org/abs/1807.08957

Parameters: `[fx, fy, cx, cy, epsilon, alpha]`

### Info
The Radtan model is equivalent to OpenCV's base camera model, and KannalaBrandt is equivalent to OpenCV's fisheye model.

## Example Use

 The following shows an example configuration file for a camera model, and code on how to use this module.

```json
{
  "camera_type": "pinhole",
  "date": "2018_12_20",
  "method": "matlab",
  "calibration": [
    {
      "cam_id": 0,
      "image_width": 2048,
      "image_height": 1536,
      "frame_id": "F1_link",
      "distortion_model": "radtan",
      "intrinsics": [
        2338.485520924695,
        2333.0927287230647,
        1002.8381839138167,
        784.1498440053573
      ],
      "distortion_coefficients": [
        -0.2294924671994032,
        0.18008566892263364,
        0,
        -0.0005326294604360527,
        -0.0004378797791316729
      ]
    }
  ]
}
```
```cpp
#include "beam_calibration/CameraModel.h"
#include <boost/filesystem.hpp>

int main() {
  // Read in cofniguration file and create camera
  std::string radtan_location = __FILE__;
  radtan_location.erase(radtan_location.end() - 14, radtan_location.end());
  radtan_location += "tests/test_data/F2.json";
  std::shared_ptr<beam_calibration::CameraModel> radtan =
      beam_calibration::CameraModel::LoadJSON(radtan_location);

  // Undistorting image
  std::string image_location = "test.png";
  cv::Mat image;
  image = cv::imread(image_location, CV_LOAD_IMAGE_COLOR);
  cv::Mat undistorted_image = equid->UndistortImage(image);
  cv::imwrite("cpp_undistorted.png", undistorted_image);

  return 0;
}

```

## TfTree Object Usage

### Adding Transforms

When using a TfTree Object to with both static and dynamic transforms, add static transforms first by calling `LoadJSON()` function, then, add dynamic transforms by calling `AddTransform()` function.

### Getting Transforms

Call `GetTransformEigen()` to get transforms in `Eigen::Affine3d` format:

```
// Getting a static Eigen::Affine3d transform
Eigen::Affine3d T = tf_tree.GetTransformEigen(to_frame, from_frame);

// Getting a dynamic Eigen::Affine3d transform
Eigen::Affine3d T = tf_tree.GetTransformEigen(to_frame, from_frame, lookup_time);
```

Call `GetTransformROS()` to get transforms in `geometry_msgs::TransformStamped` format:

```
// Getting a static geometry_msgs::TransformStamped transform
geometry_msgs::TransformStamped T_msg = tf_tree.GetTransformROS(to_frame, from_frame);

// Getting a dynamic geometry_msgs::TransformStamped transform
geometry_msgs::TransformStamped T_msg = tf_tree.GetTransformROS(to_frame, from_frame, lookup_time);
```

## References

1. J. Kannala and S. Brandt (2006). A Generic Camera Model and Calibration Method for Conventional, Wide-Angle, and Fish-Eye Lenses, IEEE Transactions on Pattern Analysis and Machine Intelligence, vol. 28, no. 8, pp. 1335-1340

2. Usenko, V., Demmel, N., & Cremers, D. (2018). The Double Sphere Camera Model. 2018 International Conference on 3D Vision (3DV). doi:10.1109/3dv.2018.00069

3. B. Khomutenko, G. Garcia, and P. Martinet. (2016) An enhanced unified camera model. IEEE Robotics and Automation Letters.
