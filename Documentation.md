(as the project codebase becomes finalized, some parts of the documentation might still change)
## Code Documentation

Since the main focus of our project was image processing, `/camera/` is considered the root of this project. 

If you're unsure of what you're doing, we highly recommend you only interact with the contents of module `/camera/capture_pipeline.py`. It has everything necessary to perform E2E capture to reporting.

Only functions and classes mentioned in this documentation should be interacted with directly, changing other parts of the code can lead to undefined behaviour and thus are not documented.

### Changing Default Values

Constant values like `PIPELINE_JSON_ROOT` can be found under `capture_pipeline.py`. This file is also the root file which should be invoked using python to run the pipeline script.

### Class Descriptions

`SetInterval (interval: Float, action: cb)`

For every `interval` seconds, the `cb` function will be called. If the `cb` needs additional state variables, it needs to be a closure that closes some other function's state. You can invoke the interval from within that function.

### Function Descriptions

**`cam.py`**

- `main`

  - If the module is evoked as a script, then the main function is called. We do not recommend starting this module as a script (unless you want to test the camera or perform camera calibration), as it can interfere with some global interval states used in the main pipeline script. To know about the script arguments, the `--help` flag will report the available options with helpful hints.

- `capture_image`

  - By default captures a color 1920x1080 image. You can pass in a `(width: Int, height: Int)` tuple to change the resolution. The captured image is returned as a cv matrix object which can be directly converted into a numpy matrix.

- `save_image(path: String)`

  - Internally calls `capture_image` and saves the image to the path string.


`cv_utilities.py`

These are some useful helper functions that are used by other components.

- `load_target_image(path: String)`
  - Loads a target image from the specified file path. It reads the image in grayscale format and, if `TARGET_IMAGE_SIZES` is not `None`, it resizes the image to the specified dimensions. Finally, it returns the loaded target image.

- `load_camera_image(path: String, useColor: Boolean = False)`
  - Loads a camera image from the specified file path (either color or grayscale) and returns it.

