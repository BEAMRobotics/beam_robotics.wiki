# beam_defects

This module contains code to extract and interact with defects labelled in a Point Cloud.

## Classes

### Defect.h (superclass)
Defect.h is a pure virtual class.

#### Crack.h (subclass)

#### Spall.h (subclass)

#### Delam.h (subclass)

#### Corrosion.h (subclass)

## Function Includes

### defect_functions.h
`defect_functions.h` contains functions to gather information (e.g. area, OSIM severity) about a point cloud member variable within a defect object.

### extract_functions.h
`extract_functions.h` contains functions to extract `Defect` objects from a labelled point cloud (beam container).