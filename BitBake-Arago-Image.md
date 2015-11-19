TI provides a guide to build tisdk, which is a tisdk acturally

http://processors.wiki.ti.com/index.php/Processor_SDK_Building_The_SDK

The arago's guide is more detailed.

http://arago-project.org/wiki/index.php/Setting_Up_Build_Environment

However, linaro toolchain download link in this page doesn't work for me. Use the one in TI's guide instead.

The download takes a long period, maybe in days.

The built is OK. command is 

```
export PATH=$PATH:/home/ma/gccarm/gcc-linaro-4.9-2015.05-x86_64_arm-linux-gnueabihf/bin
MACHINE=am335x-evm bitbake core-image-minimal
```

The output is located at

```
[TOPDIR]/build/arago-tmp-external-linaro-toolchain/deploy/images/am335x-evm
```

looks something like

```
total 573972
drwxr-xr-x 2 ma ma      4096 11月 19 14:07 ./
drwxrwxr-x 3 ma ma      4096 11月 13 17:40 ../
-rw-rw-r-- 2 ma ma    126139 11月 18 18:12 config-4.1.13-g16e5889b9d-r22b-arago4.2-am335x-evm-20151118054338.config
-rw-rw-r-- 2 ma ma    126139 11月 19 13:43 config-4.1.13-g16e5889b9d-r22b-arago4.4-am335x-evm-20151119052816.config
-rw-rw-r-- 2 ma ma    127536 11月 19 14:05 config-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evm-20151119055606.config
-rw-rw-r-- 2 ma ma    127536 11月 18 18:06 config-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151118054338.systest.config
-rw-rw-r-- 2 ma ma    127536 11月 19 13:37 config-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151119052816.systest.config
-rw-rw-r-- 2 ma ma    127536 11月 19 14:03 config-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151119055606.systest.config
lrwxrwxrwx 1 ma ma        72 11月 19 14:05 config-am335x-evm.config -> config-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evm-20151119055606.config
lrwxrwxrwx 1 ma ma        78 11月 19 14:05 config-am335x-evm.systest.config -> config-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151119055606.systest.config
-rw-r--r-- 1 ma ma      1046 11月 19 14:07 core-image-minimal-am335x-evm-20151119055606.rootfs.manifest
-rw-r--r-- 1 ma ma   7676951 11月 19 14:07 core-image-minimal-am335x-evm-20151119055606.rootfs.tar.gz
-rw-r--r-- 1 ma ma        93 11月 19 14:07 core-image-minimal-am335x-evm-20151119055606.rootfs.tar.gz.md5
-rw-r--r-- 1 ma ma  13893632 11月 19 14:07 core-image-minimal-am335x-evm-20151119055606.rootfs.ubi
-rw-r--r-- 1 ma ma  13205504 11月 19 14:07 core-image-minimal-am335x-evm-20151119055606.rootfs.ubifs
lrwxrwxrwx 1 ma ma        60 11月 19 14:07 core-image-minimal-am335x-evm.manifest -> core-image-minimal-am335x-evm-20151119055606.rootfs.manifest
lrwxrwxrwx 1 ma ma        58 11月 19 14:07 core-image-minimal-am335x-evm.tar.gz -> core-image-minimal-am335x-evm-20151119055606.rootfs.tar.gz
lrwxrwxrwx 1 ma ma        62 11月 19 14:07 core-image-minimal-am335x-evm.tar.gz.md5 -> core-image-minimal-am335x-evm-20151119055606.rootfs.tar.gz.md5
lrwxrwxrwx 1 ma ma        55 11月 19 14:07 core-image-minimal-am335x-evm.ubi -> core-image-minimal-am335x-evm-20151119055606.rootfs.ubi
lrwxrwxrwx 1 ma ma        57 11月 19 14:07 core-image-minimal-am335x-evm.ubifs -> core-image-minimal-am335x-evm-20151119055606.rootfs.ubifs
lrwxrwxrwx 1 ma ma        48 11月 13 17:40 MLO -> MLO-am335x-evm-2015.07+gitAUTOINC+8b4300ee79-r13*
lrwxrwxrwx 1 ma ma        48 11月 13 17:40 MLO-am335x-evm -> MLO-am335x-evm-2015.07+gitAUTOINC+8b4300ee79-r13*
-rwxr-xr-x 2 ma ma     69388 11月 13 17:40 MLO-am335x-evm-2015.07+gitAUTOINC+8b4300ee79-r13*
-rw-rw-r-- 2 ma ma  64629177 11月 18 18:12 modules-4.1.13-g16e5889b9d-r22b-arago4.2-am335x-evm-20151118054338.tgz
-rw-rw-r-- 2 ma ma  64632898 11月 19 13:43 modules-4.1.13-g16e5889b9d-r22b-arago4.4-am335x-evm-20151119052816.tgz
-rw-rw-r-- 2 ma ma  67460178 11月 19 14:05 modules-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evm-20151119055606.tgz
-rw-rw-r-- 2 ma ma  67454892 11月 18 18:06 modules-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151118054338.systest.tgz
-rw-rw-r-- 2 ma ma 132088454 11月 19 13:37 modules-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151119052816.systest.tgz
-rw-rw-r-- 2 ma ma 132077980 11月 19 14:03 modules-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151119055606.systest.tgz
lrwxrwxrwx 1 ma ma        76 11月 19 14:05 modules-am335x-evm.systest.tgz -> modules-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151119055606.systest.tgz
lrwxrwxrwx 1 ma ma        70 11月 19 14:05 modules-am335x-evm.tgz -> modules-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evm-20151119055606.tgz
-rw-r--r-- 2 ma ma       294 11月 19 14:06 README_-_DO_NOT_DELETE_FILES_IN_THIS_DIRECTORY.txt
-rw-r--r-- 1 ma ma       232 11月 19 14:07 ubinize.cfg
-rwxr-xr-x 2 ma ma    373908 11月 13 17:40 u-boot-am335x-evm-2015.07+gitAUTOINC+8b4300ee79-r13.img*
lrwxrwxrwx 1 ma ma        55 11月 13 17:40 u-boot-am335x-evm.img -> u-boot-am335x-evm-2015.07+gitAUTOINC+8b4300ee79-r13.img*
lrwxrwxrwx 1 ma ma        55 11月 13 17:40 u-boot.img -> u-boot-am335x-evm-2015.07+gitAUTOINC+8b4300ee79-r13.img*
lrwxrwxrwx 1 ma ma        59 11月 13 17:40 u-boot-spl.bin -> u-boot-spl.bin-am335x-evm-2015.07+gitAUTOINC+8b4300ee79-r13*
lrwxrwxrwx 1 ma ma        59 11月 13 17:40 u-boot-spl.bin-am335x-evm -> u-boot-spl.bin-am335x-evm-2015.07+gitAUTOINC+8b4300ee79-r13*
-rwxr-xr-x 2 ma ma     68868 11月 13 17:40 u-boot-spl.bin-am335x-evm-2015.07+gitAUTOINC+8b4300ee79-r13*
lrwxrwxrwx 1 ma ma        69 11月 19 14:05 zImage -> zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evm-20151119055606.bin
-rw-r--r-- 2 ma ma     31349 11月 18 18:12 zImage-4.1.13-g16e5889b9d-r22b-arago4.2-am335x-bone-20151118054338.dtb
-rw-r--r-- 2 ma ma     33030 11月 18 18:12 zImage-4.1.13-g16e5889b9d-r22b-arago4.2-am335x-boneblack-20151118054338.dtb
-rw-r--r-- 2 ma ma   3222176 11月 18 18:11 zImage-4.1.13-g16e5889b9d-r22b-arago4.2-am335x-evm-20151118054338.bin
-rw-r--r-- 2 ma ma     39891 11月 18 18:12 zImage-4.1.13-g16e5889b9d-r22b-arago4.2-am335x-evm-20151118054338.dtb
-rw-r--r-- 2 ma ma     37202 11月 18 18:12 zImage-4.1.13-g16e5889b9d-r22b-arago4.2-am335x-evmsk-20151118054338.dtb
-rw-r--r-- 2 ma ma     31349 11月 19 13:43 zImage-4.1.13-g16e5889b9d-r22b-arago4.4-am335x-bone-20151119052816.dtb
-rw-r--r-- 2 ma ma     33030 11月 19 13:43 zImage-4.1.13-g16e5889b9d-r22b-arago4.4-am335x-boneblack-20151119052816.dtb
-rw-r--r-- 2 ma ma   3222104 11月 19 13:43 zImage-4.1.13-g16e5889b9d-r22b-arago4.4-am335x-evm-20151119052816.bin
-rw-r--r-- 2 ma ma     39891 11月 19 13:43 zImage-4.1.13-g16e5889b9d-r22b-arago4.4-am335x-evm-20151119052816.dtb
-rw-r--r-- 2 ma ma     37202 11月 19 13:43 zImage-4.1.13-g16e5889b9d-r22b-arago4.4-am335x-evmsk-20151119052816.dtb
-rw-r--r-- 2 ma ma     31349 11月 19 14:05 zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-bone-20151119055606.dtb
-rw-r--r-- 2 ma ma     33030 11月 19 14:05 zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-boneblack-20151119055606.dtb
-rw-r--r-- 2 ma ma   4082272 11月 19 14:05 zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evm-20151119055606.bin
-rw-r--r-- 2 ma ma     39891 11月 19 14:05 zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evm-20151119055606.dtb
-rw-r--r-- 2 ma ma     37202 11月 19 14:05 zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evmsk-20151119055606.dtb
-rw-r--r-- 2 ma ma   4083824 11月 18 18:06 zImage-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151118054338.systest.bin
-rw-r--r-- 2 ma ma   4082600 11月 19 13:36 zImage-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151119052816.systest.bin
-rw-r--r-- 2 ma ma   4083504 11月 19 14:02 zImage-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151119055606.systest.bin
lrwxrwxrwx 1 ma ma        75 11月 19 14:05 zImage-am335x-boneblack.dtb -> zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-boneblack-20151119055606.dtb
lrwxrwxrwx 1 ma ma        70 11月 19 14:05 zImage-am335x-bone.dtb -> zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-bone-20151119055606.dtb
lrwxrwxrwx 1 ma ma        69 11月 19 14:05 zImage-am335x-evm.bin -> zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evm-20151119055606.bin
lrwxrwxrwx 1 ma ma        69 11月 19 14:05 zImage-am335x-evm.dtb -> zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evm-20151119055606.dtb
lrwxrwxrwx 1 ma ma        71 11月 19 14:05 zImage-am335x-evmsk.dtb -> zImage-4.1.13-g16e5889b9d-r22b-arago4.7-am335x-evmsk-20151119055606.dtb
lrwxrwxrwx 1 ma ma        75 11月 19 14:05 zImage-am335x-evm.systest.bin -> zImage-4.1.13-g16e5889b9d-r22b-arago4-am335x-evm-20151119055606.systest.bin
```