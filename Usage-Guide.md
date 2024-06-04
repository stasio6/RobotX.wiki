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