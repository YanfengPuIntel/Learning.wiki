# Contents
* [1 Overview](##1-overview)
* [2 Enviroment Setup](#2-enviroment-setup)
* [3 SourceCode Download](#3-sourcecode-download)
* [4 Package Build](#4-package-build)
* [5 Kernal Install](#5-kernal-install)
* [6 Tools Install](#6-tools-install)
* [7 Testing Run](#7-testing-run)

***

## 1. Overview
This Wiki will tell you how to set up an environment to do the performance test on xenomai.

## 2. Enviroment Setup
Install Ubuntu Desktop 18.04
  [https://ubuntu.com/tutorials/tutorial-install-ubuntu-desktop](https://ubuntu.com/tutorials/tutorial-install-ubuntu-desktop)

Source code download and package building depend on the following tools and libraries.

  ```
  sudo apt-get update
  sudo apt-get install -y git build-essential libssl-dev libelf-dev python nasm openssl gcc-multilib
  ```

## 3. SourceCode Download
Get the source code from the github.
  [https://github.com/intel/linux-stable-xenomai](https://github.com/intel/linux-stable-xenomai)
  
  ```
  git clone https://github.com/intel/linux-stable-xenomai
  cd linux-stable-xenomai
  git checkout F/4.19.59/base/ipipe/xenomai_3.1
  ```

## 4. Package Build
Create the 'out' directory to save the temporary build result, then start the build procedure.

  ```
  mkdir ../out
  cp arch/x86/configs/xenomai_test_defconfig ../out/.config
  make O=../out oldconfig
  make bindeb-pkg O=../out KDEB_PKGVERSION=3.1 -j$(nproc --all)
  ```
If the build is successful, those below files will be generated in '../' directory.

![build](../images/build.jpg)

## 5. Kernal Install
Install those new kernal packages and add dedicated value of kernal command line to GRUB_CMDLINE_LINUX="" in '/etc/default/grub' file, then update the grub configuration and reboot the system.
<details>
  <summary>dedicated comand line value</summary>
i915.enable_rc6=0 i915.enable_dc=0 i915.disable_power_well=0 i915.enable_execlists=0 i915.powersave=0 processor.max_cstate=0 intel.max_cstate=0 processor_idle.max_cstate=0 intel_idle.max_cstate=0 clocksource=tsc tsc=reliable nmi_watchdog=0 nosoftlockup intel_pstate=disable idle=poll noht nosmap mce=ignore_mce nohalt acpi_irq_nobalance noirqbalance vt.handoff=7 rcu_nocbs=1 rcu_nocb_poll nohz_full=1 isolcpus=1 irqaffinity=0 xenomai.allowed_group=1234
</details>

  ```
  sudo dpkg -i linux-image-4.19.59-xenomai+_3.1_amd64.deb
  sudo dpkg -i linux-headers-4.19.59-xenomai+_3.1_amd64.deb
  sudo dpkg -i linux-libc-dev_3.1_amd64.deb
  sudo nano /etc/default/grub
  sudo update-grub
  reboot
  ```

## 6. Tools Install
Using 'glmark2' as a background task when testing the latency.

  `sudo apt-get install glmark2`

## 7. Testing Run

