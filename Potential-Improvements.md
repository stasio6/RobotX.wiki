1. Instead of single-view geometry, use n-view geometry, or even better, SLAM
2. Install opencv on Jetson Nano with cuda support to speed up the image processing
3. Deploy the current pipeline as a ROS node, to integrate with other autonomous systems
4. Prepare the whole solution as a docker file, to facilitate deployment to several UAVs (with potentially different software setups)
5. Integrate our system with autonomous flight, so it can inform the flight controller whether it needs more pictures (so where the drone should hover), or if it collected enough data and the drone can move to perform different tasks)
6. Implement a complimentary filter over GPS and IMU readings to decrease the measurement errors and therefore improve precision