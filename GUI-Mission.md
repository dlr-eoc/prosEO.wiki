## Mission

Show the mission details the user is logged in for.

![mission](https://github.com/dlr-eoc/prosEO/raw/master/src/images/GUI-mission-2.0.0.png)

See 'Mission', 'Spacecraft' and 'Payload' in [Mission Configuration](https://github.com/dlr-eoc/prosEO/wiki/Data-Model-Reference#mission-configuration) for attribute details.

**Spacecrafts**: Show the list of spacecrafts of this mission. **Code** and **Name** links to the list of orbits of this spacecraft.

![orbit](https://github.com/dlr-eoc/prosEO/raw/master/src/images/GUI-spacecraft-2.0.0.png)

There are some possibilities to select a subset of orbits:
* _Number from_: The first orbit number to select for the list.
* _until_: The last orbit number to select for the list.
* _Start Time from_: The earliest start time to select for the list.
* _until_: The latest start time to select for the list.

Pressing the `Show Orbits` button activates the selection.

**Mission**: Reference to the mission of this orbit.

**Spacecraft**: The code of the spacecraft creating orbit.

Further details are described in part 'Orbit' of [Mission Configuration](https://github.com/dlr-eoc/prosEO/wiki/Data-Model-Reference#mission-configuration).
