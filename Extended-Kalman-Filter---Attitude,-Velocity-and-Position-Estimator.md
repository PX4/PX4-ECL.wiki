# Core Concept

The Extended Kalman Filter (EKF) uses 24 states: q0 ... q3 attitude quaternions, NED velocity, NED position, IMU XYZ delta angle bias, IMU XYZ delta velocity bias, NED magnetic field, XYZ magnetometer offset, NE wind velocity

IMU measurements are represented as delta angles and delta velocities and are used as control inputs NOT observations.

A control influence matrix is used to project IMU measurement error variances into state-space.

Sensor input data is buffered and the state prediction runs on a delayed time horizon with observations being fused when their assumed time of measurement falls behind the fusion time horizon.

The state and covariance prediction runs at at 100Hz or the arrival rate of IMU delta angle and velocity data, whichever is the slower. IMU data is down-sampled if necessary using a method that preserves the accuracy of the inertial prediction.

Filter states are projected forward to the current time horizon and output at the IMU data rate using a complementary filter that also works to smooth the 'stepping' in filter caused by fusion of observation data.

The filter equations were derived using the Matlab symbolic toolbox and the corresponding c-code fragments auto-generated using the following script.

https://github.com/PX4/ecl/blob/master/matlab/scripts/Inertial%20Nav%20EKF/GenerateNavFilterEquations.m

# Sensor Types

The EKF is able to fuse data from the following sensor types:

* GPS, NE position, NED velocity and height
* Altimeter
* Magnetometer
* Range finder, downwards looking aligned with the Z body axis
* Optical flow, downwards looking sensor aligned with the Z body axis
* External vision system, quaternion (currently used for yaw only) and NED position

IMU data is used by the state and covariance prediction steps, it is not used as an observation. IMU data must be converted to delta angles and delta velocities before it can be used by the EKF. It is assumed that any coning and skulling corrections required have already been applied to the data before it is used by the EKF.

# Tuning Parameters

The EKF interface provides access to a number of tuning parameters via the parameters struct. The struct address can be accessed via the getParamHandle() function.

A short descriptions for each parameter follows its declaration here: 

https://github.com/PX4/ecl/blob/master/EKF/common.h#L173

Default values are specified in the constructor.

# Data Input

When new IMU data is available, the EstimatorInterface::setIMUData(...) function is used to provide the EKF with the delta angle, delta velocity and delta time data.

All other data (GPS, Barometric altimeter, magnetometer, etc) that has arrived since the last filter update should also be input using the other set functions provided (EstimatorInterface::setMagData(...), etc) before the Ekf::update() function is called.

The Ekf::update() function needs to be called once for each IMU update.

# Data Output

If the filter has valid data, the Ekf::update() function will return true. Filter states and filter outputs can be accessed via a number of 'get' functions. For example EstimatorInterface::get_position(float *pos) returns the pointer to the local position estimate.

# Example Implementation

An example of how to access the inputs, outputs and parameters can be found here:

https://github.com/PX4/Firmware/tree/master/src/modules/ekf2

# Tuning Guide

TODO