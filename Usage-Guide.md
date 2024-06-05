## Requirements

- Pixhawk
- Python3
- Docker w/ Ubuntu 20.04 (to debug mavlink/optional)
- pip: pymavlink
- pip: opencv
- pip: opencv-contrib
- pip: scipy
- pip: numpy

## Command line arguments

| Argument | Description | Type | Default | Example Value |
|----------|-------------|------|---------|---------------|
| `--pixhawk-url` | The Pixhawk Device URL | String | `PIXHAWK_URL` | /dev/ttyTHS1 |
| `--interval` | Delay between each frame capture | Float | `PIPELINE_INTERVAL_DELAY_S` | 0.5 |
| `--num-captures` | Maximum number of captures | Int | `PIPELINE_NUM_MAX_CAPTURES` | 10 |
| `--image-root` | Root directory to store the captured frames | String | `PIPELINE_IMAGE_PATH_PREFIX` | /images/ |
| `--json-root` | Root directory to store the json metadata for captures (GPS, IMU, etc) | String | `PIPELINE_JSON_PATH_PREFIX` | /json/ |
| `--save-prefix` | Prefix string for each save json/img | String | `PIPELINE_SAVE_PREFIX` | (empty) |
| `--target-n` | Path to the "N" robot target | String | `PIPELINE_TARGET_N_PATH` | /targets/target_n.jpg |
| `--target-r` | Path to the "R" robot target | String | `PIPELINE_TARGET_R_PATH` | /targets/target_r.jpg |
| `--color` | Controls whether the frames are captured in color | Boolean | `PIPELINE_IMAGE_COLOR` | TRUE |
| `--clean` | Clean the previous captured data | Boolean (Positional) | `FALSE` | (positional) |
| `--picture-only` | Only capture the pictures (no target detection/localisation) | Boolean (Positional) | `FALSE` | (positional) |
| `--test-mode` | Process pre-captured image data | Boolean (Positional) | `FALSE` | (positional) |

## Constant values across files

There are other constants across our project that cannot be controlled through the command line arguments but are still important in controlling various functionalities in the project. We list them here. Our program works very well with the current set of values, however, one might be willing to experiment with different values in an attempt to improve the performance of various functions.

| Name | Description | Type | Current value | File |
|----------|-------------|------|---------|---------------|
| `AGGREGATOR_RANSAC_TOLERANCE` | The RANSAC tolerance in meters | Int | 15 (meters) | aggregator.py |
| `MSG_FREQ_HZ` | Frequency of GPS update messages | Int | 20 | autopilot.py |
| `TARGET_IMAGES_SIZES` | Tuple containing target images resize before processing | Tuple(Int, Int) (pixels) | (800, 800) | cv_utilities.py |
| `CV_NUMBER_CORNERS_DETECTED` | Number of corner detected by optimal corners | Int | 1000 | cv_utilities.py |
| `CV_CORNERS_QUALITY_LEVEL` | How large quality we require from optimal corners | Double | 0.01 | cv_utilities.py |
| `CV_CORNERS_MIN_DISTANCE` | How close do corners can be in optimal corners detection | Int (pixels) | 30 | cv_utilities.py |
| `CV_CORNERS_MATCHING_MAX_DISTANCE` | How far can the corners be to match in corner matching | Int (pixels) | 30 | cv_utilities.py |
| `CV_POLYGON_BW_THRESHOLD` | Brightness threshold for polygon detection | Int (out of 255) | 235 | cv_utilities.py |
| `CV_MIN_POLYGON_DETECTED` | Min dimensions of polygon detected | Int | 30 | cv_utilities.py |
| `DEFAULT_OBJECT_SIZE` | Target object dimension (assuming its square) | Int (centimeters) | 150 | localization.py |
| `CV_GOOD_MATCHES_NEEDED` | How many good matched are needed to detect a target | Int | 20 | object_detection.py |
| `CV_CORNER_MATCH_UNIQUENESS` | How much better a match has to be from a second best match to treat it as unique | Double (<1) | 0.80 | object_detection.py |
| `CV_USE_DENOISING` | Should we use denoising before image processing | Boolean | False | object_detection.py |
| `CV_CORNER_MATCH_UNIQUENESS` | How much better a match has to be from a second best match to treat it as unique | Double (<1) | 0.80 | object_detection.py |
| `CV_USE_OPTIMAL_CORNERS` | Should we use optimal corners for corner detection | Boolean | True | object_detection.py |
| `CV_USE_POLYGON_CORNERS` | Should we use polygon detection for corner detection | Boolean | True | object_detection.py |