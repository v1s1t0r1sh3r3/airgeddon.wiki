It's crucial to work with a Wi-Fi adapter/card that has a reliable chipset. Certain operations are limited because not all chipsets can perform the same functions, especially specialized tasks like packet injection, [VIF] capability and support for uncommon operational modes outside typical usage. Therefore, before purchasing a Wi-Fi adapter, we highly recommend reading this section, as we will suggest the best chipsets, based on the community members' experience, capable of performing all necessary tasks for Wi-Fi hacking/pentesting activities.

In the whitelist, you'll find the most recommended options, including direct purchase links to simplify your search. Keep in mind that Aliexpress links may not lead to original adapters, but they will always have the specified chipset.

_Rating legend_: --- Best --- :heart_eyes: :smile: :relaxed: :neutral_face: :disappointed: --- Worst ---

> ⚠️ **Note:** It is important to note that, due to an existing bug in the Linux kernel and until further notice, kernel version 6.1 must be used for the proper functioning of the VIF capability. Any later kernel version will cause this to malfunction, as explained [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20&%20Troubleshooting#why-my-vif-capable-wireless-adapter-is-not-deauthing-correctly-only-during-evil-twin-attacks). This is affecting to all chipsets including the whitelisted.

## Whitelist

__Ordered by users' rating, some known compatible and fully working VIF capable chipsets/cards (Whitelist, recommended)__:

Users' rating | Gen | Chipset | Adapter/s using it | Band/s | Type | Link/s to Buy | Additional comments
:-------------|:----|:--------|:----------------|:------:|:---------:|:-----------:|:-------------------
:heart_eyes: | Wifi6e | Mediatek MT7921AUN | Alfa AWUS036AXML | 2.4Ghz / 5Ghz / 6Ghz | USB | [Amazon](https://link.amazon/B0hcrCbpN) / [Aliexpress](https://s.click.aliexpress.com/e/_c3Taih5l) | Includes Bluetooth chipset. Not working on Parrot OS <=5 (vm or native) |
:heart_eyes: | Wifi6e | Mediatek MT7921AUN | Alfa AWUS036AXM | 2.4Ghz / 5Ghz / 6Ghz | USB | [Amazon](https://amzn.to/3O6J4dl) | Includes Bluetooth chipset. Not working on Parrot OS <=5 (vm or native) |
:heart_eyes: | Wifi6e | Mediatek MT7921U | Fenvi AX1800 | 2.4Ghz / 5Ghz / 6Ghz | USB | [Amazon](https://amzn.to/45vBZbO) / [Aliexpress](https://s.click.aliexpress.com/e/_c4ND0r4D) | Although both the box and the adapter say "dual band," it does support 6Ghz. This has been verified |
:heart_eyes: | Wifi5 | MediaTek MT7612U | Alfa AWUS036ACM | 2.4Ghz / 5Ghz | USB | [Amazon](https://link.amazon/B0e07cLPl) / [Aliexpress](https://s.click.aliexpress.com/e/_oBv9xhp) | Not recommended for Virtual Machines if your host is Windows, only Native Linux or Linux VM at Linux host. Recommended kernel >= 5.3 . For Rpi 2/3 run this command to get it working ```echo "options mt76_usb disable_usb_sg=1" > /etc/modprobe.d/mt76_usb.conf``` |
:heart_eyes: | Wifi4 | Ralink RT5572 | Panda PAU07 / Panda PAU09 | 2.4Ghz / 5Ghz| USB | [Amazon](https://link.amazon/B0domv2sh) / [Aliexpress](https://s.click.aliexpress.com/e/_c3orULgZ) | |
:smile: | Wifi4 | Atheros AR9271 | Alfa AWUS036NHA / TP-Link TL-WN722N v1 | 2.4Ghz | USB | [Amazon](https://link.amazon/B0gUx7lU0) [Aliexpress](https://s.click.aliexpress.com/e/_c3HtPCbj) | |
:smile: | Wifi4 | Ralink RT5370 | Panda PAU04 | 2.4Ghz | USB | [Amazon](https://link.amazon/B0i4YMXvW) / [Aliexpress](https://s.click.aliexpress.com/e/_c3tg68zP) | |
:smile: | Wifi4 | Ralink RT5372 | D-Link DWA-137 / Panda PAU06 | 2.4Ghz | USB | [Amazon](https://amzn.to/3HYJBF0) | |
:relaxed: | Wifi5 | MediaTek MT7610U | Alfa AWUS036ACHM / TP-Link Archer T2UH | 2.4Ghz / 5Ghz | USB | [Amazon](https://amzn.to/44tBPic) / [Aliexpress](https://s.click.aliexpress.com/e/_o2eL9y3) | |
:relaxed: | Wifi4 | Ralink RT3572 | Alfa AWUS052NHS / Linksys AE1000 | 2.4Ghz / 5Ghz | USB | [Amazon](https://link.amazon/B03m5L56R) / [Aliexpress](https://s.click.aliexpress.com/e/_okmEwKT) | |
:relaxed: | Wifi4 | Ralink RT3070 | TP-Link TL-WN7200ND / Alfa AWUS036NH | 2.4Ghz | USB | [Amazon](https://amzn.to/3pyO9ii) / [Aliexpress](https://s.click.aliexpress.com/e/_c39VIszP) | |
:neutral_face: | Wifi4 | Ralink RT2770 | Alfa AWUS051NH | 2.4Ghz / 5Ghz | USB | [Amazon](https://amzn.to/3tBq5JA) | |
:neutral_face: | Wifi5 | Intel L716NA02 | Intel Wireless-AC 9560 card | 2.4Ghz / 5Ghz | PCIe | [Amazon](https://amzn.to/3iBPb62) / [Aliexpress](https://s.click.aliexpress.com/e/_c4WZKtUL) | |
:neutral_face: | Wifi4 | Realtek RTL8723BE | Realtek RTL8723BE card | 2.4Ghz | PCIe | [Amazon](https://link.amazon/B06pvZppg) / [Aliexpress](https://s.click.aliexpress.com/e/_c4ktpOgr) | |

Of course, there are more compatible and fully working chipsets, these are only some examples. Moreover, there are more cards, adapters and devices using the chipsets listed here as well. We list only some examples of cards to buy which are using fully working [VIF] (Virtual Interface Functionality) capable chipsets.

## Greylist

__Ordered alphabetically, VIF capable chipsets but they are giving some problems and depending on driver and kernel can work. They require patched drivers (Greylist, not recommended)__:

 - Atheros AR9170 <- _present in TP-Link TL-WN822N v1 (2.4Ghz - USB)_
 - Intel AX201 <- _present integrated in many laptops (2.4Ghz / 5Ghz - PCIe)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c4D2pX4F)
 - MediaTek MT7922 <- present in internal Wi-Fi modules (2.4Ghz / 5Ghz / 6Ghz - USB) - [Amazon](https://amzn.to/4jeJhrV) / [Aliexpress](https://s.click.aliexpress.com/e/_c4cSlWiz)
 - Realtek RTL8187 <- _present in Alfa AWUS036H / Alfa AWUS036EW (2.4Ghz - USB)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c3o7cWFV)
 - Realtek RTL8188FU/FV/FTV <- _present in some unbranded cheap chinese dongles (2.4Ghz - USB)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c4X0EiWR)
 - Realtek RTL8188GU <- _present in some unbranded cheap chinese dongles (2.4Ghz - USB)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c3Yyz9Jt)
 - Realtek RTL8188RU <- _present in Alfa AWUS036NHR (2.4Ghz - USB)_ - [Amazon](https://amzn.to/4acLjDY)
 - Realtek RTL8811AU/CU <- _present in Alfa AWUS036ACS (2.4Ghz / 5Ghz - USB)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c3DkqNrn)
 - Realtek RTL8812AU <- _present in Alfa AWUS036ACH / Comfast CF-912AC (2.4Ghz / 5Ghz - USB)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c2Jvjy2j)
 - Realtek RTL8821CE <- _present in Realtek RTL8821CE card (2.4Ghz / 5Ghz - PCIe)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c4NlGTaR)
 - Realtek RTL8822CE <- _present in Realtek RTL8822CE card (2.4Ghz / 5Ghz - PCIe)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c3gAaVtV)
 - Realtek RTL8851BU <- _present in Edup AX900 (2.4Ghz / 5Ghz - USB)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c3z7EthT)
 - Realtek RTL8852BE <- _present integrated in some laptops (2.4Ghz / 5Ghz - PCIe)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c4aYPeLx)
 - Realtek RTL8912AU <- _present in Fenvi BE6500M (2.4Ghz / 5Ghz / 6Ghz - USB)_ - [Aliexpress](https://s.click.aliexpress.com/e/_c4S2INkF)

Some drivers repositories for the greylisted cards/adapters are (_use at your own risk, we still recommend to get an adapter from the whitelist instead_):

* https://github.com/lwfinger/rtw88
* https://github.com/lwfinger/rtl8xxxu
* https://github.com/RinCat/RTL88x2BU-Linux-Driver
* https://github.com/aircrack-ng/rtl8188eus
* https://github.com/kimocoder/realtek_rtwifi
* https://github.com/lwfinger/rtw89
* https://github.com/morrownr/rtw89

## Blacklist

__Ordered alphabetically, chipsets with known problems or non-VIF capable chipsets/cards (Blacklist, not recommended at all)__:

 - Intel Centrino Advanced-N 6205 <- _present integrated in many laptops (2.4Ghz / 5Ghz - PCIe)_
 - MediaTek MT7601U <- _present in some unbranded cheap chinese dongles (2.4Ghz - USB)_
 - MediaTek MT7921 <- _present integrated in many laptops (2.4Ghz / 5Ghz - PCIe)_
 - Realtek RTL8188EU/S <- _present in Alfa AWUS036NHV / TP-Link TL-WN722N v2/v3 (2.4Ghz - USB)_
 - Realtek RTL8812BU <- _present in Alfa AWUS036ACU / Comfast CF-913AC (2.4Ghz / 5Ghz - USB)_
 - Realtek RTL8814AU <- _present in Alfa AWUS1900 / TP-LINK Archer T9UH (2.4Ghz / 5Ghz - USB)_

These chipsets/adapters are not supporting [VIF] capability. Some of them are also causing problems when working with `airmon-ng`. As a consequence there are problems when working with `airgeddon` too. There are some reasons: hardware limitation ([VIF] capability), `airmon-ng` compatibility and available drivers. There are some existing closed issues discussing different problems while using them. We recommend to don't use these adapters. Avoid blacklisted chipsets!

[VIF]: https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20&%20Troubleshooting#what-is-vif