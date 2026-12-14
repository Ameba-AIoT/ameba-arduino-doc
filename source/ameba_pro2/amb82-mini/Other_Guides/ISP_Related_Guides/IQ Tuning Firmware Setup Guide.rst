.. _iq-tuning-firmware-setup:

IQ Tuning Firmware Setup Guide
================================

UVC Device Firmware Compilation
---------------------------------

To perform IQ tuning using RealCam, UVC Device application is required. Please refer to `UVC Device example guide <https://ameba-doc-arduino-sdk.readthedocs-hosted.com/en/latest/ameba_pro2/amb82-mini/Example_Guides/USB/UVC%20Device.html>`_ for firmware compilation and upload.

Once uploaded, the log file at startup will be display information as shown in the figure below, allowing users to confirm sensor, iq and VOE version information.

|firmware-info|

RealCam Setup Quick Guide
------------------------------

Refer to `RealCam Quick Start <https://github.com/Ameba-AIoT/ameba-tool-rtos-pro2/blob/main/IQ%20Tuning/README.md>`_ for the RealCam download and setup.

Launch RealCam 
-------------------

Enable USB UVC class and confirm that the tuning tool can output images

|usb-uvc-class|

Open the IQ tuning page by selecting the ISP Tuning Pro option.

|isp-tuning-pro|

Import IQ parameters (burn IQ parameters to device)
------------------------------------------------------

In the AmebaPro2 chip, the IQ parameters exist in a bin file.

Full IQ : It contains the parameters adjusted by different exposure modes, each mode consists of three modes, consisting of 6 IQ tables in total.

Partial IQ: The IQ parameters in each mode can also be an independent file, which can also be imported into Partial IQ.

Package the separately adjusted partial IQ into a complete full IQ using IQ Pack Tool. Once packaged, please add a header to the binary file using the same tool.

|iq-bin-index|

Export IQ parameters
-----------------------

- After the image parameters are tuned and updated to the IQ Table, the IQ parameters need to be transferred from RealCam Pro to
  Export(Partial IQ)

- The exported parameters will be saved in the file format of \*.bin (binary)

- Each tuning mode will have its own Partial IQ file

|save-iq-table|

Use RealCam to burn IQ.BIN
----------------------------

- The RealCam tool also has a built-in IQ.BIN burning function, which can burn the complete Full IQ and the individual Partial IQ

|iq-fw-manager|

.. |firmware-info| image:: ../../../../_static/amebapro2/Other_Guides/ISP_Related_Guides/IQ_Tuning_Firmware_Setup_Guide/firmware-info.png
   :width:  1227 px
   :height:  598 px
   :scale: 80%
.. |usb-uvc-class| image:: ../../../../_static/amebapro2/Other_Guides/ISP_Related_Guides/IQ_Tuning_Firmware_Setup_Guide/usb-uvc-class.png
   :width:  340 px
   :height:  211 px
   :scale: 90%
.. |isp-tuning-pro| image:: ../../../../_static/amebapro2/Other_Guides/ISP_Related_Guides/IQ_Tuning_Firmware_Setup_Guide/isp-tuning-pro.png
   :width:  528 px
   :height:  310 px
   :scale: 90%
.. |iq-bin-index| image:: ../../../../_static/amebapro2/Other_Guides/ISP_Related_Guides/IQ_Tuning_Firmware_Setup_Guide/iq-bin-index.png
   :width:  1087 px
   :height:  568 px
   :scale: 70%
.. |save-iq-table| image:: ../../../../_static/amebapro2/Other_Guides/ISP_Related_Guides/IQ_Tuning_Firmware_Setup_Guide/save-iq-table.png
   :width:  1693 px
   :height:  652 px
   :scale: 60%
.. |iq-fw-manager| image:: ../../../../_static/amebapro2/Other_Guides/ISP_Related_Guides/IQ_Tuning_Firmware_Setup_Guide/iq-fw-manager.png
   :width:  1659 px
   :height:  538 px
   :scale: 80%