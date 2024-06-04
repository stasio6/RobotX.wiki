1. Instead of single-view geometry, use n-view geometry, or even better, SLAM
2. Install opencv on Jetson Nano with cuda support to speed up the image processing
3. Deploy the current pipeline as a ROS node, to integrate with other autonomous systems
4. Prepare the whole solution as a docker file, so facilitate deployment to several UAV (with potentially different software setup)