---
title: "Pihole DNS sink"
date: 2025-11-28T18:28
tags:
  - posts
  - pihole
  - privacy
  - dns
---

## Setup Raspberry
I chose Raspberry Pi OS (which is based on Debian Trixie),
as this just made sense to me to use the dedicated OS for the hardware I am about to use.

There is a dedicated tool (`rpi-imager`) which didn't work for me,
and neither did `etcher` or `usbimager`.
But luckily,
I was able to leverage the Linux CLI:

```bash
lsblk -f
sudo xzcat ~/Downloads/2025-10-28-raspberry-pi-os-bookworm-arm64.img.xz | sudo dd of=/dev/sdb bs=4M conv=fsync status=progress
sync
sudo eject /dev/sdb

```

Plug in the Pi + keyboard + monitor.
Struggle to set the keyboard layout via `sudo raspi-config`.
Also enable SSH.

Check my PI model via `raspi-config` (top left).
Find out the hard way that my Pi 3 Model B Rev 1.2 has a damaged WLAN adapter.
Find an ultra-long LAN cable.

Show my IP with `ifconfig` (or `ip addr show`).
SSH into the PI!
(Could also discover the IP with `sudo arp-scan --localnet` or `nmap -T5 -sn 192.168.178.0/24`).


Update the Pi.
`sudo apt update` and `sudo apt full-upgrade`.

## Install log2ram

Install [azlux/log2ram](https://github.com/azlux/log2ram) and reboot.
This makes my SD card suffer less by writing to RAM instead to disk.

```bash
echo "deb [signed-by=/usr/share/keyrings/azlux-archive-keyring.gpg] http://packages.azlux.fr/debian/ $(bash -c '. /etc/os-release; echo ${VERSION_CODENAME}') main" | sudo tee /etc/apt/sources.list.d/azlux.list
sudo wget -O /usr/share/keyrings/azlux-archive-keyring.gpg  https://azlux.fr/repo.gpg
sudo apt update
sudo apt install log2ram
sudo reboot
```

Check status `systemctl status log2ram`.
Or `df -hT | grep log2ram | awk '{print " Name: " $1 "\nMount: " $7 "\n Type: " $2 "\nUsage: " $6 "\n Size: " $3 "\n Used: " $4 "\n Free: " $5}'`.
Or `mount | grep log2ram | awk -F'[ ()]+' '{print "   Name: " $1 "\n  Mount: " $3 "\n   Type: " $5 "\nOptions: " $6}'`.


## Install Pihole

Set Raspberry to use a more compatible term-value (`export TERM=xterm-256color`),
then run the install scripts.

Set static IP via `sudo nmtui`,
and then 

```ip
Addresses:          192.168.178.10/24
Gateway:            192.168.178.1
DNS servers:        127.0.0.1          (important for Pi-hole!)
                    9.9.9.9            (optional fallback)
Search domains:     (leave empty or your domain)
```

These are the pihole settings.

IPv4: 192.168.178.27
IPv6: fd20:7d3e:8f43:0:a98:a549:67b9:ae2
pw: lRX3n2mz


Added my local user to Pihole group: `sudo usermod -aG pihole $USER`.

Added the url to `/etc/hosts` : `192.168.178.27          raspberrypi`. This allows me to access the admin dashboard via *http://raspberrypi/admin/*.


## Change fritz.box to use pihole as DNS server

Fritzbox 7530, fritz OS 8.20

Network > Advanced Network Settings

- DNS Rebind Protection : 192.168.178.27/24
- IPv4 > DHCP > Local DNS server : 192.168.178.27/24
- IPv6 
    - from : fd20:7d3e:8f43::b2f2:8ff:fe0b:e3db
    - to : 
- Account Information > DNS Server to only include the pihole IPs
- disabled 'fallback to public DNS servers if connection is interrupteed' (!! need to monitor that this doesn't cause problems)
- also added a real-time rule for DNS for raspberrypi under Internet > Filter

E: better described at [Fritz!Box (EN) - Pi-hole documentation](https://docs.pi-hole.net/routers/fritzbox/#hostnames-instead-of-ip-addresses-in-pi-holes-web-interface-conditional-forwarding); DHCP DNS only gets populated when receiving a new IP

## Installed unbound DNS

[unbound - Pi-hole documentation](https://docs.pi-hole.net/guides/dns/unbound/)
```bash
sudo apt install unbound
sudo vi /etc/unbound/unbound.conf.d/pi-hole.conf # add the config from the repo
sudo service unbound restart
dig pi-hole.net @127.0.0.1 -p 5335 # test

# disable resolveconf
systemctl is-active unbound-resolvconf.service
sudo systemctl disable --now unbound-resolvconf.service
sudo sed -Ei 's/^unbound_conf=/#unbound_conf=/' /etc/resolvconf.conf
sudo rm /etc/unbound/unbound.conf.d/resolvconf_resolvers.conf
sudo service unbound restart
```

## Update host lists regularly

The hosts file updates regularly by itself?
