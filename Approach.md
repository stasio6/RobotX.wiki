## Pipeline Overview

The `capture pipeline` is the main module of the search and report codebase. 

The goal is to periodically capture the readings from the onboard sensors, perform object detection to find the targets, estimate their real-world coordinates, and then finally report them to the ground station. 

### 1. Capturing Environment

The main sensor sources that we use are the onboard cameras and the sensor readings from the autopilot module, in particular the GPS, IMU and orientation information.

In order to achieve low-latency, we keep maintain a separate thread for both the camera and the autopilot and save the latest reading to memory.

We make sure that the camera and autopilot reading happen ideally at the same time for better accuracy. We save this information for later use and the captured frame is then sent to the target detection section.

### 2. Target Detection

When our pipeline starts, we first load the target reference images for target detection. This allows us to load them once and keep them in memory which gives us a massive performance boost.

Our target detection CV algorithm is an image matching algorithm, broken down into two steps:

a) **Feature Extraction** <br>
b) **Feature Matching**

For feature extraction, we use the SIFT algorithm. We tested SURF, SIFT, and ORB algorithms. We found out that SIFT offers a nice balance of ease of use, speed, and transformational invariance. For improved efficiency, we extract features only once per reference image and per camera image, since it's a computationally expensive operation. We then reuse those features for every reference-camera image pair.

For feature matching, we use KNN, making sure that the best match is significantly better than the second-best match. This helps us remove false positives, which were a big source of confusing the two (pretty similar) reference images with each other. Our previous method was based on a different matching algorithm which we had to abandon specifically for this reason.

Once the features were extracted and the objects were detected, the target detector would return the image coordinates of the detected targets' corners. 

These results are still noisy, so the next step would be to detect potential target outlines in the image, by finding the contours in the image and limiting them to realistically sized quadrilaterals. We would then match every detected target to the closest polygon in the image, fixing any inaccuracies in the corner localization. Then, we would detect corners with a subpixel accuracy to even more enhance our precision.

This data, having a near-perfect precision, is then sent to the localization pipeline.

### 3. Target Localisation

Using the drone pose from the IMU, the GPS coordinates of the images, the GPS coordinates of the boundary, and the image coordinates of the detected images, we're able to localize the actual GPS coordinates of the targets using 3D view reconstruction.

We use the Perspective-n-Point algorithm to get the camera position relative to the target 3D position (since we know the target dimensions, we set the target in the origin of the 3D space). Then, knowing the real camera pose, we calculate the real 3D pose of the target (specifically, its center).

We then send this information to our aggregation module.

### 4. Data Aggregation & Reporting

We collect a lot of data points, but we still have to average them.

Since not all the readings are correct (sometimes we detect or localize targets incorrectly), we have to remove the outliers.
We use the RANSAC algorithm, assuming a reasonable error for our readings and removing anything above that (as since all the false detections appear in random places, they get localized very far away).

After removing the outliers, we can average the results to get a precise estimate of the real-world location. We can then finally send it to the base.