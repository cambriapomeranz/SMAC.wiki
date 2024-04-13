# How to Create a New Move for the Inchworm Robot

## Important Notes
- **Inverse Kinematics**:
  - The calculations for inverse kinematics focus only on the end-effector (EE) location and not on the orientation of the inchworm.
  - There is no motion planning integrated. To avoid collisions, the desired step is divided into multiple smaller steps. Additionally, offsets are applied to certain motors individually.

## Code Implementation
- **Creating Movement**:
  - The following code block is used to move the robot. The 4th parameter in the function specifies which leg of the robot serves as the base link. In this example, leg 5 is used as the base link, and the EE coordinates are defined in relation to this base.

### Sample Code
```python
# Calculate the positions using the inverse kinematics function
theta1, theta2, theta3, theta4, theta5 = inverseKinematicsMQP(0, 3, 3, 5)

# Command to move the robot using the calculated angles
# 'theta2, theta3, theta4' adjusts the position of the corresponding motors based on Inverse Kinematics calculations
# '1' is the time in seconds for the move to complete
self.move_to(theta2, theta3, theta4, 1)
