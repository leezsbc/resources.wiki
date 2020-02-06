## Product overview


**Leez P710 Datesheet**
* URL：https://drive.google.com/open?id=1acmepnGqdE-hwkIm9-fgDryVSvmtLMX-


**Leez P710 Schematic Design**
* URL: https://drive.google.com/file/d/1SWblq5oQiJTvLUiWCVftcRUYN7oW-e5H/view?usp=sharing

**User Manual**
* https://drive.google.com/open?id=1E7TVdK4CzOu4Gf-6vP1t9VL53wxKp3_s

## Burning Tools

**DriverAssitant_v4.5_Device driver**
* URL：https://drive.google.com/drive/folders/1iLR_vsHGFcry_EQxEnQlgfgbgaUjZ6j3?usp=sharing

**FactoryTool_v1.63_eMMC brush **
* URL：https://drive.google.com/drive/folders/1ZzNU-Je6bCo9CMDgAg2OMX1kH3d4Klk4?usp=sharing

**SDDiskTool_v1.57_SD card brush （Windows）**
* URL：https://drive.google.com/drive/folders/1A8ZcjEZ5CZRN3FpGnQaIXw3yJ7fo5ZdI?usp=sharing

**SDDiskTool_v1.57_SD card brush（Linux）**
* URL: https://drive.google.com/open?id=1h8nZ5632dqksZBV1287etZpo8U4AqJwq

## OS Images

**Android9.0**
* URL:https://drive.google.com/drive/folders/1r4qQLp7O_6BHDzJBk21-OaQ0baV-Qjbt?usp=sharing

**Android7.1**
* URL:https://drive.google.com/drive/folders/13paPO-sAVXH265a5NcrQo0EgTC6xxf-6?usp=sharing

**DebianFS_Leez**
* URL：https://drive.google.com/drive/folders/11ETJOgnIqI5TBjP5tKuO4IPS-gpUK9J1?usp=sharing
* Admin：root Password：leez

## IoT Cloud Platform

**Amazon AWS**
* URL: https://devices.amazonaws.com/detail/a3G0h00000778LOEAY/Leez-P710

**Azure IoT**
* URL: https://catalog.azureiotsolutions.com/details?title=Leez-P710&source=null

## Open Source


**Linux Source code**
* URL: https://github.com/leez-SBC

**Android7 Source code**
* URL: https://pan.baidu.com/s/1P2Y6JpaeULubfa91Pr0Y6w 
* Password: w2id

**Android9 Source code**
* URL: https://pan.baidu.com/s/1LjRMRSdT21Ik7BxCmvTL_g 
* Password: 6amw 


## Sample APP

**USB-Camera Test**
* URL: https://drive.google.com/drive/folders/1-4xr4LHKbt7n6g9P_rSnUpkEUEKU1Ghq?usp=sharing

**Dual-Camera Test**
* URL: https://drive.google.com/drive/folders/1ZiG2K711dlhjEbBTDfzsHJOAY2_4F9fS?usp=sharing


## Q&A

**1. How to format TF card correctly?**
* It is suggested that SD disk tool v1.57, which is provided by the government, be formatted in other ways (e.g. in windows/linux/android system), which may lead to restart crash, inconsistency between display capacity and nominal capacity.

**2.  How to deal with the abnormal phenomena after TF card formatting under Android 7.1?**
* Using SD disk tool v1.57 to format TF cards with more than 32GB capacity (excluding 32GB), under Android 9.0 system, the capacity of TF cards is normal. At present, under Android 7.1 system, the capacity of TF card is 4M. Please note that this is a problem of RK formatting tool. Although the capacity of TF card is not displayed properly, it does not affect the normal use of TF card under this system.

**3. If there are systems on eMMC and TF cards, which one should be started first?**
* The system start-up sequence is "TF card first".。

**4. Does Android 7.1 support booting from TF cards?**
* None

**5. Does Android 9.0 support booting from TF cards?**
* Yes

**6. Android 9.0 will encounter failure when it starts the system on TF card and eMMC at the same time.**
* When the TF card is equipped with Android 9.0 and eMMC is equipped with a bootable system at the same time, the system boot will fail, which is the limitation of the current Rockchip.。

**7. How to switch audio output**
* Leez P710 connects to HDMI monitors and monitors connected through USB Type C interfaces. By default, it takes precedence over the output sound of the ear socket (except for alarm clock functions). If you need to switch voice to a non-default voice output device, you can use third-party software for switching, such as Soundabout software.. 
* URL：https://pan.baidu.com/s/14cUMqCnMOo8eF3VH1fpM3Q Password：s7bd 


**8. Does Leez P710 have a MIC module?**
* No analog MIC is installed on the board. Users who need this function can install analog MIC or I2S external sound card module by themselves.

**9. Can the brightness adjustment function of the system adjust all monitors?**
* The brightness adjustment function can only adjust the Mipi interface display, and the brightness of HDMI/DP is not controlled by the system.

**10. How to deal with the problem of displaying time inconsistency?**
* Under Android 9.0, the display time of the system's start-up and unlock login interface is inconsistent with the display time after entering the system. This is the limitation of Android 9.0. This problem does not affect the function of the system. After unlocking and entering the system, the time returns to normal. If the requirement is displayed correctly, the display time of the interface can be changed to non-display in the second development.

**11. Does the product support dual-screen display of different content?**
* By default, dual-screen co-display is supported. If dual-screen co-display is needed, deep development is needed.

**12. How to use the dual camera function of the product?**
* By default, the product supports dual cameras and information acquisition at the same time. It needs to use the software supported by official development. (If you need to provide it, please contact the administrator at Leezinfo@lenovo.com.) If you need two cameras to take photos and videos, you need users to develop their own.

**13. Why does the video end at a certain time?**
* In the course of video recording, when the video file exceeds 3.8GB, the video will be automatically terminated. Because of the limitation of FAT32 and video caching, the product automatically stops recording when the default video is about 3.8G. If video recording restrictions need to be lifted, secondary development is needed.

**14. Which camera modules are currently supported by Leez P710?**
* MIPI: CAM1320； USB: UVCprotocol.。

**15. Which 4G modules are currently supported by Leez P710?**
* Quectel：EM05

**16. What tfcards does Leez P710 currently support?**
* Samsung 32G TF C10；Samsung 64G TF C10；Samsung 128G TF C10；SanDisk 32G TF C10；SanDisk 64G TF C10；SanDisk 128G TF C10

