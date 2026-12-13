## Rehabilitation robotics at FUM CARE

<a href="https://github.com/alisaadatpour2003-cmd/SetupMotor/blob/main/media/test-rig-and-control-cabinet.png"><img align="right" width="160" src="https://raw.githubusercontent.com/alisaadatpour2003-cmd/SetupMotor/main/media/test-rig-and-control-cabinet.png" alt="Knee test bench with its three coupled drives and control cabinet"></a>

At Ferdowsi University of Mashhad, I built a control system that reproduces knee motion under load. One motor tracks the knee angle, a second applies resistance, and a third provides assistance.

I implemented the gait algorithm in [Simulink and Stateflow](https://github.com/alisaadatpour2003-cmd/SetupMotor/tree/main/simulink) and [ROS 2](https://github.com/alisaadatpour2003-cmd/ros2-knee-test-bench) on the same bench. To check how the hardware responded, I calibrated the torque sensor and analyzed CAN timing alongside encoder feedback.

<br clear="right">

My work on [HEXA](https://github.com/alisaadatpour2003-cmd/hexa-hip-exoskeleton) and [NEXA](https://github.com/alisaadatpour2003-cmd/nexa-knee-exoskeleton) connects wearable sensors to motor control. I also develop [IMU firmware](https://github.com/alisaadatpour2003-cmd/imu-sensor-nodes) and test real-time drive communication with [FreeRTOS](https://github.com/alisaadatpour2003-cmd/epp-steering-test-bench) and [TwinCAT](https://github.com/alisaadatpour2003-cmd/SetupMotor/blob/main/docs/twincat-can-validation.md).

**[Engineering portfolio](https://github.com/alisaadatpour2003-cmd/robotics-portfolio) · [Development timeline](https://github.com/alisaadatpour2003-cmd/robotics-portfolio/blob/main/TIMELINE.md) · [Servo demo](https://github.com/alisaadatpour2003-cmd/SetupMotor/blob/main/media/h7-servo-commissioning.mp4)**
