- Start Matlab instance

### In Matlab

- addpath_drake
- cd /Users/pflomacpro/crazyflie-tools/matlab
- addpath_crazyflie
- cf = Crazyflie

### In terminal

- cd /Users/pflomacpro/crazyflie-tools
- /Users/pflomacpro/drake-distro4/drake-distro/build/bin/ddConsoleApp -m crazyflieviewer &

### In Matlab

- cf.visualizeStateEstimates

### In terminal

- cd /Users/pflomacpro/crazyflie-tools/logs/cf2/wind0402
- lcm-logplayer -s 2 lcmlog-2015-04-02.01
- or better yet (@andybarry style)
- lcm-logplayer-gui

That should be it!



