+++
title = "How Not to Build a Security Camera"
date = "2026-12-23T18:00:00+03:30"
dateFormat = "06-01-02" # per-post date formatting‍
cover = "cover.jpg"
tags = ["failure", "hardware", "linux"]
description = "trying to build a crappy motion detector from an old early-2000s MSI motherboard"
showFullContent = false
readingTime = true
hideComments = false
draft = false
+++

Someone gave me an MSI 845PE Neo (MS-6580) motherboard for free to do whatever i wanted with it. I decided to install a lightweight Linux distro, plug a webcam and make it a theft-detector. So whenever it detected motion when I'm not home, a Telegram bot would send me an alert.

It had an Intel Celeron 2.40 GHz (128 KB L2 cache, 400 MHz FSB) CPU whose thermal paste i replaced with ARCTIC MX-4 alongside its chipset. It also had a 512 MB Kingston DDR RAM module in one of its two DIMM slots, Each supporting up to 1 GB, Hopefully enough for my intended workload and OS.

## resurrecting the hardware

I connected its 20-pin ATX power connector and 4-pin CPU (ATX12V) power connector to the motherboard. Then I plugged its 300 W PSU into a wall outlet using the power cord I bought for $2.

Now I can turn it on by *momentarily* shorting the power switch pins in JFP1 using a screwdriver. Because briefly bridging them simulates pressing the computer case's power button:

![Power switch pins on the JFP1 front-panel header](pwsw.jpg)

I confirmed that it could POST even without an OS, using a VGA cable and a VGA-to-HDMI adadptor connected to the GeForce4 MX440-T8X (MS-8895):

![MS-8895 dedicated graphics card](gpu.jpg)

Then I checked if the motherboard supported booting from USB in the BIOS settings. I thought it did, [(according to the manual, documenting USB HDD boot option)](https://manualzz.com/doc/1892279/msi-845pe-neo-ms-6580-motherboard-user-manual), but it didn't:

![Available boot device options in the motherboard BIOS](usboot.png)

I couldn't get the motherboard to boot from my USB flash drive, Only USB FDD as you can see.

So I bought a used 40 GB IDE hard drive for $2 to install Linux directly ontp it:

![40 GB IDE hard drive](hdd.jpg)

To do that, I bought a USB-to-IDE adapter for $10 to connect the HDD to my laptop. I also set its jumper to master mode according to the jumper configuration diagram.

![IDE hard drive jumper configured in master mode](jumper.jpg)

Here is the full picture:

![IDE HDD connected to my laptop through a USB adapter](ide2usb.jpg)

## trying to install linux

I downloaded **the 32-bit edition** of antiX 26 Core and tried to install it onto the HDD. Here is how:

First, on my laptop, I unmounted the mounted partitions on my 8 GB USB drive.

Then I wrote the ISO image to the USB drive:

> Instead of `/dev/sda`, correct device can be identified using `lsblk`.

```bash
sudo dd if=~/antiX-26_386-core.iso of=/dev/sda bs=4M status=progress conv=fsync
```

> `conv=fsync` ensures synchronization of the output before `dd` finishes

And then I booted into the antiX live enviroment on my laptop using the USB drive:

![antiX 26 Core running in a live session](liveboot.jpg)

## the inevitable failure

When I tried to patition the HDD using the `cfdisk` TUI, I got this error:

```text
/dev/sdb: fsync device failed: Input/output error
```

![cfdisk displaying an input/output error on the IDE hard drive](error.jpg)

Possibly due to a faulty HDD or USB-to-IDE adapter. but both of these components are very hard to find locally.

So **the project is officially dead.**

> Feel free to share similar projects =)