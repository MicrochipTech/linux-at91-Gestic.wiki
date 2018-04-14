## **Debug Interface**

A sysfs interface has been added to the mchp_3d_i2c driver to provide an API for user space utilities.  The interface is provided as a series of files under the sysfs filesystem.

The files should be in the location:

/sys/bus/i2c/drivers/mchp_3d_i2c/b-00xx/

where: 
b: i2c adapter number
xx: slave address of device

## **Debug Attributes**

As the MGC3140 processes air gestures, interrupts are generated signaling a valid detection.  The messages are read by the Linux driver and parsed to determine the type of gestures being done.

After parsing the message payload, the attributes created by the Linux driver are available to be read.

