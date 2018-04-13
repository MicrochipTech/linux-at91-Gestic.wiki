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

## **Kconfig**

Modifications to the Kconfig located in the /drivers/input/touchscreen will ensure, that during the configuration of the kernel, the Gestic 3D driver will be available as an option to be compiled.  

Below is added to the Kconfig file:
```
   config TOUCHSCREEN_MCHP_3D_I2C
	   tristate "Microchip 3D I2C controller"
	   depends on I2C
	   help
	   Say Y here if you have a Microchip 31x0 I2C Controller and 
	   want to enable support

	    To compile this driver as a module, choose M here: the
	    module will be called mchp_3d_i2c.
```
## **Makefile**

The following change to the Makefile was added:
```
   obj-$(CONFIG_TOUCHSCREEN_MCHP_3D_I2C)	+= mchp_3d_i2c.o
```
This will ensure that the driver will be included in the build.

## **Merging driver changes using git**

If you are using the exact version as a branch or tag, changes from our repository can be merged into your kernel tree using git.

To add the remote configuration while in a local repository:

```
   git remote add gestic-3d https://github.com/MicrochipTech/linux-at91-Gestic.git
```
To merge changes:

```
   git fetch gestic-3d --tags
   git merge <tag>
```
Example tag = gestic_v4.9-20180413

## **Platform Data**

The driver can be configured using device tree.

```
     mchp_3d_i2c@42 {
	compatible = "microchip,mchp_3d_i2c";
	reg = <0x42>;
	interrupt-parent = <&pioE>;
	interrupts = <10 0x2>;	/* Falling Edge ?? */
	pinctrl-names = "default";
	pinctrl-0 = <&pinctrl_mgc31x0_irq>;
};
```
The I2C address used for the MGC3140 is ```0x42```. 
i2c1 is used on the SAMA5D3 Xplained board running at a rate of 100kHZ.

## **Interrupt Configuration**

The GPIO used for the interrupt is PE10 on the expansion header of the SAMA5D3 Xplained board.  The interrupt is configured for ```IRQF_TRIGGER_LOW``` for the chip TS line.  

```
    pinctrl_mgc31x0_irq: mgc31x0_irq {
	atmel,pins =
	<AT91_PIOE 10 AT91_PERIPH_GPIO AT91_PINCTRL_PULL_UP_DEGLITCH>;
```


 