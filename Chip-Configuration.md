## **Configuration**

The main configuration tool used to parameterize or tune the MGC3140 is called Aurea.
This tool is available through the Microchip website at the link:

[Aurea Software Download](http://www.microchip.com/mymicrochip/filehandler.aspx?ddocname=en565745)

The link to the User's Guide for the Aurea Graphical User Interface tool is:

[Aurea Graphical User Interface User's Guide](http://www.microchip.com/mymicrochip/filehandler.aspx?ddocname=en560897)

Many parameters in the MGC3140 require tuning before gestures and other events can be reliably handled by the Linux driver.  Most notably are the threshold settings for recognizing flick gestures.  If these settings are not correctly tuned, the device could generate false messages and unwanted interrupts to the Host.

## **Runtime Parameters**

After the parameterization of the MGC3140, the sensor data outputs are enabled for certain types of data.
The MGC3140 allows some features to be enable in runtime.  Using the _MSG_ID_ (0xA2) and the _Set_RUNTIME_PARAMETER_ID_ (0xA0) to enable the Gesture and AirWheel data. (0x0a).

```
setGestIDFlags_Enable[16] = { 0x10, 0x00, 0x00, 0xA2, 0xA0, 0x00, 0x00, 0x00, 0x0a, 0x00, 0x00, 0x00, 0xFF, 0xFF, 0xFF, 0xFF };
```
 
