# lsom
Least Squares on Manifolds

This repo contains matlab code which can be used to solve optimization problems where paramters are manifold quantities, such as extrinsic calibration problems.  The code is currently a work-in-progress.

Setup includes all lsom folders in the Matlab path, and can remove them as well.  From the root directory, run

    >> lsom_setup;

or to remove the paths

    >> lsom_setup('remove');

# Example Scripts

An example hand-eye calibration between a camera and a vicon indoor positioning system can be performed by running the script:

    lsom/apps/hand_eye/examples/flightArenaHandEye.m
