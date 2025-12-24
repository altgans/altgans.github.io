---
title: "Black Friday 2025"
date: 2025-11-22T13:58
tags:
  - posts
  - black friday
  - tech
---

This Black Friday (TM),
I want to buy 

- an OLED TV
- a sound bar
- a lowboard for the TV
- a Fiber Internet ONT (Glasfaser Modem)
- maybe a Raspberry Pi, to set up as DNS sink for the Smart TV
- maybe a portable bluetooth speaker (don't think I need it)
- a shaver

## OLED TV DONE

Requirements 

- below 900 €
- 52 or 55 Inch
- OLED (obviously)
- supports Moonshine (Game streaming) and MiraCast
- can be jail-broken, or at least has a dev mode where I can install apps
	- some way to ad-block

I have good experience with LG OLED TVs.
Besides that,
Panasonic and Metz may also be good options.

It has been reported that [GNOME/gnome-network-displays](https://gitlab.gnome.org/GNOME/gnome-network-displays) could be used to stream Linux to an LG TV.


Things to look for
 
- screen brightness
- eARC HDMI
- LG series names
	- at least B5 (mainstream) if not C5 (brightest)
	- ends in LA = Europe 


It seems LG WebOS is very popular.
[GitHub - webosbrew/dev-manager-desktop: Device/DevMode Manager for webOS TV](https://github.com/webosbrew/dev-manager-desktop?tab=readme-ov-file), [GitHub - webos-tools/cli: command-line interface (CLI) for webOS](https://github.com/webos-tools/cli), [GitHub - mariotaku/moonlight-tv: Lightweight NVIDIA GameStream Client, for LG webOS TV and embedded devices like Raspberry Pi](https://github.com/mariotaku/moonlight-tv?tab=readme-ov-file)

Options:

- LG OLED55B59LA (769 €)
    - 2025-11-29 00:39: bought this one 

## Soundbar DONE

Requirements 

- preferably compatible with the TV
- great audio for listening to FLACs (audiophile setup)
- below 200€
- preferably no internet/wifi
- HDMI input
- bluetooth connectivity
- no app (!)

Need to find a way to [[buying-a-soundbar|soundproof]] it, 
so that the neighbours don't complain.

Options:

- LG DS60T (150 €)
    - bought it

## Lowboard for the TV / Fernsehbank DONE

Requirements 

- 200 € max
- white, wood, or grey
- not wall mounted
- measures
	- 200 cm width
	- 23 cm depth 
	    - 35 cm should be good
	    - 45 cm is critical
	- electricity outlets start at 25 cm height

Based on my room design I should get [BESTÅ TV-Bank mit Türen, weiß/Lappviken dunkelgrau, 180x42x38 cm](https://www.ikea.com/de/de/p/besta-tv-bank-mit-tueren-weiss-lappviken-dunkelgrau-s39575025/#content) (170 €).

Chose [INOSIGN Lowboard LOWBOARD VERA, korpus weiss matt/front grau hochglanz, ohne Beleuchtung, 180 x 33 x 30](https://www.otto.de/p/inosign-lowboard-lowboard-vera-wahlweise-mit-oder-ohne-beleuchtung-modernes-griffloses-tv-board-180-cm-tv-schrank-stehend-und-haengend-690691598/#?variationId=1478875297) (99 €). 
I think it's a really good deal,
right colors for my living room (white, grey, wood),
and small but big enough to stand an OLED tv :)

## Shoebox / Schuhschrank / Schuhkipper DONE

Requirements

- measures
    - 26 cm depth max
    - 74 cm width max
    - height doesn't matter
        - E: I want ~110 cm, so that I can put a bowl for keys there

Options:

- Ikea BISSA is slightly too big; 28 cm depth [BISSA Schuhschrank 3 Fächer, weiß, 49x28x135 cm](https://www.ikea.com/de/de/p/bissa-schuhschrank-3-faecher-weiss-10530259/) (40 €).
- Same with STÄLL, which is 96 cm wide.
- Could do [TRONES Aufbewahrung, weiß, 52x18x39 cm](https://www.ikea.com/de/de/p/trones-aufbewahrung-weiss-00397307/) (35 €), 
but seems cheap (plastic).

Chose [VASAGLE Schuhschrank Schuhregal 102 x 60 x 24 cm](https://www.otto.de/p/vasagle-schuhschrank-schuhregal-mit-2-oder-3-klappen-und-zusaetzlichen-faechern-hoehe-102-139-cm-S0C080BK/#) (59 €) -- decided on 102 cm,
 as this seems like a cozy height to just place some stuff when leaving the house.
I don't think it's the greatest deal in the world,
but still good enough.

## Cupboard for the living room / Wohnzimmerschrank

Requirements

- 72 x 60 x 200 cm
    - best to have a depth of 55 cm max
    - i'd prefer something square
- white / grey / wood

Options

- [VISTHUS Kleiderschrank, grau/weiß, 63x59x216 cm - IKEA Deutschland](https://www.ikea.com/de/de/p/visthus-kleiderschrank-grau-weiss-70493447/) (200 €)
- [PLATSA Schrank mit 2 Türen, weiß STRAUMEN Spiegelglas/FONNES weiß, 60x57x251 cm - IKEA Deutschland](https://www.ikea.com/de/de/p/platsa-schrank-mit-2-tueren-weiss-straumen-spiegelglas-fonnes-weiss-s19430811/) (270 €)

## Fiber ONT / Glasfaser Modem DONE

Requirements

- not sure what I need
- compatible with my Fritzbox (FRITZ!Box 7530 AX)

I guess I'll ask the technicians

Options
- [Ropere - Planet GPON GEPON ONU 2.5G 1x 1Gb RJ45 | for your DIY projects](https://www.ropere.com/en/p/planet-gpon-gepon-onu-25g-1x-1gb-rj45)
- [Planet GPN-100 GPON SFU ONT Konverter](https://shop.fiber24.net/FOCO-PL-GPN-100/en)

Decided on the Telekom Glasfaser-Modem 2b,
which costs ~40 € and seems to serve the purpose.
1und1 uses the Telekom Fiber network.

[[reset-fritzbox]]

## Shaver

Requirements

- below 150 € (preferably below 100 €)
- a set that allows to smoothly shave the face, beard and body
    - I'd like some trimmer for nose-hair
   
## Raspberry Pi for Pihole/DNS blocking DONE

Requirements

- low-power consumption
- Ethernet preferred

Other considerations

- [GitHub - azlux/log2ram: ramlog like for systemd (Put log into a ram folder)](https://github.com/azlux/log2ram)
- [unbound - Pi-hole documentation](https://docs.pi-hole.net/guides/dns/unbound/)

E: Found my old Raspberry + DAC. 
Will use that. 
Need a SD card first, though..
## Ambilight for OLED TV

Saw this at a friend's, and it was pretty damn awesome.

Requirements

- should be compatible with the OLED I pick
- HDMI passthrough?


## Kopfhörer DONE

Anker Soundcore Q30 for M. (62 €)

## Mirror / Spiegel

Requirements

- A mirror I can glue to the inside of my wardrobe
- "bruchsicher", protected against breaking/splintering
- sub 100 €
- height > 120 cm
- width 35 - 40 cm

[Kristall-Form Klebespiegel Touch 39 cm x 140 cm inkl. Klebeband kaufen bei OBI](https://www.obi.de/p/1974187/kristall-form-klebespiegel-touch-39-cm-x-140-cm-inkl-klebeband#bvReviews) (33 + 10 €)

## Dunstabzugshaube Küche

Requirements

- 59-60 cm breit
- unterbau

## Bluetooth Radio Küche

Requirements

- Bluetooth/Internet-Radio
    - DAB+
- low energy cost
- connect to internet radios?
- up to 50 €

TIL

- IR stands for Internet-Radio
- Unterbauradios strahlen oft nur nach unten ab!

Options :: [Radio Test: Guter Empfang und Klang für drinnen und draußen](https://www.testberichte.de/f/1/2684/4227.76902.495860.495863.495868/1.html?map=90.0); [Das beste DAB+ Radio | Test 11/2025 | F.A.Z. Kaufkompass](https://www.faz.net/kaufkompass/test/das-beste-digitalradio/#box-66)

- Blaupunkt PRB 100 UKW-Steckdosenradio
	- Blaupunkt PDB 200 (90 €)
- Kenwood CR-ST80DAB (80 €)
- Albrecht DR 50 B (60 €)
- Technisat  DIGITRADIO FLEX 2 (70 €)
- Medion P66750 Küchenradio (33 €)
- PEAQ PDR170BT-W-1  (60 €)
    - Saturn Eigenmarke?

2025-11-29 02:06 :: Chose Kenwood CR-ST80DAB-B over PEAQ PDR170BT-W-1.

## Future: Bluettoth-Receiver for Parents

This device allows to stream bluetooth and radio to an analog receiver,
i.e. my parents old hifi-boxes

Options
- Albrecht DR 50 B