- `normalize_corners(corners: List)`
  - Some functions return corners with a shape of (n,1,2) (so each corner is wrapped in a 1-element list). This function normalizes the corner list to a shape of (n,2) (or leaves it unchanged if it's already in the correct shape).

- `prepare_target_images(target_images: List, calculate_key_descriptors: Function)`
  - Prepares the target images for localization and object detection. If `TARGET_IMAGES_LOAD_FROM_FILE` is `True`, it loads each target image from the specified file path using `load_target_image`, calculates its key descriptors using the provided `calculate_key_descriptors` function, and stores the descriptors and image shape in the corresponding target image dictionary. If `TARGET_IMAGES_LOAD_FROM_FILE` is `False`, it loads the target images from a pickle file specified by `TARGET_IMAGES_PICKLE_PATH` (this is mainly to save time and is not yet implemented). It returns the prepared target images.

- `detect_optimal_corners(img: Image)`
  - Detects optimal corners in the input image using OpenCV's `cv2.goodFeaturesToTrack` function. It converts the image to grayscale, detects corners using `cv2.goodFeaturesToTrack` with the specified hyperparameters and refines the detected corners to subpixel accuracy using `corners_to_subpix2`.

- `corners_to_subpix2(img: Image, corners: List)`
  - Refines the corners to subpixel accuracy using OpenCV's `cv2.cornerSubPix` function.

- `get_closest_corners(targets: List, corners: List, max_dist: Float = CV_CORNERS_MATCHING_MAX_DISTANCE)`
  - Finds the closest corners to the target points. It iterates over each target point and finds the closest corner within the specified maximum distance `max_dist`. It returns a list of the closest corners corresponding to each target point.

- `detect_polygon_corners(img: Image)`
  - Detects polygon corners in the input image using OpenCV's contour detection. It converts the image to grayscale, applies binary thresholding using `cv2.threshold` with the specified `CV_POLYGON_BW_THRESHOLD`, finds contours in the thresholded image using `cv2.findContours`, filters contours based on the number of points and approximates polygons using `cv2.approxPolyDP` (with `CV_CURVE_DETECTION_ERROR` as a modifier to approximation precision), and if a contour has 4 points and its bounding rectangle dimensions exceed `CV_MIN_POLYGON_DETECTED`, considers it a valid polygon and adds its corners to the result. Finally, it returns the detected polygon corners.

`capture_pipeline.py`

- `main`

  - If the module is evoked as a script, the main function is called. The available options were mentioned in the Usage Guide table above. If you still need a reference, you can provide the `--help` flag for a detailed description.

- `pipeline(iter_count: Int, target_objs: Dictionary)`

  - This should primarily be evoked by the `execute_pipeline` function which sets up the required objects and interval timers for the iteration counters. This simply runs one iteration of the pipeline.

- `execute_pipeline`

  - Sets up the Interval timer and preloads the target images for localisation and object detection. It precomputes the features for the target images to save compute time during the pipeline. The `pipeline` function acts as a closure over the state variables defined under `execute_pipeline`, specifically the setup objects for use with the Interval timer.

- `get_cam_metadata`

  - Gets the IMU, GPS, and attitude data from the pixhawk.

`pixhawk_utils.py`

- `get_pixhawk_data(master: MavlinkConnectionObject)`

  - For example of how to get the master object, check out the `get_cam_metadata` function in the pipeline code. This function uses the master object to retrieve the IMU, GPS, and attitude data from the Pixhawk.

`object_detection.py`

- `detect_all_targets(image_data: Dictionary, target_objs: List[Dictionary])`

  - The **image_data** should contain the following fields:

    - `image` cv2 Image Object
    - `path` String path where image is stored
    - `gps` GPS data from pixhawk
    - `imu` IMU data from pixhawk
    - `att` attitude data from pixhawk

  - The **target_objs** should contain the following fields:

    - `name` name of the target
    - `descriptors` descriptors of the target
    - `image_shape` the shape of the image
  
  - Only the `image` field will be used for the purposes of target detection in this function. This iterates through all the preloaded reference target images (to save computation time, we just pass their descriptors) and then tries to find them in the just captured frame. It then composites the results and returns a list of objects containing `name` of the target, `corners` the list of corners of the detected match, and `found` indicating whether the target was found in the image.

- `calculate_key_descriptors(image: Image)`

  - Calculated the descriptors of the image using the SIFT algorithm

- `detect_object_sift(target_image_kd: Tuple[List[cv::KeyPoint], List[cv::Descriptor]], camera_image_kd: Tuple[List[cv::KeyPoint], List[cv::Descriptor]], target_image_shape: Tuple[Int, Int])`

  - Detects if the target image (given by it's keypoints and descriptors) appears in the camera image (given in the same way). Needs target image shape to work. Performs a KNN match and only takes unique enough matches (i.e. when first match is `1/CV_CORNER_MATCH_UNIQUENESS` times better than second match. If more than `CV_GOOD_MATCHES_NEEDED` founds, assumes target image was found in the camera image. Returns a tuple of whether the target image was found, and the persumed corned of the target image in the camera image (or empty array is target image was not found).

`localization.py`

- `localize(metadata: PixhawkMetadataObject, detectedObjects: List[DetectedObject])`

  - Uses the camera metadata to perform 3D view reconstruction to get real coordinates of the found targets. Adds a field `real_world_pos` to the `detectedObjects` parameter and then returns it.

- `get_img_center(corners: List[Tuple[Double, Double]], lat: Double, lon: Double, alt: Double, cam_R: np.array(3,3), object_side=DEFAULT_OBJECT_SIZE: Int)`

  - Calculates the real-world coordinates of the target given its corners, drone's latitude, longitude and altitude, as well as its pose matrix (`cam_R`) and target's dimensions (`object_side x object_side`).

`aggregator.py`

- `aggregate_results(detected_objects: List[DetectedObject])`

  - Collects all the captured data and performs **RANSAC** analysis to eliminate the outliers. Returns the list of inlier data points.

`calibrate_camera.py`

- Used to calibrate drone's camera and save the calibration results so the capture pipeline can use them. First a lot of calibration images should be taken and saved. Then the main function should be run, passing in as parameters the chessboard specification and the folder of the saved images. Command line arguments and use should be self-explanatory. The file to which the calibration matrices are saved should not be changes, or the change should be reflected in the calls of `load_coefficients`

- `load_coefficients(path=DEFAULT_CAMERA_CALIBRATION_MATRIX_PATH: String)`

  - loads calibration and distortion matrices and returns them as a tuple. Assumes they are saved in the file under `path`