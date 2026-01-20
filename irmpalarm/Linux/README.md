# irmpalarm
Allows to set alarm time on and get alarm time from IRMP Pico.
For use in VDRs shutdown script and commands.conf.

## Usage
```
irmpalarm [-d device] -s alarmtime -a
```
`-d` is the path to the device, defaults to `/dev/irmp_pico_led` - if you use the udev rule from `configuration/70-irmp.rules`, a symbolic link will be automatically created with this path for the device.

`-s alarmtime` The alarm is given in seconds into the future. `alarmtime` can be a (hexa)decimal value between `0` and `0xFFFFFFFF`.

`-a` returns the wakeup time set in the receiver, e.g.:
```
$ irmpalarm -a
	irmpalarm: 49710 days 6 hours 28 minutes 15 seconds
	VDRwakeup: Sat Feb 27 05:14:22 2162
```

## Examples:

set alarm time 1 hour ahead, which is 3600 seconds:
```shell
irmpalarm -d /dev/hidraw1 -s 3600
```
get the alarm time set on the IR receiver:
```shell
irmpalarm -d /dev/hidraw2 -a
```
set & get (over 136 years ahead ;-)) - this is the maximum possible future wakeup time:
```shell
irmpalarm -d /dev/hidraw0 -s 0xFFFFFFFF -a
```

### Usage in the VDR shutdown script
(the path to the script is set by the `--shutdown` argument for VDR - see `man 1 vdr`):
```shell
#!/bin/sh
irmpIRalarm [-d /dev/hidraw0] -s $2            # start in the given number of seconds ahead
# or
irmpIRalarm [-d /dev/hidraw0] -s $(($2 - 300)) # start 5 minutes earlier than VDR asks for
/bin/shutdown
```

### Usage in VDR's commands.conf:
```
irmpIRalarm [-d /dev/hidraw2] -a
```

