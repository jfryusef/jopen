+++
title = "making a crappy theft-detector via an old motherbord"
date = "2026-12-18T18:00:00+03:30"
dateFormat = "06-01-02" # per-post date formatting‍
cover = "cover.jpg"
tags = ["failure", "hardware", "linux", "motherboard"]
description = "the most sophisticated theft-detector ever using a 2004 msi motherboard"
showFullContent = false
readingTime = true
hideComments = false
draft = true
+++

someone gave me a msi 845pe for free to do whatever i want with it, i decided to install a lightweight linux, plug a web-cam and make it a theft-detector, so when something suddenly moves, a telegram-bot would send me a warning-message.

it had a intel-celeron 2.40ghz/128/400 cpu that i renewed its thermal paste with arctic-mx4 alogside its chipset.

![intel cpu](cpu.jpg)
it also had a 512mb kingston ddr1 inside one of its two 1gb-max ram slots. enough for my lightweight task and os.

![kingston ram](ram.jpg)

i bought a power-cord for 2$ to plug its 300w power-supply to wall, then connected its main-20pin and cpu-4pin to the motherboard.

![20 pin](20pin.jpg)

![4 pin](4pin.jpg)

now i can turn it on via short-circuting pwsw in jfp1 using a screw-driver

![pwsw](pwsw.jpg)

i made sure it boots even without an os using a vga cable + vga to hdmi adadptor

![vga2hdmi](vga2hdmi.jpg)

then checked if the motherborad support booting from usb in bios

![usboot](usboot.png)

i thought id did, but it didnt. only floppy disk

so i bought a used 40gb ide-hdd for 2$ to directly put linux on it

![hdd](hdd.jpg)

to do that, bought an usb-to-ide cable for 10$ to connect the hdd to laptop.
also, put it on master-mode

![jumper-guide](jumper-guide.jpg)

![jumper-master](jumper-master.jpg)

![ide2usb](ide2usb.jpg)

then downloaded antiX-26-Core 32bit and tried to install it permanently onto the hdd. how? first by temporarily live- booting the antiX ISO on my laptop using a 8gb usb-drive:

first, on my laptop, i unmounted the USB partitions.
then wrote the iso on the usb:

```bash
sudo dd if=~/antiX-26_386-core.iso of=/dev/sda bs=4M status=progress conv=fsync
```

then i live-booted the antix linux on my laptop using the 8gb usb-drive

![liveboot](liveboot.jpg)

then i tried to manage the partitioning via `cfdisk` tui. but i got this error:

```bash
/dev/sdb: fsync device failed: Input/output error
```

![alt text](error.jpg)

probably because of a broken hdd or broken ide2usb adapter. but both of these things are very hard to find. so the project is officially dead.