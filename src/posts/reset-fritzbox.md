---
title: "Reset your Fritzbox without telephone"
date: 2025-11-28T18:03
tags:
  - posts
  - fritzbox
---

I got fiber (yay),
reset my router,
and locked my self out of everything by having a typo in the network password.

With no way to access fritz.box,
and no way to even access the internet (god save smartphones!),
I tried to reset the fritzbox somehow.

However,
for "security" (fuck off, seriously),
modern Fritzboxes don't have a reset button.

Instead, 
you are somehow required to plug in a phone (fuck off, x2).
Who even has a phone at home anymore?
What is next? Printing something?

Either way,
I was able to connect a LAN cable (to add insult to injury, I first had to find an adapter to plug it into my super-thin(TM) latop)
and on the 2nd try (!),
my Linux somehow was able to connect,
which in turn rendered fritz.box usable again.

TLDR: Buying a cheap router? Saved 40 bucks. Not having a hardware reset key? Priceless.

(AI recommends to `sudo ip addr add 169.254.1.10/16 dev eth0 (adjust interface name)` the plugged in router for an emergency IP)

---

As I had to reset everything,
I also needed to set up my [[dns-choice|DNS choices]] again. 
Fun.

To keep a positive spirit;
yes, the [Telekom Glasfaser Modem 2b](https://www.idealo.de/preisvergleich/OffersOfProduct/207282759_-glasfaser-modem-2b-telekom.html) works without problems :)


