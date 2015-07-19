There are two main ways to control the crazyflie from an offboard computer. This depends on whether or not you want to use the onboard attitude controller or not. The onboard attitude controller adds stability to the system because it can run faster than the offboard controller.

First compile the firmware with the right flag so that the onboard controller is running or not.

    #define POSITION_CONTROL

If the line (under modules/src/offboardctrl.c) is uncommented, then the firmware will use the onboard attitude controller, and the input will be defined as desired roll, pitch, yaw, desired angular velocities and thrust. So using the following options in simpleclient.py

    CTRL_USE_POSITION_CONTROL = True

The following script will ask the onboard controller to stabilize zero roll, pitch and yaw, zero angular velocities and a thrust of 20 (a reasonible thrust if using the 'omegasqu' input type).

    import lcm
    import time
    from crazyflie_t import crazyflie_positioninput_t

    msg = crazyflie_positioninput_t()
    msg.timestamp = 0
    msg.input = [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 20.0]

    lc = lcm.LCM()
    while True:
        lc.publish("crazyflie_input", msg.encode())
        time.sleep(.01)

Note that the software is written so that the onboard controller **uses the yaw provided by the motion capture** if SE_LISTEN_TO_VICON is set to True. This adds a lot of stability to the system becsause it doesn't drift, but make sure that your coordinate frames match.

See figure 4-1 here: http://groups.csail.mit.edu/robotics-center/public_papers/Landry15.pdf

X_B should be aligned with motor #1.

You can also opt to not use the onboard controller. This gives you direct control of each individual motor. In this case, you need to recompile the firmware without the position control flag.

    //#define POSITION_CONTROL

Then you can use this option in the client:

    CTRL_USE_POSITION_CONTROL = False

And run the following script that would send a command of 21, 22, 23 and 24 to each individual motor (motor 1 to 4 in order in the list). It also sends an aditional offset to 2 that is added to each motor, resulting in commands of 23, 24, 25 and 26.

    import lcm
    import time
    from crazyflie_t import crazyflie_input_t

    msg = crazyflie_input_t()
    msg.input = [21.0, 22.0, 23.0, 24.0]
    mag.offset = 2.0

    lc = lcm.LCM()
    while True:
        lc.publish("crazyflie_input", msg.encode())
        time.sleep(.01)



