UVC Device
==========

Materials
---------

- `AMB82-mini <https://www.amebaiot.com/en/where-to-buy-link/#buy_amb82_mini>`__ x 1

Example
-------

AmebaPro2 ISP can support compressed (H264 / H265 / JPG) and uncompressed (NV16 / NV12) image through UVC (wired transmission), and user can check video on pc with PC applications (e.g., Potplayer).

Connect the "Micro USB" into Arduino IDE device. Open the sample code in :guilabel:`File -> Examples -> AmebaUSB -> UVC_Device` Compile and upload to Ameba, then press the reset button. Connect the "USB OTG" via micro-USB cable to the target device such as PC, then use the Ameba device as a USB cam.

|image01|

.. note:: 
   Please ensure that the correct camera sensor option is selected. :guilabel:`Tools -> Camera Options -> <sensor_model>`

Review the USB cam driver as following picture.

|image02|

It is optional to open the Serial Monitor, review the processing log. At this stage "Micro USB" can be disconnected.

|image03|

Using AmebaPro2 as a USB Camera
---------------------------------

For others common PC applications (e.g., Windows apps, VLC, Zoom, OBS, and Google Meet), define the encoder UVCD_MJPG value to **1**, and for all other encoder options, set it to **0** in `UVCD_pram.h <https://github.com/Ameba-AIoT/ameba-arduino-pro2/blob/dev/Arduino_package/hardware/libraries/USB/src/UVCD_pram.h>`__ within your Arduino environment.

.. _iq-tuning-uvcd:

ISP Tuning Pro (IQ Tuning) Option
------------------------------------

Kindly ensure that the ``CONFIG_TUNING`` flag is enabled in ``project\realtek_amebapro2_v0_example\inc\platform_opts.h`` (it is enabled by default in Arduino SDK).

Refer to the :ref:`iq-tuning-firmware-setup` for the RealCam (Realtek's IQ Tuning tool) setup.

.. note::
   To download RealCam, kindly visit `IQ Tuning Tool GitHub <https://github.com/Ameba-AIoT/ameba-tool-rtos-pro2/tree/main/IQ%20Tuning>`_ for more information.

.. |image01| image:: ../../../../_static/amebapro2/Example_Guides/USB/UVC_Device/image01.png
   :width:  687 px
   :height:  671 px
.. |image02| image:: ../../../../_static/amebapro2/Example_Guides/USB/UVC_Device/image02.png
   :width:  493 px
   :height:  549 px
.. |image03| image:: ../../../../_static/amebapro2/Example_Guides/USB/UVC_Device/image03.png
   :width:  732 px
   :height:  672 px
