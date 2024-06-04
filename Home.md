## Motivation

The cost of developing and deploying Unmanned Aerial Vehicles (UAVs) has decreased significantly over the past decade; "drones" have become a relatively inexpensive gadget for technology enthusiasts, and they have found a wide number of applications for content creation and recreational activities. One area where UAVs are still not usually prevalent, despite their low cost and versatility, is Search and Rescue (SAR) operations, which can be critical in saving lives during natural disasters, missing person cases, or other emergencies. SAR missions in mountainous or oceanic environments, where these efforts primarily take place, can be extremely challenging and dangerous for human personnel. UAVs should offer a safer and more efficient alternative for conducting aerial surveys, locating victims, and delivering essential supplies to remote or hazardous areas.

Inspired by this, and alongside the Triton AI lab at UCSD, we were driven to develop a UAV that can successfully complete Task 9 of the RobotX Challenge student competition organized by RoboNation. In this Search and Report task, the contestant UAV is tasked with searching a designated area in an autonomous manner, with the objective of identifying and locating two (2) predetermined objects, and reporting their precise locations to ground control. 

More specifically, the primary goal of our team for the Spring quarter was to build a prototype UAV that can survey a delimited area (either autonomously or controlled by a pilot), detect the target objects, perform sensor fusion and combine the readings to detect the precise positions of the targets. To achieve this, we assembled a prototype drone using off-the-shelf components, integrated it with a companion computer, implemented our algorithms on this unit and combined all the modules together to achieve good results. Throughout the quarter, we successfully deployed a working prototype, and tested our algorithms (finding some weaknesses which we were able to improve), ending up with a solid solution that can be adapted by the TritonAI team for their competition drone.

## General approach

Our approach is based on the following steps:
1. Capturing images from the camera mounted to the drone
2. Capturing the drone precise pose using an external GPS and a built-in IMU
3. Detecting targets in the camera image using computer vision algorithms
4. Calculate the targets’ real-world positions using previously obtained reading and single-view geometry algorithms
5. Aggregate results, removing the outliers and averaging out any measurement errors
6. The precise estimates we obtained are reported back to the base.

More details can be found in the [Approach](https://github.com/stasio6/RobotX/wiki/Approach) section.


## Technology stack
Our team developed our prototype from the ground up, both on the hardware and software fronts, using a range of widely available components and tools.

The main hardware components of our prototype are:
1. UAV frame (S500)
2. Low-level controller (Pixhawk)
3. High-level controller (Jetson Nano)
4. Sensors (Arducam, GPS)
5. RC and telemetry

The firmware/software stack runs using the following frameworks:
- Ardupilot
- OpenCV
- PyMavlink
- Scipy
- Tmux
- QGroundControl / Mavproxy


## Results

### Time efficiency

By preprocessing repeated algorithms and optimizing our image processing, we managed to achieve the performance of processing one image per two seconds. This means that we can obtain 30 samples per minute, which, when flying the drone for few minutes, provides enough data to complete the task with the desired precision.

### Detection success rate

While our object detection is pretty good, it still has around 20% \TODO: calculate precise number after final tests\ false negatives and around 20% \TODO: calculate precise number after final tests\ false positives. The false positives are not a problem, since all of them get filtered out by our outlier rejection (as they appear in random places of the image, often very deformed). False negatives are a missed opportunity, however, with the number of samples we are able to acquire, it is not a big worry for us (since most of those are due to sun glare or other random problems with image quality that are out of our control)

### Precise corner localization success rate

For detecting precise corners, our polygon detection algorithm yields a 100% success rate, increasing our performance significantly. The only drawback is that this algorithm requires calibration to the weather (how sunny it is) and background brightness, so it should be tested before deployment. An alternative algorithm based on optimal corner features is invariant to environment conditions but yields a way lower (70% \TODO: calculate precise number after final tests\) success rate, so it should be used only if big problems are encountered with the previous approach.

### Measurement error

Our measurement error is currently around 2m \TODO: calculate precise number after final tests\ and gets lower with more camera images analyzed (this is the result for 131 /TODO/ images). Taking into account that the GPS currently gives reading with a precision of 1m /TODO/, it is a very reasonable result that will be further improved with more precise sensors installed on the competition drone.

## Links

If you want to use our solution, please refer to the [Usage Guide](https://github.com/stasio6/RobotX/wiki/Usage-Guide) for help in running the code and managing the (hyper)parameters.

If you want to adapt our solution, please refer to [Documentation](https://github.com/stasio6/RobotX/wiki/Documentation) for a deeper understanding of our code.

If you want to improve our solution, here is a [List of Improvements](https://github.com/stasio6/RobotX/wiki/Potential-Improvements) that we thought of, but did not have time to implement throughout the quarter.

1)
![Cool image](https://lh3.googleusercontent.com/d/1FWgt4oWt6HiuqTBCGszvz_uiNCBCvyRM)

3)
[Documentation webpage](https://github.com/stasio6/RobotX/wiki/Main-documentation)