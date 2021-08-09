In Progress

1. https://github.com/rpng/kalibr_allan (imu intrinsics)
2. https://github.com/ethz-asl/kalibr/wiki (camera doublesphere model intrinsics, camer-to-imu extrinsics, camera-to-camera)
3. https://www.mathworks.com/help/vision/ref/cameracalibrator-app.html (camera pinhole model intrinsics)
4. https://www.mathworks.com/help/lidar/ug/lidar-and-camera-calibration.html (camer-to-lidar extrinsics)

Old install notes for Kalibr

# Creating Calibration Targets with Kalibr
If you want to be able to create a calibration target using `kalibr_create_target`, you will also need to install PyX and Latex on your system:

```
sudo apt-get update
sudo apt-get install texlive-latex-base
sudo pip install pyx==0.12.1
```

This is only for making a PDF that you can print. For the .YAML files for calibration, create a YAML file as follows (these are values for the big Apriltag grid we have):

```
target_type: 'aprilgrid'
tagCols: 6
tagRows: 6
tagSize: 0.48355
tagSpacing: 0.300922
```

More info on this can be found here: [https://github.com/ethz-asl/kalibr/wiki/calibration-targets](https://github.com/ethz-asl/kalibr/wiki/calibration-targets)