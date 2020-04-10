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
Get the xenomai source code from the github.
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
If the build is successful, those below files will be generated under '../' directory.

![build](../images/build.jpg)

## 5. Kernal Install
Install those new kernel packages in the target board. Add the dedicated value of kernel command line to GRUB_CMDLINE_LINUX="" in '/etc/default/grub' file. Then update the grub configuration and reboot the system.
<details>
  <summary>dedicated comand line value</summary>
"i915.enable_rc6=0 i915.enable_dc=0 i915.disable_power_well=0 i915.enable_execlists=0 i915.powersave=0 processor.max_cstate=0 intel.max_cstate=0 processor_idle.max_cstate=0 intel_idle.max_cstate=0 clocksource=tsc tsc=reliable nmi_watchdog=0 nosoftlockup intel_pstate=disable idle=poll noht nosmap mce=ignore_mce nohalt acpi_irq_nobalance noirqbalance vt.handoff=7 rcu_nocbs=1 rcu_nocb_poll nohz_full=1 isolcpus=1 irqaffinity=0 xenomai.allowed_group=1234"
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
Download 'xenomai-3.1.tar.bz2' package from xenomai.org and install it with the below steps. The program 'latency' will be generated in '/opt/xenomai-3.1/bin' folder and used to evaluate the xenomai latency.

  ```
  wget https://xenomai.org/downloads/xenomai/stable/xenomai-3.1.tar.bz2
  tar xvf xenomai-3.1.tar.bz2 
  cd xenomai-3.1
  ./configure –prefix=/opt/xenomai-3.1 --with-core=cobalt  --enable-smp  --enable-pshared 
  sudo make install
  sudo /opt/xenomai-3.1/bin/latency   ### successfully run means installation good!
  ```
Note: if "latency" program failed to run under root, please close group rt schedule policy use:

  `sysctl -w kernel.sched_rt_runtime_us=-1`


The 'glmark2' and 'stressapptest' are usded as background task when xenomai latency testing. You can install 'glmark2' and 'stressapptest' directly if the board is online. 

  ```
  sudo apt-get install glmark2
  sudo apt-get install stressapptest
  ```

Copy those packages to the target board manually and install them by 'dpkg' is also a valid option.

```
  sudo cp xenomai-3.1.tgz /opt
  sudo tar xvf xenomai-3.1

  sudo dpkg -i libpng12-0_1.2.54-1ubuntu1_amd64.deb
  sudo dpkg -i glmark2-data_2014.03+git20150611.fa71af2d-0ubuntu2_all.deb
  sudo dpkg -i glmark2_2014.03+git20150611.fa71af2d-0ubuntu2_amd64.deb
  sudo dpkg -i msr-tools_1.3-2build1_amd64.deb
```
[libpng12-0_1.2.54-1ubuntu1_amd64.deb](https://ubuntu.pkgs.org/16.04/ubuntu-main-amd64/libpng12-0_1.2.54-1ubuntu1_amd64.deb.html)

[glmark2_2014.03+git20150611.fa71af2d-0ubuntu2_amd64.deb](http://archive.ubuntu.com/ubuntu/pool/universe/g/glmark2/)

[glmark2_2014.03+git20150611.fa71af2d-0ubuntu2_amd64.deb](http://archive.ubuntu.com/ubuntu/pool/universe/g/glmark2/)

[msr-tools_1.3-2build1_amd64.deb](https://ubuntu.pkgs.org/18.04/ubuntu-main-amd64/msr-tools_1.3-2build1_amd64.deb.html)

[stressapptest](tools/stressapptest)

[tgz](tools/xenomai-3.1.tgz)

[libpng12-0_1.2.54-1ubuntu1_amd64.deb](tools/install/libpng12-0_1.2.54-1ubuntu1_amd64.deb)

[glmark2_2014.03+git20150611.fa71af2d-0ubuntu2_amd64.deb](tools/install/glmark2_2014.03+git20150611.fa71af2d-0ubuntu2_amd64.deb)

[glmark2_2014.03+git20150611.fa71af2d-0ubuntu2_amd64.deb](tools/install/glmark2_2014.03+git20150611.fa71af2d-0ubuntu2_amd64.deb)

[msr-tools_1.3-2build1_amd64.deb](tools/install/msr-tools_1.3-2build1_amd64.deb)

[run_glmark2.sh](tools/run_glmark2.sh)

[run_latency.sh](tools/run_latency.sh)

[run_stressapptest.sh](tools/run_stressapptest.sh)

[stressapptest](tools/stressapptest)

[turnoff_rt-group-sched.sh](tools/turnoff_rt-group-sched.sh)

[kernel-cmdline.txt](tools/kernel-cmdline.txt)

## 7. Testing Run

