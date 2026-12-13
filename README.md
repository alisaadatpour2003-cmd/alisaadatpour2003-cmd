# Ali Saadatpour

I build embedded motion-control systems for rehabilitation robots and test benches at FUM CARE, Ferdowsi University of Mashhad.

My main project is [SetupMotor](https://github.com/alisaadatpour2003-cmd/SetupMotor), a test bench that reproduces knee motion under load. The two implementations below run on the same hardware.

[View the test bench](https://github.com/alisaadatpour2003-cmd/SetupMotor/blob/main/media/test-rig-and-control-cabinet.png) · [Project portfolio](https://github.com/alisaadatpour2003-cmd/robotics-portfolio) · [LinkedIn](https://www.linkedin.com/in/ali-saadatpour-b57846340/)

## Selected projects

| Project | My work |
| --- | --- |
| **[Simulink · Knee test bench](https://github.com/alisaadatpour2003-cmd/SetupMotor/tree/main/simulink)** | I used Stateflow to sequence three drives on a hardware-in-the-loop bench. A Maxon EPOS4 tracks knee angle while FUM and SMC motors apply load and assistance. |
| **[ROS 2 · Knee motion replay](https://github.com/alisaadatpour2003-cmd/SetupMotor/tree/ros2/knee-trajectory-100hz/ros2-bench)** | I implemented the Simulink knee-motion algorithm in ROS 2. A Python node publishes position and both torque targets together at a configured 100 Hz. C++ nodes command the drives and collect feedback. |
| **[HEXA · Hip exoskeleton](https://github.com/alisaadatpour2003-cmd/hexa-hip-exoskeleton)** | I integrated ROS 2 and SocketCAN on Raspberry Pi for bilateral hip assistance, with IMU and motor logging for gait analysis. |
| **[NEXA · Knee exoskeleton](https://github.com/alisaadatpour2003-cmd/nexa-knee-exoskeleton)** | I worked on the ROS 2 motor interface, encoder and IMU feedback, and STM32 firmware for foot-pressure sensing. |
| **[IMU · ICM-20948](https://github.com/alisaadatpour2003-cmd/imu-sensor-nodes)** | I worked on wireless ESP32 and STM32G431 CAN sensor nodes and verified two-way CAN communication between an ESP32 and a Raspberry Pi. |
| **[Real-time motion control](https://github.com/alisaadatpour2003-cmd/epp-steering-test-bench)** | I used TIM7 and FreeRTOS on an STM32H743 to schedule 1 kHz CANopen setpoints for a Delta ASDA-A2. I also tested [TwinCAT and PCAN on an EPOS4](https://github.com/alisaadatpour2003-cmd/SetupMotor/blob/main/docs/twincat-can-validation.md) and studied [Windows scheduling jitter](https://github.com/alisaadatpour2003-cmd/windows-realtime-jitter). |

I also work on [nonlinear two-link robot control](https://github.com/alisaadatpour2003-cmd/link2r-control) and [multisensor CAN logging](https://github.com/alisaadatpour2003-cmd/multisensor-can-data-logger) for EMG, inertial, plantar-pressure and load-cell signals.
