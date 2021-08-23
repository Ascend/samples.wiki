![](https://img.shields.io/badge/Ascend-200DK-informational?style=flat&logo=huawei&logoColor=white&labelColor=080404&color=c31d20)
![](https://img.shields.io/badge/IC_Lab-HiSpark-informational?style=flat&logo=huawei&logoColor=white&labelColor=080404&color=c31d20)
![](https://img.shields.io/badge/NPU_Driver-1.0.10-informational?style=flat&logo=huawei&logoColor=white&labelColor=080404&color=c31d20)
![](https://img.shields.io/badge/CANN-5.0.2-informational?style=flat&logo=huawei&logoColor=white&labelColor=080404&color=c31d20)

# Atlas 200 DK Setup and Update Guide

### Useful Links
[Official Atlas 200 DK Developer Kit](https://support.huaweicloud.com/intl/en-us/environment-deployment-Atlas200DK202/atlased_04_0029.html "Atlas 200 DK Upgrade")<br>

[Ascend Samples](https://gitee.com/ascend/samples) <br>
[Ascend ModelZoo](https://www.hiascend.com/en/software/modelzoo)

[Ascend Wiki C++ ENV Preparation Guide](https://gitee.com/ascend/samples/blob/master/python/environment/prepare_ENV/README_200DK_EN.mdhttps://gitee.com/ascend/samples/blob/master/cplusplus/environment/prepare_ENV/README_200DK_EN.md)<br>
[Ascend Wiki Python ENV Preparation Guide](https://gitee.com/ascend/samples/blob/master/python/environment/prepare_ENV/README_200DK_EN.md)

[Ascend Wiki C++ ENV & Software Installation](https://gitee.com/ascend/samples/tree/master/cplusplus/environment)<br>
[Ascend Wiki Python ENV & Software Installation](https://gitee.com/ascend/samples/blob/master/python/environment/python_ENV/README_200DK_EN.md)


<hr>

### Table of Content (Setup)
**[0. Setup Hardware](#setup-hardware)**<br>
**[1. Development and Operating Environment Setup](#development-and-operating-environment-setup)**<br>
**[2. Install Software Dependencies (C++/Python)](#development-and-operating-environment-setup)**<br>

### Table of Content (Upgrade)
**[Check Version](#current-version)**<br>
**[Build from new SD Card](#flash-and-upgrade-sd-card)**<br>
**[Build from Docker Image](#build-from-docker)**<br>
**[Setup Virtual Environment](#setting-up-virtual-environment)**<br>

## Setup Hardware

To setup Atlas 200 DK hardware, please refer to [Official Atlas 200 DK Developer Kit](https://support.huaweicloud.com/intl/en-us/environment-deployment-Atlas200DK202/atlased_04_0029.html "Atlas 200 DK Upgrade")

## Development and Operating Environment Setup

**Development Environment**: the environment for model conversion or application development, which can run on CPU and does NOT rely on the Ascend processor. It requires `Ubuntu 18.04` OS. It can be installed on PC or Atlas 200 DK. [MindStudio](https://www.hiascend.com/software/mindstudio) IDE can be installed.

**Operating Environment**: the environment with Ascend processor to run Ascend AI model/applications. It requires Atlas 200 DK.

To setup the development and operating environment, you can refer to `Section 5 : Setup Development and Operating Environments' of the 'Ascend AI Processor and Software Stack Basics' Slides ([Download](https://obs-9be7.obs.cn-east-2.myhuaweicloud.com/turing/public/Course/1.%20Ascend%20AI%20Processor%20and%20Software%20Stack%20Basics.pptx)) on [Ascend community](https://www.hiascend.com/edu/universities). Alternative methods can be found at [Ascend Wiki - Setting Up the Development and Operating Environments](https://gitee.com/ascend/samples/wikis/Setting%20Up%20the%20Development%20and%20Operating%20Environments?sort_id=3736936)

<hr>

## Installing Software Dependencies
### C++
To configure the C++ environment and install dependencies, refer to the [Ascend Wiki C++ ENV Guide](https://gitee.com/ascend/samples/tree/master/cplusplus/environment)

### Python
To configure the Python environment and install dependencies (such as: `pip3`, `Pillow`, `OpenCV-Python3`, `FFmpeg`), refer to the [Ascend Wiki Python ENV Guide](https://gitee.com/ascend/samples/blob/master/python/environment/python_ENV/README_200DK_EN.md)


<hr>

## Table of Content (Upgrade)
**[Check Version](#current-version)**<br>
**[Flash & Upgrade SD Card](#flash-and-upgrade-sd-card)**<br>
**[Setup Virtual Environment](#setting-up-virtual-environment)**<br>

Before we begin upgrading the Atlas 200 DK, we need to check the software version of the device. Depending on its current version, we will either upgrade by downloading software components or flashing the SD card.

1. SSH to the Atlas 200 DK as the **HwHiAiUser** user
    
        ssh HwHiAiUser@192.168.1.2

2. Switch to the root user and check software versions of the device (Driver, Firmware, AI CPU, ACLlib)
        
        cat /var/davinci/driver/version.info
        cat /usr/local/Ascend/firmware/version.info
        cat /var/davinci/aicpu_kernels/version.info
        cat /home/HwHiAiUser/Ascend/acllib/version.info

> **NOTE**<br/>If the system components of the Atlas 200 DK are of the 1.73.xx.xx or earlier version, you will need to flash the SD card with an updated image. Otherwise you may refer to the official Atlas 200 DK developer guide and upgrade via downloading software components.
- <= 1.73.xx.xx - refer **[Flash & Upgrade SD Card](#flash-and-upgrade-sd-card)**<br>
- \> 1.73.xx.xx - refer to **[Official Atlas 200 DK Developer Kit](https://support.huaweicloud.com/intl/en-us/environment-deployment-Atlas200DK202/atlased_04_0029.html "Atlas 200 DK Upgrade")**

## Flash and Upgrade SD Card
We will create an updated system boot disk for the Atlas 200 DK by preparing an SD card. Having a SD card reader will make this step easier, otherwise you will need to connect the pins of the Atlas 200 DK with a jumper cap/wire before connecting the DK and running the SD preparation script.
> You may also follow the **[Official Ascend Wiki Guide](https://gitee.com/ascend/samples/wikis/Atlas200dk%E5%90%88%E8%AE%BE%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA--%E7%94%A8%E9%95%9C%E5%83%8F%E6%81%A2%E5%A4%8D%E7%9A%84%E6%96%B9%E5%BC%8F?sort_id=3706490)**

**If you have a SD card reader**:
The following procedure is done in Window's environment
1. [Download Etcher for Windows](https://www.balena.io/etcher/)
2. Download and extract image for the SD card (obtain `.iso` images from the URLs in the [Official Ascend Wiki Guide](https://gitee.com/ascend/samples/wikis/Atlas200dk%E5%90%88%E8%AE%BE%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA--%E7%94%A8%E9%95%9C%E5%83%8F%E6%81%A2%E5%A4%8D%E7%9A%84%E6%96%B9%E5%BC%8F?sort_id=3706490). We recommend going with versions at least [3.3.0.alpha001](https://c7xcode.obs.cn-north-4.myhuaweicloud.com/sdimg/3.3.0alpha001-catenation-32G-20210416.zip))
3. Insert the SD card to the card reader, connect it to the machine via USB, open Etcher and select the corresponding image and SD card. Hit Flash.  *Note: this can take up to 20-30mins*
4. Once the flashing is complete, remove the SD card from the card reader and insert it to the Atlas 200 DK. Power up the board and wait for it to upgrade the software automatically. Wait until the 4 LEDs to be fully lit up (this may take around 5-10mins).
> NOTE: Do not power off the board while it is upgrading else it can corrupt the image and you will have to restart.

## Build from Docker
Aside from flashing and upgrading the SD card, you may also build the Ubuntu environment from a docker image with MindStudio and Ascend Toolkit installed. Follow the [Ascend docker image usage guide](https://gitee.com/lovingascend/dockerimages/tree/master/Ascend-Toolkit-20.1)

1. Install Docker
2. Configure image acceleration
3. Pull the docker image
4. Create and configure the docker environment

> NOTE: Only version 3.3.0.alpha001 is released for Docker images as of now. If you are looking for CANN verisons newer than 3.3.0 then please manually download the drivers and upgrade by following the [Official Atlas 200 DK Developer Kit](https://support.huaweicloud.com/intl/en-us/environment-deployment-Atlas200DK202/atlased_04_0029.html "Atlas 200 DK Upgrade") or refer to the [Flash and Upgrade SD Card](#flash-and-upgrade-sd-card) section.

## Setting up Virtual Environment

### Conda
 Install miniconda and create virtual environments whenever you start to work on different projects to avoid package dependency conflicts.

 Visit the [official link (Miniconda installers)](https://docs.conda.io/en/latest/miniconda.html) and choose `Miniconda3 Linux-aarch64  64-bit` to install the compatible version on the 200 DK

### Pip Venv
 Alternatively you may create virtual environments using Python.  

    python3 -m venv <venv_name>

 > Include `--system-site-packages` to include system level packages 

 To activate and use the venv

    source <venv_name>/bin/activate

