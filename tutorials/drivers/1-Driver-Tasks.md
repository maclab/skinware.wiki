## The Job of the Driver

A Skinware driver is an application that knows how to interact with a particular robot skin.  Beyond that, Skinware
expects little from a driver, which in short includes declaring the skin structure and providing sensor data.

Skinware takes callbacks from the driver to perform these two actions when necessary.

### Declaring the Skin Structure

Skinware handles the task of sharing the structure of the robot skin with other applications, and thus it requires to
first know this structure.  Skinware also tries to abstract away from the differences in robot skin technologies.  As
far as the robot skin structure is concerned, Skinware views the skin as follows:

- The robot skin consists of lots of _sensors_.  A sensor could be of any _type_, such as tactile, temperature or other.
  Each sensor is expected to be periodically measurable and have a pose (position and orientation) relative to some
  robot link.
- Sensors are grouped in _modules_.  A module is a set of closely-related sensors, for example placed on the same PCB,
  or measured by the same chip.  For non-modular skins, one could imagine that each sensor is also one module.
- Modules are grouped in _patches.  A patch is a piece of skin handled by a microcontroller.  One could expect that
  a failure in said microcontroller would prevent data acquisition from all the sensors in that patch.

The following image identifies these components in the CySkin technology.  In this image, _taxel_ is a tactile sensor.

![Why Skinware](http://maclab.github.io/skinware/wiki-images/cyskin.svg)

(Note: some browsers can't correctly render SVG files)

The driver is expected to discover the structure of the robot skin it is supposed to manage.  For identification
purposes, each sensor needs to be given a type and a unique id within sensors of that type.  This combination of type
and unique id is later used by services such as calibration to match attributes with sensors, such as its pose.  If the
underlying robot skin does not provide facilities to derive a unique identifier from, the driver could simply assign
ids based on the order in which sensors were discovered, if possible in such a way that a rediscovery of the same
network provides the same ordering.

To recap, the information requested by Skinware from a driver regarding the structure of the robot skin are the
following:

- The total number of patches,
- The number of modules in each patch,
- The number of sensors in each module,
- The type and unique identifier of each sensor in each module.

> **Advanced Tip**
> 
> Skinware allows a driver to detach itself at runtime and reattach at a later point.  This could be due to power
> saving, for example to shut down parts of skin that are unnecessary at some point, or simply to restart a faulty
> hardware. Once returned, the driver could be faced with two situations; either all users have detached from the
> pieces of skin it manages, knowing that the driver is down, or they are still attached to it.  In the former case,
> the driver could be representing any robot skin, as if it were just introduced to Skinware.  In the later case
> however, the driver can only reattach to Skinware if it is representing the exact same robot skin as before.
> Therefore, in the former case, the driver is required to provide the information indicated above.  In the later case,
> Skinware already has these information and the driver is requested to simply verify that the skin it is representing
> is the same as what Skinware thinks.  If they are different, for example because another piece of skin is now
> attached to the computer, or parts of the robot skin have died and are no more discovered, the driver cannot reattach
> to Skinware until all users have detached themselves from the skin represented by this driver.

### Providing Sensor Data

Skinware handles the task of creating real-time data acquisition threads and propagating the gathered data to users and
services.  The driver is thus solely required to actually gather the data from the hardware.  This task can widely vary
depending on the robot skin technology used and completely depends on the developer of the driver.

The driver initially needs to declare itself to Skinware, by providing the following information:

- A short name.  A name consisting of up to 3 characters that identifies the driver,
- The period of data acquisition.

Once the driver is up and running, a callback will be called _from real-time context_ periodically that would require
the driver to provide the sensor data in a buffer allocated by Skinware.  The order of the sensors in this buffer is
the same as provided by the driver (as in the previous section), laying out all sensors of all modules of all patches in
the order of patches, then modules and then sensors.

---

Next: See [[driver's interaction with Skinware | 2-Driver-Skinware]] for how the above operations translate to code.
