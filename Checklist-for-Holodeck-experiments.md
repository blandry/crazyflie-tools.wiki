## Pre-flight checklist
- Flash firmware if needed:
```
cd crazyflie-firmware-2
make cload
```
- Charged batteries
- Trajectories to run (xtraj & utraj)

## Holodeck Checklist

#### Vicon
- Start Vicon (black box in corner)
- Open Vicon tracker software
- Load system (DRL)
- Load calibration (DRL/cchoi 7/24)
- Select box next to object
- Wave it around and verify Vicon tracks it live

#### Client Laptop
-  cmake .. -DCMAKE_CXX_COMPILER=g++-4.8
- password: drc2012
- Plug ethernet into DRC laptop
- `cd ~/code/crazyflie-tools/`
- Run vicon script with correct object name `vicon/bin/vicon_lcm_client objectname`
- Run lcm-spy to make sure you can see object
- Edit estimation/__init__.py to have the correct vicon object name
- Edit controller.py for XHAT_START and XHAT_DESIRED
- Run simpleclient.py `runsimpleclient` alias on DRC laptop


### For Drake controllers

- /home/drc/code/drake-distro/drake/pod-build/bin/drake_viewer `drakeviewer` alias on DRC laptop
- Open Matlab instance
- addpath_drake in code/drake-distro/drake/ (make sure to do in right spot)
- addpath_crazyflie in code/crazyflie-tools/
```
$ cd /home/drc/code/drake-distro/drake/pod-build/bin
$ ./drake_viewer
```


Then

- runtilqr

or

- create an xtraj and utraj
- runtvlqr
- ./simpleclient
- hover
- offset up
- play to start
- also make sure to change xhat desired in controller.py


In Nose

bin/vicon_lcm_client crazyflie2_2 192.168.10.1

PYTHONPATH=/home/drc/code/crazyflie-tools/crazyflie-clients-python/lib/:$PYTHONPATH ./simpleclient.py

