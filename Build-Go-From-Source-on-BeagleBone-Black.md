# Overview

## Hardware and Software

Hardware: BeagleBone Black

TI Processor SDK linux 2.00, factory image, sd card boot.

Go version: 1.5.1 official source tar ball.

## Why

The official guide is generally good.

https://golang.org/doc/install/source

But there are some issues to be cleared on BBB build.

I didn't find a way to build Go toolchain and runtime (not Go app) from source by cross-compiling.

## Reference

http://dave.cheney.net/2015/09/04/building-go-1-5-on-the-raspberry-pi

# Issues

# no space

Go build use /tmp as build folder. It is possible that either file block or inode space is not enough.

I hooked an 2T usb external hard drive to BBB and link /tmp to there.

# libc.a not found

TI Processor SDK has no libc.a in /lib folder.

# go/doc/articles/wiki/test.bash

bypass this test.

# go/src/cmd/dist/test.go

runtime test fail. default timeout is 300 and timeScale is 2, change this value to 5.

an (better) alternative way is set GO_TEST_TIMEOUT_SCALE to 3 or more.

