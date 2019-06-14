
<!-- Global site tag (gtag.js) - Google Analytics -->
<!-- 
<script async src="https://www.googletagmanager.com/gtag/js?id=UA-139058406-1"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'UA-139058406-1');
</script>
-->

# PX4 Autopilot Simulink Interface
## Overview
Checking out the project: git clone [https://github.com/MichaelSkadan/PX4-Autopilot-Simulink-Interface](https://github.com/MichaelSkadan/PX4-Autopilot-Simulink-Interface)

The interface is implemented in C code which is then compiled to generate a Simulink S-Function. In Simulink a user defined S-Function block can be added and the generated S-Function name "PX4" can be specified as the "S-Function name: " parameter. Below is an example of this block. This block's file name is "PX4.slx".

![](https://github.com/MichaelSkadan/PX4-Autopilot-Simulink-Interface/blob/gh-pages/index_files/image001.png)

The Simulink PX4 Autopilot Interface C code consist of 2 main files; PX4Main.c and PX4Interface.h. The PX4Interface.h file declares the functions that the Simulink S-Function accesses when a simulation is running. There are 2 functions that the S-Function accesses; start and step. The start function is called when the Simulink simulation starts, and sets up the required communications functionality to interface with a software in the loop (SITL) PX4 autopilot over UDP on an IP network. The step function is called every cycle of the Simulink simulation. It sends senor measurement values from the Simulink simulation model to the SITL PX4 autopilot and receives actuator command values from the SITL PX4 autopilot.

A third file, BuildPX4Interface.m is utilized to compile and generate the Simulink S-Function. When this file is run, it invokes the C code compiler that is install on the computer. This generates 2 files; PX4.c and PX4.mexw64. This script must be run to generate the files in order for the Simulink S-function to work correctly.

Note: The current C code implementation only has support for running on a Windows machine.

Note: All testing has be conducted with Microsoft Visual Studios compiler install on the computer.

After the C code has been compiled and the Simulink S-Function block has been created. It can then be utilized in a Simulink vehicle simulation. Below is an example of a Simulink quadcopter vehicle simulation utilizing the Simulink S-Function PX4 Autopilot Interface.

This simulation also has 2 sensor blocks; IMU and GPS. In this example the quadcopter block takes motor control commands received from the PX4 Autopilot Interface block. These commands produces forces and moments that are applied to the equations of motion to generate new 6 degree of freedom vehicle state values. The vehicle state values are then utilized as input to the 2 sensor models. The sensor models' output is utilized as input to the PX4 Autopilot Interface. The PX4 Autopilot Interface sends the new sensor input data to the SITL PX4 autopilot and then receives new motor commands back from the SITL PX4 autopilot. This process is repeated every cycle of the simulation. The simulation is running at a fixed rate of 250Hz, which is set in the Simulink simulation settings and specified as the Delta time step of 4000 microseconds to the PX4 Autopilot Interface. The remote control value 65535 is being sent to the PX4 Autopilot Interface, indicating that the remote control values should not be used.
 
![](https://github.com/MichaelSkadan/PX4-Autopilot-Simulink-Interface/blob/gh-pages/index_files/image003.png)

With the Simulink model created, it can then be run and controlled by a SITL PX4 autpilot as shown below. This image was captured on a Windows 10 computer. The computer has Simulink and VirtualBox installed. Ubuntu is being run in VirtualBox. Ubuntu has the SITL PX4 autopilot and QGroundControl installed. In the image below. The left half is VirtualBox running Ubuntu, with QGroundControl on top and SITL PX4 autopilot command line interface (CLI) on the bottom. The right half is Windows running Simulink, with the simulation block diagram on top and the simulation's signal analysis on the bottom.

This image was captured after the vehicle had completed a simple mission. As can be seen in the signal analysis plot for the vehicle's altitude. The mission consisted of a takeoff, short hover at 5ft, longer hover at 10ft, and finally a landing.

When the Simulink simulation is run, the SITL PX4 autopilot CLI begins to update, indicating that it is communicating with the Simulink simulation. After the CLI outputs "EKF commencing GPS fusion", the vehicle is ready to fly a mission. At that point, on the QGroundControl window, the start mission option was selected. As the vehicle flies its mission, updates are displayed on the SITL PX4 CLI, indicating "Takeoff detected" and "Landing detected".

![](https://github.com/MichaelSkadan/PX4-Autopilot-Simulink-Interface/blob/gh-pages/index_files/image005.png)
 
Below is a diagram of the communication between the Simulink S-Function PX4 Autopilot Interface, the SITL PX4 autopilot, and the ground control station. All communication are via MAVLink over UDP on an IP network connected as shown in the diagram below. This example runs on a single Windows computer, though Ubuntu could also be run on a separate machine.

![](https://github.com/MichaelSkadan/PX4-Autopilot-Simulink-Interface/blob/gh-pages/index_files/image007.png)

Note: The current implementation of the PX4 Autopilot Simulink Interface requires the SITL PX4 autopilot to be on IP address 192.168.46.2.