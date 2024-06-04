Our UAV infrastructure is built as a standard S500 quadcopter form factor.

Our software and firmware stack runs over three different hardware compute platforms: the _low-level controller_, the _high-level controller_ and the _ground control station_.

Below we provide details about how all of these work individually and how they communicate with each other.

# Hardware
## Bill of Materials
- [S500 Quadcopter frame](https://a.co/d/021XrRW)
- [4x Tarot 380 kV motors](https://a.co/d/eLjCe61)
- [4x ESCs](https://a.co/d/gCfYWWt)
- [12-inch propellers](https://a.co/d/ieYoOsC)
- [Jetson Nano Developer Kit](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit)
- [Pixhawk 2.4.8 Kit](https://a.co/d/5iE9763)
- Radio TX controller
- RC-RX module
- [Arducam IMX291 160° ultra-wide](https://a.co/d/4SIG6B8)
- [5v regulator](https://www.readymaderc.com/products/details/matek-ubec-duo-esc-4a-12v-5v)
- [Remote ID module](https://holybro.com/products/remote-id?variant=43034167279805)
- [5000mAh 22.2v Lipo baterry](https://a.co/d/2d386Fz)

## Assembly 

Detailed assembly instructions for the S500 drone frame can be found [here](https://docs.px4.io/v1.11/en/frames_multicopter/holybro_s500_v2_pixhawk4.html).
The model of the Pixhawk is different but the connector connections should be equivalent.

The hardware assembly is mainly based on the following diagram

<img src="https://docs.px4.io/main/assets/pixhawk_infographic2.B07zgBM6.jpg" alt="Pixhawk wiring diagram" width="700"/>

The connection between the Pixhawk and the Jetson Nano is done over a UART connection, which is described in detail [here](https://www.hackster.io/Matchstic/connecting-pixhawk-to-raspberry-pi-and-nvidia-jetson-b263a7).

# Software

## Low-level controller
The autopilot module is in charge of performing sensor fusion and running low-level algorithms to control the speed of each of the motors, and provides a higher level interface that allows easy integration and manipulation of the drone by other systems.
We use the [__Pixhawk 2.4.8__](https://ardupilot.org/copter/docs/common-pixhawk-overview.html) as our autopilot module, running the latest version of the [__Arducopter__](https://ardupilot.org/copter/docs/copter-introduction.html) firmware.

## High-level controller
Our companion computer runs the compute-intensive parts of our pipeline, in particular the object detection and localization algorithms as well as connection to the local network for result reporting and debugging. We decided to go with the [__Jetson Nano Developer Kit__](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit) for this purpose, as it has support for hardware-accelerated image processing jobs thanks to it's CUDA cores, while still being power efficient enough to run off our Lipo battery. Unfortunately, at the time of writing the Nano has been deprecated by NVIDIA, so the latest version of Linux that we were able to run is 18.04.

We write our pipeline mainly using Python 3.8, and mainly modules such as OpenCV and Pymavlink. The bindings of both of these libraries in the Python programming language turned out to be incredibly useful and surprisingly performant in real world situations.
We also use Tmux in order to run the Python pipeline without the risk of it crashing after and interrupted connection, and to implement different logic for starting the localization pipeline on boot of the Jetson.

## Ground-control station
The ground control station provides a number of abstraction and high level options to manipulate the UAV from a laptop, phone or tablet.
Our main tool for GCS has been [QGroundControl](http://qgroundcontrol.com/), which provides a very intuitive interface and a lot of functionality in a convenient manner. 
We also used it's flashing capabilities to update the version of our Pixhawk.

Another option that we tried is [MAVProxy](https://ardupilot.org/mavproxy/docs/getting_started/index.html). 
This CLI-based alternative is also quite powerful, but has a steeper learning curve.
However, being terminal-first makes it an ideal tool when running on a headless system, as is the case of our Jetson when mounted on the drone.

## Sensors
The main sensors we use for our pipeline are the Arducam, and the GPS and IMU readings that are relayed to the companion computer from the pixhawk. Luckily, the Pixhawk already filters and aggregates the raw readings from these sensors for use in int internal control routines.
This means that we can basically take the readings and use them directly in our code.

## Communication
The three main computing systems communicate with one another using the [MAVLink](https://mavlink.io/) protocol, which has become the de-facto standard for communication with UAVs and other autonomous robotics systems.
The Pixhawk-Jetson connection is established via a UART link which provides a low-latency channel for the real time communication required between the autopilot and the companion computer.
On the other hand, the Pixhawk-GCS communication is handled via radio telemetry, which in turn has the advantage of allowing a very large range of operation, allowing several miles of separation between the UAV and the ground station in ideal conditions.


