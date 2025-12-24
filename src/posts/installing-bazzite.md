---
title: "Installing Bazzite"
date: 2025-12-25T00:30
tags:
  - posts
  - bazzite
  - linux
---

I wanted to install Bazzite on my bro's old PC,
so that he can get some faster speed when playing DotA2
-- the PC is from 2014,
with a 960 GTX,
8 GB of RAM 
and a lot of dust collected over the years,
including the OG Win 10 Installation.
Yes, this one won't make it to Win 11.

## Flashing the ISO

After a lot of fighting (`unetbootin`, `rufus`, `etcher`, `mediawriter` all failing),
and a botched plain-old `dd` install also not working,
I landed on `ventoy`,
which --at least-- allowed me to boot the damn thing.

## Booting

After a few critical minutes and a lot of praying (it's Christmas today!),
Ventoy loaded the ISO,
I selected *normal boot*,
which in turn briefly flashed the Bazzite logo on the screen and then went dark.

GPT says it's the Nvidia drivers (makes sense, because of the age),
and recommended me to bypass via setting `nomodeset` in the grub settings (press 'e' in the boot menu).
This did bypass the error,
but on the 2nd try I got a `missing /dev/boot and /dev/disk/by-label/titanboa_boot`. Great.

GPT recommended to check for the correct disk
`ls /dev/sd* /dev/nvme* 2>/dev/null`,
then create the mountpoints

```sh
mkdir -p /dev/boot
mkdir -p /mnt/sysimage/boot
mkdir -p /dev/disk/by-label
```

and then mount (`mount /dev/sda1 /dev/boot`),
and link (`ln -s /dev/sda1 /dev/disk/by-label/titanboa_boot`) to the expected mount points.
Apparently `ventoy` boots by *loopback*,
whereas *Bazzite* (of course!)
is incompatible with this and needs hard-coded labels.

Either way,
I exited the shell environment,
pressed C-A-Del to drop back into the ventoy menu,
and then resumed the installation from there.

Note: Not sure if the manual steps I did above actually got saved and did anything, lol.

Either way,
this time I chose *grub2 mode* (the option besides *normal mode*),
and it booted!

## Installation

Finally,
after even more praying,
I was able to locate the installer,
and do the install.
It stuck quite a long time on *deployment starting* (nvidia),
but it finished still in 5-10 minutes.
Not sure,
because i read a chapter in the meantime.

Finally,
last step,
I needed to set the Secure Boot password (no idea what that does),
but Bazzite offers a informative entry in their documentation, 
which even is linked via QR from the install script!

## Finishing touches

I prayed,
it booted,
and now I want to upgrade the system and install Steam.
Really curious how this turns out performance-wise for DotA2.

Last words: Still easier to install than [[windows|Windows 11]]

