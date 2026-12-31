---
date: 2026-12-28T16:29:24+01:00
draft: false
title: Laptop's pointing stick holds me hostage
summary: Filtering input events in Linux
description: 
---

The other day I had this laptop with a problem:
The mouse sprints away on its own across the screen and the cursor cannot be controlled. It's very difficult to use the laptop.

## Disable the device

**Problem:** Its [pointing stick](https://en.wikipedia.org/wiki/Pointing_stick) aka. nub stick aka. TrackPoint™ moves on its own with great magnitude and it cannot be compensated by a human.

**Task:** Disable pointing stick device

**Execution:** Disabling the pointing stick was my first solution and it worked for a year or so, until an update broke `xinput`. Initially a simple script with `xinput disable 6` run by `.bashrc` was enough.

But with an Ubuntu 22 or 24 the Wayland subsystem broke it and I decided to fix it differently now.

---

In the photo you can see that there are following mouse-like devices (from the top)

1. nub stick (without its blue cap)
2. mouse buttons
3. touchpad (with with it's virtual buttons)
4. fingerprint reader

![toshiba laptop input devices](pictures/laptop_mouse_inputs.JPG)

It turns out that disabling the erratic pointing stick (1.) disables also the mouse buttons (2.) and I took it upon myself to preserve buttons while disabling the stick only.

## Filter out offending signals

**Problem:** Disabled stick input device also disables the buttons under the keyboard.

**Task:** Disable the pointing stick movements but keep the buttons.

**Research** I already knew more-or-less how input on linux works. Here is a walk-through for the reader (that's you):

I will skip the discovery and driver part. Let's start from the point that there is a input device that already registered with the OS. You can see those with:

`$ cat /proc/bus/input/devices` returns all devices.
One of them, for example:

```
...

I: Bus=0011 Vendor=0002 Product=000a Version=0000
N: Name="TPPS/2 IBM TrackPoint"
P: Phys=synaptics-pt/serio0/input0
S: Sysfs=/devices/platform/i8042/serio1/serio2/input/input103
U: Uniq=
H: Handlers=event19 mouse2 
B: PROP=21
B: EV=7
B: KEY=70000 0 0 0 0
B: REL=3

...
```
`Sysfs` path directs us to the node that has all the info.
(`Sysfs` path is incomplete, you need to preceed it with `/sys`)

For example:
```
$ cat /sys/devices/platform/i8042/serio1/serio2/input/input103`:
TPPS/2 IBM TrackPoint
```

Here, `eventX` is important for us. 
`$ cat /sys/devices/platform/i8042/serio1/serio2/input/input103/event19/uevent`

```
MAJOR=13
MINOR=83
DEVNAME=input/event19
```

The last line, `DEVNAME` tells that the kernel emits events for the OS at `/dev/input/event19`

You can confirm with many tools what events are flying around. Let's use `evtest` from `evtest` package in Arch:

```
# evtest /dev/input/event19
Input driver version is 1.0.1
Input device ID: bus 0x11 vendor 0x2 product 0xa version 0x0
Input device name: "TPPS/2 IBM TrackPoint"
Supported events:
  Event type 0 (EV_SYN)
  Event type 1 (EV_KEY)
    Event code 272 (BTN_LEFT)
    Event code 273 (BTN_RIGHT)
    Event code 274 (BTN_MIDDLE)
  Event type 2 (EV_REL)
    Event code 0 (REL_X)
    Event code 1 (REL_Y)
Properties:
  Property type 0 (INPUT_PROP_POINTER)
  Property type 5 (INPUT_PROP_POINTING_STICK)
Testing ... (interrupt to exit)
Event: time 1798476178.468718, type 2 (EV_REL), code 0 (REL_X), value -1
Event: time 1798476178.468718, type 2 (EV_REL), code 1 (REL_Y), value 11
Event: time 1798476178.468718, -------------- SYN_REPORT ------------
Event: time 1798476178.481325, type 2 (EV_REL), code 0 (REL_X), value -1
Event: time 1798476178.481325, type 2 (EV_REL), code 1 (REL_Y), value 11
Event: time 1798476178.481325, -------------- SYN_REPORT ------------
...
```

From "Supported Events" we learn that this device generates:
1. `EV_SYN` (0) - this is some sort of ack/synchronization after a write
2. `EV_KEY` (1) - this is for keys (=buttons)
3. `EV_REL` (2) - this is for relative motion

fun fact: my pointing stick does not report `EV_ABS` event type, but the other I tested does. I expect that it could report axial pressure exerted on the stick.

In the case of erratic cursor movements what I want to do is **filter out all relative events (`EV_REL`)**

**Execution:** You cannot really change the capabilites of a device other than to fork the driver or to pass some options to the driver to set it. I decided to not go this route which means I will need to "grab" the input device (capture its input) and re-emit it into a new input device. Less elegant, but elegant enough.

I wrote a script in Python which depends on a global `python(3)-evdev` being installed.

`mouse_alps_stick_filter_out_movement.py`
<br>
```
import sys
import asyncio
import evdev

stick_name = "AlpsPS/2 ALPS DualPoint Stick"
stick_evdev_InputDevice = None

devices = [evdev.InputDevice(path) for path in evdev.list_devices()]
for device in devices:
    if device.name == stick_name:
        stick_evdev_InputDevice = device
        break
else:
    print(f'Expected "{stick_name}" input device not found')
    sys.exit(1)
    
print('Found the expected stick mouse device!')

stick_filtered_device = evdev.uinput.UInput.from_device(stick_evdev_InputDevice.path, filtered_types=(evdev.ecodes.EV_SYN, evdev.ecodes.EV_REL, evdev.ecodes.EV_ABS), name=f'{stick_evdev_InputDevice.name} Filtered')

print(stick_filtered_device)

async def main(dev):
    with dev.grab_context():
        async for ev in dev.async_read_loop():
            if ev.type not in (evdev.ecodes.EV_REL, evdev.ecodes.EV_ABS):
                if ev.type == evdev.ecodes.EV_SYN:
                    #print("syn")
                    pass
                else:
                    stick_filtered_device.write_event(ev)
                    stick_filtered_device.syn()
        
asyncio.run(main(stick_evdev_InputDevice))

stick_filtered_device.close()
```

As you can see, you can construct `UInput` object from an `InputDevice` object in `evdev.uinput.UInput.from_device`. But there is one confusing, undocumented thing: `filtered_types` named argument *NEEDS* to contain `evdev.ecodes.EV_SYN` in the tuple - it will throw `OSError` otherwise. I find it werid. I learned this by realizing that the default value of this argument is `(evdev.ecodes.EV_SYN, evdev.ecodes.EV_FF)`

In the script I send the synchronization event after a write, since there are no other synchronization events otherwise.

The the script is installed in the system with a systemd service file:

`alps_mouse_stick_filter.service`
<br>
```
[Unit]
Description=Alps Point Stick filter to forward only button presses (mouse movement is erratic)

[Service]
ExecStart=/usr/bin/python3 /home/.../scripts/mouse_alps_stick_filter_out_movement.py

[Install]
WantedBy=multi-user.target

```

Running this from user's home is arguably not a good idea. I suppose it should somewhere in `/usr/local/` ..?

But now we have a new input device called "AlpsPS/2 ALPS DualPoint Stick Filtered" which can be configured in the DE.
This way you could create any input device, for example a custom mouse or custom keyboard. But for custom devices I would actually like to try the kernel driver route. I think python and evdev is elegant enough for virtual derivate devices like in this case. 

There is a post coming about writing a custom kernel input driver for an old multimedia remote, so stay tuned :)
