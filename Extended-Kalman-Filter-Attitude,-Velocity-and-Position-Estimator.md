# Core Concept

The filter uses 24 states: q0 ... q3 attitude quaternions, NED velocity, NED position, IMU XYZ delta angle bias, IMU XYZ delta velocity bias, NED magnetic field, XYZ magnetometer offset, NE wind velocity

IMU measurements are represented as delta angles and delta velocities and are used as control inputs NOT observations.

A control influence matrix is used to project IMU measurement error variances into state-space.

Sensor input data is buffered and the state prediction runs on a delayed time horizon with observations being fused when their assumed time of measurement falls behind the fusion time horizon.

The state and covariance prediction runs at at 100Hz or the arrival rate of IMU delta angle and velocity data, whichever is the slower. IMU data is down-sampled if necessary using a method that preserves the accuracy of the inertial prediction.

Filter states are projected forward to the current time horizon and output at the IMU data rate using a complementary filter that also works to smooth the 'stepping' in filter caused by fusion of observation data.
    