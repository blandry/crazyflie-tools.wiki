####PREREQS

- Install LabJack drivers for U3
- Install LabJackPython

____

- Make sure to source .bashrc

``source ~/.bashrc``

- Check by checking $CLASSPATH (should contain lcm.jar)

``echo $CLASSPATH``

- Make types in lcm/

``./make_types.sh``

Setup p

``sudo python setup.py install``

- In same terminal, run lcm-spy

``lcm-spy &``

- In same terminal, run vortexsensor.py

``./vortexsensor.py``

- To log data, just run lcm-logger

``cd /Users/pflomacpro/crazyflie-tools/logs/cf2``

``mkdir *NEWLOGDIR*``

``lcm-logger``

____


Command for convert logs to .mat.

Run this in the directory of the log file of interest:

``python ~/crazyflie-tools/matlab/sysid/log_to_mat.py -f -l crazyflie_t lcmlog-2015-04-02.00``

