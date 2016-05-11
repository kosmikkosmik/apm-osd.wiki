Welcome to the apm-osd wiki!



apm-osd is my custom modification of MinimOSD with some stuff added, some stuff removed.

What it shows
Always-on
* per-cell battery voltage (I estimate number of cells by looking at failsafe voltage parameter)
* estimation of remaining flight time based on estimated battery level, power draw, distance and RTL speeds
* distance to home point
* altitude relative to home point
* battery percentage
* throttle percentage
* flight mode
* direction to home point
Temporary
* disarmed banner
* EKF warning/fail banner
* GPS warning/fail banner
* status text
* failsafe banner with reason

It also have an additional pane with internal statistics which can be switched on until arming only.

It doesn't have (I've removed it):
* configurability
* all panes except the ones shown avove
* support for imperial units
* different panes

Building
Just use included Visual Studio project.