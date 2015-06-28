## Pre-flight checklist
- Charged batteries
- Trajectories to run (xtraj & utraj)

## Holodeck Checklist

#### Vicon
- Start Vicon (black box in corner)
- Open Vicon tracker software
- Load system
- Load calibration
- Select box next to object
- Wave it around and verify Vicon tracks it live

#### Client Laptop
- password: drc2012
- `cd ~/code/crazyflie-tools/`
- `vicon/bin/vicon_lcm_client objectname`
- Plug ethernet into DRC laptop
- Run vicon script with correct object name
- Run lcm-spy to make sure you can see object
- Run simpleclient.py

### For Drake controllers

- Open Matlab instance
- addpath_drake in code/drake-distro/drake/
- addpath_crazyflie in code/crazyflie-tools/
- runtilqr

or
- create an xtraj and utraj
- runtvlqr
- ./simpleclient
- hover
- offset up
- play to start
- also make sure to change xhat desired in controller.py

