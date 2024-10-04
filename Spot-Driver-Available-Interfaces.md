⚠️WORK IN PROGRESS⚠️

## Actions

### /execute_dance
### /manipulation
### /navigate_to
### /robot_command
### /trajectory

---

## Services

### /arm_carry
Trigger service to move the arm to the "carry" position
### /arm_stow
Trigger service to stow the arm
### /arm_unstow
Trigger service to unstow the arm to the "ready" position
### /claim
Trigger service to claim the robot to claim the robot (for example, will take control from the tablet)
### /clear_behavior_fault
Clear a behavior fault on the robot. The request requires the ID of the behavior fault which can be determined via the `/status/behavior_faults` topic.
### /close_gripper
Trigger service to close the claw gripper
### /delete_logpoint
SPOT CAM: delete a logpoint
### /delete_sound
SPOT CAM: delete a sound
### /dock
Dock the robot. The service requires the dock_id which is a number printed on the fiducial at the dock.
### /estop/gentle
E-stop the robot gently -- attempting to sit down first before powering the motors off
### /estop/hard
E-stop the robot by immediately cutting all power
### /estop/release
Release the E-stop so that the robot can be operated again
### /get_choreography_status
CHOREOGRAPHY: determine if your robot is licensed for choreography
### /get_gripper_camera_parameters
Get various parameters of the camera in the gripper (resolution, image size, brightness, etc).
### /get_inverse_kinematic_solutions
Query the robot for inverse kinematics solutions. Example on how this service works [here](https://github.com/bdaiinstitute/spot_ros2/blob/main/spot_examples/spot_examples/send_inverse_kinematics_requests.py) with documentation [here](https://github.com/bdaiinstitute/spot_ros2/blob/main/spot_examples/docs/send_inverse_kinematics_requests.md).
### /get_led_brightness
SPOT CAM: get the current brightness of the LED
### /get_logpoint_status
SPOT CAM: get the status of a logpoint
### /get_ptz_position
SPOT CAM get the current position of the PTZ camera
### /get_volume
SPOT CAM get the current volume used for playing sounds 
### /graph_nav_clear_graph
Clear graph nav graph
### /graph_nav_get_localization_pose
Get the pose according to graph nav localization
### /graph_nav_set_localization
Set the graph nav localization method (fiducial or waypoint)
### /graph_nav_upload_graph
Upload a graph nav graph
### /initialize_lens
SPOT CAM
### /list_all_dances
CHOREOGRAPHY
### /list_all_moves
CHOREOGRAPHY
### /list_cameras
SPOTCAM
### /list_graph
List graph nav waypoint IDs
### /list_logpoints
SPOT_CAM
### /list_ptz
SPOT CAM
### /list_sounds
SPOTCAM list the loaded sounds
### /list_world_objects
Lists the current world objects that Spot is keeping track of
### /load_sound
SPOTCAM load a sound that can later be played 
### /locomotion_mode
Set the gait of the robot to one of the following [Locomotion Modes](https://dev.bostondynamics.com/protos/bosdyn/api/proto_reference.html#locomotionhint)
### /max_velocity
Modifies the mobility parameters to limit the maximum velocity that the robot can move during motion commands (this affects trajectory commands)
### /open_gripper
Trigger to open the gripper
### /override_grasp_or_carry
Service to force Spot to override the grasp or carry state of the gripper/arm
### /play_sound
SPOTCAM
### /power_off
Trigger service to power the motors off
### /power_on
Trigger service to power the motors on
### /recorded_state_to_animation
CHOREOGRAPHY
### /release
Trigger to return the lease on the body
### /retrieve_logpoint
SPOT CAM
### /robot_command
### /rollover
Trigger service to roll the robot over so that the battery can be removed from underneath it
### /self_right
Trigger service to self right the robot
### /set_gripper_camera_parameters
Set various parameters of the camera in the gripper (resolution, image size, brightness, etc).
### /set_led_brightness
SPOT CAM: set brightness of Spot Cam's LEDs
### /set_ptz_position
SPOT CAM: set Spot Cam to point at a certain pan-tilt-zoom
### /set_volume
SPOT CAM: set the volume of Spot Cam
### /sit
Trigger service to make the robot sit down
### /spot_check
Trigger to run the [spot check service](https://dev.bostondynamics.com/protos/bosdyn/api/proto_reference#spotcheckservice)
### /stair_mode
Set a boolean to indicate if the robot should be in stair mode
### /stand
Trigger service to make the robot stand up
### /start_recording_state
CHOREOGRAPHY: Start recording the state of the robot to later play back as choreography
### /stop
Trigger service to make the robot stop executing a command
### /stop_dance
CHOREOGRAPHY: Trigger service to stop execution of a dance
### /stop_recording_state
CHOREOGRAPHY: Stop recording the state of the robot to later play back as choreography
### /store_logpoint
SPOT CAM
### /tag_logpoint
SPOT CAM
### /take_lease
Trigger service to take the lease of the robot
### /undock
Trigger service to undock the robot
### /upload_animation
CHOREOGRAPHY
### /upload_sequence
CHOREOGRAPHY

---

## Topics

### /arm_joint_commands
Publish to this topic to command the joint angles of the arm. The type of the message is `sensor_msgs/msg/JointState`. It should contain the names [arm_sh0, arm_sh1, arm_el0, arm_el1, arm_wr0, arm_wr1, arm_f1x] and desired positions for each element. (Velocity and effort components of the joint state message are not used!)
### /body_pose
Publish to this topic to command the robot's body to move to a desired pose relative to the nominal standing pose without moving its feet. Only the z component of the position component is used. The orientation component will attempt to twist the body.
### /cmd_vel
Publish to this topic to command the robot to walk at a given velocity. Only the x and y components of the linear twist are used, and only the z component of the angular twist is used. 
### /manipulation_state
Reports on if the gripper is open/closed, if the arm is stowed/unstowed, if the arm is carrying anything, and the velocity of the end effector in different frames.
### /odometry
Gives the position and velocity of the robot in either the `odom` or `vision` frame
### /odometry/twist
Gives the velocity of the robot in either the `odom` or `vision` frame
### /status/battery_states
Reports the status of the battery, including current charge.
### /status/behavior_faults
Reports on a list of faults that the robot is currently experiencing. (Ideally this list is empty).
### /status/end_effector_force
Reports on the estimated force at the end effector
### /status/estop
Reports on the estops that are currently active on the robot.
### /status/feedback
Reports on whether the robot is sitting, standing, or moving.
### /status/feet
Reports on the location of each foot with respect to the body frame, as well as if each foot is in contact with the floor.
### /status/leases
Reports on the status of each lease on the robot, including who owns them.
### /status/metrics
Reports on how long the robot has been on and how far it has traveled since then.
### /status/mobility_params
Reports on current mobility parameters for the robot -- including if it is in stair mode, and what kind of gait is set.
### /status/power_states
Indicates what kind of power state the motors are in (powered, powering on/off, etc)
### /status/system_faults
Reports on if there are any active system faults on the robot
### /status/wifi
Reports on the wifi connection of the robot
