Use the following instructions to perform Lidar camera calibration with a target. 

## Data Collection

1. Get the lidar camera calibration target. It's usually stored at the Colby garage and is a metal plate with a small checkerboard on it and has a border covered in black fabric tape. It is approximately a 1.5 x 1.5 ft square.
2. Mount the calibration target in a tripod or stand that can be used to hold it very still.
3. On the car, run the lidar and whichever singular camera you are calibrating for.
   - Check the exposure of the camera
4. Position the target so it falls within the lidar beam path and camera frame.
   - Should not be too far away. On Moose, we had the target over the hood and windshield of the cars when calibrating to the front camera.
5. Collect a bag of raw_images and lidar pointclouds
   - Hold the camera very still in about 10 different locations
   - Vary the position in the camera frame and angle of the target
   - It is very important to be as still as possible, as any movement will introduce noise into the calibration

## Data selection

1. Clone the `wavelab/camera_lidar_calibration` git repository into your catkin workspace
2. Run `catkin build`
3. Edit the file `launch/cam_lidar_calib.launch` in the camera_lidar_calibration repository
   - Edit the arg to point to the bag path you collected
   - Ensure that your camera and lidar topics are correct
   - Ensure that you have correct intrinsic camera transforms
4. Run `roscore` then `roslaunch camera_lidar_calibration cam_lidar_calib.launch`
5. Some rviz windows should open showing the lidar and camera data.
6. Press "" to select pairs of lidar pointclouds and images that show good registration.
   -   The ends of the lidar beams should align with the frame of the calibration target
   -   Check the lidar data before saving a selection to make sure the points all lie on a flat plane, and are not bow shaped
   -   You may skip ahead some scans to get to the next target position in the bag
   -   Be sure to "save you selection" often to write them to a file required in the next step

## Calibration optimization

1. Clone the repo `wavelab/lsom` to your computer
2. `cd lsom` and run `matlab`
3. After data selection, there should be a new file `data/measurements/F_measurements.txt` in the camera_lidar_calibration repo.
4. Copy the contained `F_measurements.txt` data into lsom under `/data/laser_to_camera/*DateN*/lc_data.txt`.
- Also copy the camera intrinsic data file to your new directory under `/data`
      
    - Update this file with the correct intrinsics if not calibrating to the front camera on Autonomoose.
- Remove the old lc_data directory from your Matlab path and add the new directory instead
      
    - Easiest way to do this path modification is by right clicking on these directories in matlab and selecting to add or remove them from the path
5. Under `apps/laser_to_camera` run the `estimateCameraToLidar.m` script
- This will optimize the measurements in the `lc_data.txt` file and output your transformation matrix.
6. Copy the transformation matrix for the verification step.

## Verification

1. Clone `wavelab/calibration_verification` to you catkin workspace
2. run a `catkin build`
3. Edit the `launch/calibration_verification.launch` file
   - Update the verification type arg to "2" for lidar-camera calibration
   - Ensure you camera1 and lidar topics match what is in your bag file
   - Ensure the camera intrinsics are correct as defined by the "intrinsics_path_camera1"
4. Update `data/extrinsics/extrinsics.yaml`
- Update the `T_LIDAR_FCAMERA` array to equal the flattened output of the optimization step that was done in Matlab
   - Ensure there are no commented out lines in the yaml file, or the launch file will fial
5. Run `roscore`, `roslaunch calibration_verification calibration_verification.launch`
6. Play your bag file `rosbag play yourbagname.bag`
7. Inspect the results of your calibration.
- The image shown should show the lidar scans projected onto the camera images. Red, Green, and Blue lines only indicate certain distance ranges from near to far. Ideally, the red scans should cover the calibration target with no scaling or translation issues. It may be useful to look at distant objects as well to determine the transformation accuracy of the calibration.
- If there are registration issues, you can try selecting data and running the calibration again. Jason may be able to provide some pointers here.
   - Jason is also developing a targetless lidar-camera calibration method which may resolve some inaccuracies inherent in the target-based method.

