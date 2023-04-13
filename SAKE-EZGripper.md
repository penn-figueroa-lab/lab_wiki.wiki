## Installation
1. Install the following Python library for the gripper: https://github.com/SAKErobotics/libezgripper
2. For ROS, install the following ROS wrapper: https://github.com/SAKErobotics/EZGripper/tree/noetic-devel


SAKE EZ Gripper: [https://sakerobotics.com/](https://sakerobotics.com/)

Drivers: [https://github.com/SAKErobotics/SAKErobotics](https://github.com/SAKErobotics/SAKErobotics)

If there is a problem with the permission of USB port, check shamo1's answer [here](https://github.com/esp8266/source-code-examples/issues/26).

## Modification for smooth position control
1. Add following lines to "Gripper" class in "libezgripper/ezgripper_base.py"
```python
    def low_latency(self):
        self.set_max_effort(100)
        for i in range(len(self.servos)):
            self.servos[i].write_address(5, [20])
    
    def aim_position(self, position):
        position = remap(position, self.OPEN_DUAL_GEN1_POS, self.CLOSE_DUAL_GEN1_POS, 100, 0)
        position = self.scale(position, self.GRIP_MAX)

        for i in range(len(self.servos)):
            self.servos[i].write_word(30, self.zero_positions[i] + position)
```
2. Add following lines to "GripperAction" class in "EZGripper/ezgripper_driver/scripts/ezgripper_action_server.py"
```python
    def _execute_callback2(self, action_name, goal_handle):
        position = goal_handle.command.position
        self.grippers[action_name].aim_position(position)

        self._as.set_succeeded(self._result[action_name])
        if self._feedback[action_name].reached_goal:
            return True
        return False
```
3. Change some lines of initialization of "GripperAction" class in "EZGripper/ezgripper_driver/scripts/ezgripper_action_server.py"
```python
            self.grippers[action_name].calibrate()
            self.grippers[action_name].open()
            self.grippers[action_name].low_latency()

            self.joint_state_pub[action_name] = \
                rospy.Publisher('/{}/joint_states'.format(robot_ns), JointState, queue_size=1)

            rospy.Service(robot_ns + '/ezgripper_controller/'+ action_name + '/calibrate', \
                Empty, partial(self.calibrate_srv, action_name))

            self._as = \
                SimpleActionServer( \
                    robot_ns + '/ezgripper_controller/'+ action_name, \
                    GripperCommandAction, \
                    partial(self._execute_callback2, action_name), \
                    False)

            self._as.start()

        # Publishers
        self.diagnostics_pub = rospy.Publisher('/diagnostics', DiagnosticArray, queue_size=1)

        # Timers
        rospy.Timer(rospy.Duration(self.time_period), self.joint_state_update)
        # rospy.Timer(rospy.Duration(1.0), self.diagnostics_and_servo_update)
```

WTD: Implement a new force and velocity controller library for the gripper. The current library only supports very discrete grasping actions.
