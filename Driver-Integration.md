## **mchp_3d_i2c I2C driver Integration**

The mchp_3d_i2c driver is integrated into the LINUX4SAM repository starting with the Linux kernel 4.9.x, which is found in this forked repository.  The driver has also been confirmed to work in the 4.1 and 4.4 Linux kernels.

## **github**

The reference driver is available from github, at this URL:

[https://github.com/MicrochipTech/linux-at91-Gestic](https://github.com/MicrochipTech/linux-at91-Gestic)

Each individual tested release is given a tag.  The initial release is tagged gestic-v4.9-20180413 which would be a driver for Linux 4.9, tested on the 13th of April.  

The commits to the release can be seen at:

https://github.com/MicrochipTech/linux-at91-Gestic/commits/gestic_v4.9-20180413

## **Importing driver into tree**

The individual driver file can be found in the tagged release:

[https://github.com/MicrochipTech/linux-at91-Gestic/raw/gestic_v4.9-20180413/drivers/input/touchscreen/mchp_3d_i2c.c](https://github.com/MicrochipTech/linux-at91-Gestic/raw/gestic_v4.9-20180413/drivers/input/touchscreen/mchp_3d_i2c.c)

This file should be placed in the equivalent directory of your kernel tree, replacing any existing versions.
