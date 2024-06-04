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

# Software
Our software and firmware stack runs essentially over three different platforms: the _low-level controller_, the _high-level controller_ and the _ground control station.

The low-level controller is in charge of performing sensor fusio

