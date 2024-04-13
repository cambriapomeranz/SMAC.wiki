# Raspberry Pi 4 Model B Setup Instructions

## Equipment and Software
- Raspberry Pi 4 Model B
- Micro SD card
- Monitor and keyboard
- Internet connection

## Initial Setup
1. **Flash Micro SD Card**:
   - Use the Raspberry Pi Imager to flash your micro SD card with **Ubuntu 20.04 for 64-bit architecture**.

2. **Configure Imager Settings**:
   - In the extra options of the Raspberry Pi Imager, enable SSH.
   - Input your WiFi credentials. **Note:** ROS cannot run on WPI's WiFi. We used Pinciroli’s Nest Lab WiFi on the second floor of Unity.
   - Set the correct country code to `US`.

3. **Account Credentials**:
   - Set and remember your username and password. We used `smac` for both.

## Connect to WiFi
1. **Install Micro SD and Initial Boot**:
   - Insert the flashed micro SD card into the Raspberry Pi.
   - Connect the Raspberry Pi to a monitor and a keyboard.

2. **Test Network Connection**:
   - Open a terminal and type:
     ```
     ping 8.8.8.8
     ```
   - If the network is unreachable, follow this tutorial to input WiFi credentials: [Setup WiFi on Raspberry Pi 4](https://huobur.medium.com/how-to-setup-wifi-on-raspberry-pi-4-with-ubuntu-20-04-lts-64-bit-arm-server-ceb02303e49b)

## SSH and ROS Installation
1. **Remove Peripherals**:
   - Once connected to WiFi, you no longer need the monitor and keyboard.

2. **SSH into Raspberry Pi**:
   - From a computer on the same network, SSH into the Raspberry Pi.

3. **Install ROS 2 Foxy**:
   - Follow the steps outlined here for a bare-bones install: [ROS 2 Foxy Installation](https://www.ros.org/reps/rep-2001.html#id17)

## Repository and Additional Setup
1. **Prepare Workspace**:
   - Create a directory for your robot workspace:
     ```
     mkdir -p ~/robot_ws/src
     ```

2. **Clone Repository**:
   - Navigate to `src` and clone the necessary repository.

3. **Install GPIO Library for Servos**:
   - Update packages and install the GPIO library:
     ```
     sudo apt-get update
     sudo apt-get -y install python3-rpi.gpio
     ```
   - **Reboot** the system to apply changes:
     ```
     sudo reboot
     ```

## Testing
- Before using the repository, test your setup with the basic examples provided on the ROS website.
