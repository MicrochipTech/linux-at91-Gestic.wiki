## **Development Platform**

The developer will need to have Linux installed on the PC as a host or a virtual machine (e.g. VMWare). The driver has been developed and tested using Ubuntu Linux 16.04 LTS.

The driver was developed using an Atmel SAMA5D3 Xplained board connected to a MGC3140 HillStar development kit via expansion headers.  Although a SAMA5D3 board was used, the kernel modified in this repository can also be used on the SAMA5D4 and SAM9x5 family of MPUs.  The primary chip interface being used is I2C running at 100kHz.