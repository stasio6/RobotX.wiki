# RobotX Search and Report Pipeline Documentation

This document will explain the overarching functionality of the code and also explain the individual modules in the code and their functionality.

## Pipeline Overhead View

The pipeline or `capture pipeline` to be precise is the main module of the search and report codebase. 

The goal is to periodically capture the environment, detect the targets, locate them in real GPS coordinates, and then finally report them to the base. 

### 1. Capturing Environment

Our initial strategy was to take a live feed from the jetson usb camera and run a YOLOv8 model on the live feed. The Jetson Nano's compute limitations caused the data to be processed at about 5 seconds per frame (0.2 FPS). This abysmal perfomance forced us to reconsider and pivot. We swapped out the YOLOv8 model with a custom CV image matching algorithm for much better performance.

To control the capture manually, we replaced the live feed with the function `cam/capture_image` to periodically capture a frame when required.

When the frame is captured, we also keep track of the GPS coordinates of the drone and the pose of the drone using the IMU. We save this information for later use and the captured frame is then sent to the target detection section.

### 2. Target Detection

When our pipeline starts, we first load in the target reference images for target detection. This allows us to load them once and keep them in memory which gives us a massive performance boost.

Our target detection CV algorithm is an image matching algorithm, broken down into two steps:

a) **Feature Extraction** <br>
b) **Feature Matching**

For feature extraction, we use the SIFT algorithm. We tested SURF, SIFT, and ORB algorithms. We found out that SIFT offers a nice balance of ease of use, speed, and transformational invariance. 

For feature matching, we use a custom matching algorithm. We initially used a KNN but discovered that it was too slow, it forced us to pivot to a custom algorithm.

Once the features were extracted and the objects were detected, the target detector would return the image coordinates of the detected targets' corners. 

This data is then sent to the localisation pipeline.

### 3. Target Localisation

Using the drone pose from the IMU, the GPS coordinates of the images, the GPS coordinates of the boundary, and the image coordinates of the detected images, we're able to localise the actual GPS coordinates of the targets using 3D view reconstruction. We then aggregate the data for final transmission.

### 4. Data Aggregation & Reporting

We collect a bunch of data points, remove the outliers, and then finally send them to the base.