## **Configuration**

The main configuration tool used to parameterize or tune the MGC3140 is called Aurea.
This tool is available through the Microchip website at the link:

[Aurea Software Download](http://www.microchip.com/mymicrochip/filehandler.aspx?ddocname=en565745)

The link to the User's Guide for the Aurea Graphical User Interface tool is:

[Aurea Graphical User Interface User's Guide](http://www.microchip.com/mymicrochip/filehandler.aspx?ddocname=en560897)

Many parameters in the MGC3140 require tuning before gestures and other events can be reliably handled by the Linux driver.  Most notably are the threshold settings for recognizing flick gestures.  If these settings are not correctly tuned, the device could generate false messages and unwanted interrupts to the Host. 


 
