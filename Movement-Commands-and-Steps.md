# How to Create a New Move for the Inchworm Robot

## Important Notes
- **Inverse Kinematics**:
  - The calculations for inverse kinematics focus only on the end-effector (EE) location and not on the orientation of the inchworm.
  - There is no motion planning integrated. To avoid collisions, the desired step is divided into multiple smaller steps. Additionally, offsets are applied to certain motors individually.

## Code Implementation
- **Creating Movement**:
  - The following code block is used to move the robot. The 4th parameter in the function specifies which leg of the robot serves as the base link. In this example, leg 5 is used as the base link, and the EE coordinates are defined in relation to this base.


## Step Status :construction:

| STEPS                          | Progress               |
|--------------------------------|------------------------|
| Step forward - no block        | ✅ Works       |
| Step forward - block           | ✅ Works       |
| Step left - no block           | ✅ Works       |
| Step left - block              | ✅ Works       |
| Grab up forward - no block     | ✅ Works       |
| Simplified Step down 1         | ✅ Works       |
| Simplified Step down 2         | ✅ Works       |
| Place up 2 - block             | ✅ Works       |
| Place up 3 - block             | ✅ Works       |
| Grab up left                   | ✅ Works       |
| Step right                     | ❌ Not implemented |
| Step right block               | ❌ Not implemented |


### Sample Code (No EE turn)
```python
# Calculate the positions using the inverse kinematics function
theta1, theta2, theta3, theta4, theta5 = inverseKinematicsMQP(0, 3, 3, 5)

# Command to move the robot using the calculated angles
# 'theta2, theta3, theta4' adjusts the position of the corresponding motors based on Inverse Kinematics calculations
# '1' is the time in seconds for the move to complete
self.move_to(theta2, theta3, theta4, 1)
```


### Sample Code (Turn with EE)
```python
# Calculate the new angles for turning using the inverse kinematics function
theta1, theta2, theta3, theta4, theta5 = inverseKinematicsMQP(3.3, 0, -1, self.time_to_move)

# Move to the new angles calculated
self.move_to(theta2, theta3, theta4, self.time_to_move)

# Adjustments to individual motors for finer control during the turn
self.motor_1.move_time_write(theta1-5, self.time_to_move)  # Adjusts motor 1
self.motor_5.move_time_write(theta5-2, self.time_to_move)  # Adjusts motor 5

# Add sleep and make sure the duration is synchronized
sleep(self.time_to_move)

