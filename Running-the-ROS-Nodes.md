


# Communication and Control Setup for Servos Using Raspberry Pi

## Hardware and Libraries
- Raspberry Pi
- TTL connector
- Power supply

## PCB Diagram on the Inchworm
<img width="790" alt="Screenshot 2024-04-13 at 2 25 04 PM" src="https://github.com/cambriapomeranz/MQP/assets/30950184/421805a2-a5a2-42a6-be0a-2a8edec473e4">
<img width="525" alt="Screenshot 2024-04-13 at 2 25 14 PM" src="https://github.com/cambriapomeranz/MQP/assets/30950184/861546a1-f53d-41d5-b4bc-1eb29a1e38db">

## Library Setup and Wiring
1. **Servo Communication**:
   - We are using a UART library developed by a third party for servo communication. For more details, see: [LewanSoul Servo Bus Library](https://github.com/austin-bowen/lewansoul-servo-bus).
   - Adjust the timeout settings as needed due to communication issues.

2. **TTL Connector**:
   - Purchase a TTL connector here: [TTL Connector](https://www.example.com/ttl-connector).
   - **Note:** Be cautious with the current and voltage as the TTL connector can easily break.

## Raspberry Pi Setup
1. **USB Connection**:
   - Plug the USB into the bottom left part of the Raspberry Pi (dark colored port).

2. **Edit Motor Controller**:
   - In `motor_controller.py`, edit the port configuration:
     ```python
     self.servo_bus = ServoBus('/dev/ttyUSB0')
     ```

3. **Power Connection**:
   - Connect power and ground to the power supply.
   - Use 8.4V only and set a current limit of 2.3 A to avoid damage.

## SSH and Code Management
1. **SSH Access**:
   - Access the Raspberry Pi via SSH:
     ```
     ssh smac@192.168.1.130  # Replace with your Pi’s username and IP
     ```
   - Password: `smac`

2. **Code Updates**:
   - Navigate to your project directory to update your code:
     ```
     cd ~/robot_ws/src/MQP
     git pull
     ```

## ROS Node Execution
1. **Environment Setup**:
   - For the initial setup, source ROS setup file:
     ```
     source /opt/ros/foxy/setup.bash
     ```

2. **Running ROS Nodes**:
   - Open two terminals. In the first terminal, run:
     ```
     colcon build
     source install/setup.bash
     ros2 run inchworm_control motor_controller.py
     ```
   - In the second terminal, replace `motor_controller.py` with `motor_walking.py` and run the same commands.

3. **Step File Management**:
   - Ensure `steps.txt` in the `block_simulation` directory is not empty.
   - Run simulations on a development computer, update `steps.txt`, and then push changes to the repository.
   - Pull these changes to the Raspberry Pi before running the inchworm.

## Shutdown Procedure
- When finished, push any changes and safely shutdown the Raspberry Pi:
