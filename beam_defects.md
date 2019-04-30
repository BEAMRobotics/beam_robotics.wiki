# beam_defects

This module contains code to extract and interact with defects labelled in a Point Cloud.

## Classes

### Defect (superclass)
`Defect` is a pure virtual class.

#### Crack (subclass)
Attributes: <br />
    - crack_size_ <br />
    - defect_cloud_ <br />
Methods: <br />
    + GetType() <br />
    + GetSize() <br />
    + GetOSIMSeverity()

#### Spall (subclass)

#### Delam (subclass)

#### Corrosion (subclass)

## Function Includes

### defect_functions.h
`defect_functions.h` contains functions to gather information (e.g. area, OSIM severity) about a point cloud member variable within a defect object.

### extract_functions.h
`extract_functions.h` contains functions to extract `Defect` objects from a labelled point cloud (beam container).