- Make sure to source .bashrc

``source ~/.bashrc``

- Check by checking $CLASSPATH (should contain lcm.jar)

``echo $CLASSPATH``

- Make types

``source ~/.bashrc``

- In same terminal, run lcm-spy

``lcm-spy &``

- In same terminal, run vortexsensor.py

``./vortexsensor.py``


____


Command for convert logs to .mat

``python ~/crazyflie-tools/matlab/sysid/log_to_mat.py -f -l crazyflie_t lcmlog-2015-04-02.00``

