This section is to help clarify some common doubts and problems (Frequently Asked Questions) along with some common troubleshooting steps. Remember that you can also join our **Discord server** by clicking on the public invitation link [here](https://discord.gg/sQ9dgt9) to find and receive more help not answered here.

____

## Common problems and doubts

#### I am missing some dependencies. What can I do?

You should try installing it. How? It depends on your Linux distribution.

For example, let's suppose that you saw during dependencies check this message:

`kea-dhcp4 .... Error (Possible package name: kea-dhcp4-server / kea)`

It means you are missing the command/binary `kea-dhcp4` and `airgeddon` suggested the package you need to install could be named `kea-dhcp4-server`, or `kea`. The name of the package depends on your Linux distribution. Remember that `airgeddon` is compatible with many of them. See the list of supported and tested Linux distributions [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Compatibility).  

Now let's suppose that you are running Ubuntu Linux. It is a Debian-based Linux distribution, so you should try installing it using the `apt` command. For Debian based, the correct package name is `kea-dhcp4-server`. So, it's as simple as launching this command to install the dependency: `sudo apt install kea-dhcp4-server`.

In addition, if you are running one of these three Linux distributions: `Kali, Parrot-Security, BlackArch`, `airgeddon` will prompt you to allow it to try installing the missing dependencies automatically. This is done by a plugin included in `airgeddon`. Why only on these three Linux variants? It's because they are the only ones that have all the necessary packages available in their repositories. Is the auto dependency install plugin 100% effective? No, there could be connectivity problems, or repositories could be down. So `airgeddon` can't assure you a 100% installation on the dependencies. Anyway, most of the time, they do get installed automatically.

Here is a repository that will help many people to install missing dependencies manually, and it's _ONLY_ for Debian-based Linux distributions. It contains all the needed `airgeddon` dependencies in a .deb package and some sub-dependencies. They can easily be installed using `sudo dpkg -i <file.deb>` in the right order to avoid dependencies problems: https://github.com/v1s1t0r1sh3r3/airgeddon_deb_packages

____

#### What is VIF?

VIF (Virtual Interface Functionality) is the ability to split one physical card into 2 logical cards. This is used during Evil Twin attacks to keep one acting as an AP and the other performing DoS in monitor mode at the same time. From `airgeddon>=10.42` there is an integrated check for this before launching any Evil Twin attack. 

To check manually if your card is supporting VIF, launch this command `sudo iw list | grep "Supported interface modes" -A 8` (this command is case sensitive and typed wrong will result in the wrong output or none at all) and you should see in the output AP/VLAN (just AP is not enough), otherwise, your card is not supporting the required VIF. There could be some reasons: hardware limitation, airmon-ng compatibility and/or installed driver.

Some Realtek (RTL) chipsets are non-VIF capable and not recommended for wireless hacking. Don't confuse them with Ralink chipsets (RT), these last are usually VIF capable and recommended. Check the list of fully working VIF capable chipsets/cards/adapters [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Cards-and-Chipsets).

If you have more than one wifi card and neither support VIF and or are a blacklisted card or chipset but at least one supports AP mode and both support monitor mode you can try using this [plugin](https://github.com/xpz3/airgeddonplugins/blob/main/multint.sh) to use 2 cards in `airgeddon` instead of one VIF capable card. One for the fake AP and another to perform DoS. Information on using plugins can be found [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Plugins%20System).

____

#### My fake AP is not working on any Evil Twin attack. Why?

You should see on the fake AP hostapd (xterm upper left) window "AP-ENABLED". If you can see "AP-DISABLED", then something went wrong.

Your wifi chipset probably is not compatible or you have one of the "blacklisted" cards with known problems (mainly Realtek RTL chipsets). To perform an Evil Twin attack, VIF (Virtual Interface Functionality) and AP mode features are required on your wifi chipset. Not all wifi chipsets support these modes. You can check what VIF is and how to check if your card is supporting it [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20&%20Troubleshooting#what-is-vif).

If your card is supporting VIF and AP mode and it is still not working for you, maybe it has become buggy and you need to unplug the card and then plug it in again, or maybe you just need to reboot your whole computer. Seems obvious, but sometimes, if your card becomes frozen for some reason, it works.

If your problem occurs only on 5Ghz networks, please refer to another point in this section [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ-&-Troubleshooting#im-having-problems-deauthing-dos-or-creating-an-ap-on-5ghz).

____

#### DoS (Deauth) is not working. What can I do?

First of all, you must be sure about that. Sometimes it is hard to detect that it's not working. The best option is to test DoS on your own network before performing the real assessment. Anyway, Denial Of Service is tricky, it is not an exact science.

If the target network uses WPA3-Personal exclusively (SAE), deauthentication and disassociation attacks will not work because WPA3 requires 802.11w protection (Protected Management Frames - PMF, also called Management Frame Protection - MFP). Although 802.11w protection can also be used with WPA2, it is less commonly enabled there and has traditionally been found mainly in enterprise environments, as compatible equipment has historically been more expensive.

If the target network is a transitional WPA3/WPA2 (mixed mode) network, deauthentication attacks will affect WPA2 clients as usual and may also affect some WPA3 clients if they are not using MFP, as explained in the paragraph above. Nevertheless, there could be legacy WPA3 clients that are not compatible with MFP and could therefore be affected. Extended info about MFP can be found [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ-&-Troubleshooting#what-is-mfp).

Regarding WPA/WPA2, not all attacks work against every APs and its clients. Sometimes, clients are taken down only partially, while others remain unaffected even on the same Access Point. It depends on many factors and variables: Chipset used to perform the attack, type of client (Android, computer, Apple device, etc), Access Point, distance and signal to the target, etc. The signal strength is of greater significance, which must be powerful enough. If you think it is not working, you should try a different DoS attack: mdk4, aireplay, or even mdk3 which can be set instead of mdk4 modifying the configuration options. More info about the available options can be found [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Options).

If your DoS is not effective only during Evil Twin attacks and using one wifi adapter, this probably is because your wifi chipset does not support VIF (Virtual Interface Functionality). This can also happen if you have a "blacklisted" card with known problems (mainly Realtek RTL chipsets). A list of supported and also blacklisted cards can be found [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Cards%20and%20Chipsets). To properly perform an Evil Twin attack with one wifi adapter, a wifi chipset supporting VIF mode is needed. Not all wifi chipsets support this. For more information about what VIF is, check this [link](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20&%20Troubleshooting#what-is-vif). From `airgeddon>=10.42` there is an integrated check for this before launching any Evil Twin attack.

If your wifi chipset supports VIF and it is still not working for you and is not a blacklisted chipset, maybe it is buggy and you need to unplug the card and then plug it in again, or maybe you just need to reboot your whole computer. Seems obvious but sometimes, if your card is frozen for some reason, it works.

If your problem occurs only on 5Ghz networks, please refer to another point in this section [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ-&-Troubleshooting#im-having-problems-deauthing-dos-or-creating-an-ap-on-5ghz).

____

#### Can the Evil Twin Captive Portal page be customized? If so how?

`airgeddon` is using by default a neutral and "less suspicious as possible" captive portal, and from `airgeddon>=11.20` there is also the possibility to use the advanced captive portal which will change color of the portal (but using always the same colour for a target) and showing also a vendor logo based on target AP's BSSID. Anyway, yes, the captive portal page can be customized which can help with tailored attacks. There are different ways to do this.

Until `airgeddon<=11.22`, the generic captive portal page files (HTML, CSS, and JS) are created during the attack in the `/tmp/www` dir. For modern versions (`airgeddon>=11.30`) they are located at `/tmp/agX/www` where X is the number of the running instance (usually it's `/tmp/ag1/www`). You can get that files during an attack, perform offline customization and then when they are ready, launch the attack again and while the attack is running, copy your customized files to that same temporary location to overwrite the existing ones. The portal will load showing your custom web page. Of course you need to know what you are doing, some basic knowledge about HTML, CSS and JS is needed.

Another (more elegant) method is to create a plugin to perform this task. You can hook the _set_captive_portal_page_ function overriding the content to create your custom webpage. Just fill the plugin template file (plugin_template.sh) in the plugins dir. More info about plugins creation and creating custom captive portals can be found [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Plugins%20System), [here](https://github.com/KeyofBlueS/airgeddon-plugins/blob/master/custom_portals.sh) and [here](https://github.com/KeyofBlueS/airgeddon-plugins/issues/15).

If you are lazy to develop your own plugin, you must know that a community contributor already has developed one that greatly simplifies the creation of custom captive portals. With this [custom portals plugin](https://github.com/xpz3/airgeddonplugins/blob/main/customportals.sh), there's no need to manually use `echo -e ''` to define portal pages anymore. You can now use plain HTML files directly, whether created from scratch, downloaded, or cloned from existing webpages. Just place all portal files into a folder, copy it to the plugins directory, and run airgeddon. You'll be able to select your custom portal/webpage from the menu and deploy it with no additional scripting. To let the portal keep capturing password, make sure your form submits the password field to `check.htm` in a proper way. A proper <input> HTML tag is required in the form keeping its name as any of these: `password|password1|passphrase|key|key1|wpa|wpa_psw`. More detailed info about how to use this plugin on its [README](https://github.com/xpz3/airgeddonplugins/).

____

#### Once connected to the fake AP created by an Evil Twin attack the captive portal is not automatically triggered or asked for. What am I doing wrong?

Once connected to the fake network, most devices and operating systems (Windows, Mac, iOS, Linux, and Android) should automatically populate the captive portal or prompt that a login to the AP is needed. But there can be varying factors (OS version and manufacture) why some will not, which may be beyond the control of `airgeddon`.

For devices and operating systems that do not automatically open or ask for the captive portal one may need to open a browser to a non https:// (eg. http://example.com) page. Going to an https:// page (google.com, facebook.com, etc...) will not work and is normal because they are https:// by default and do not support http://.

The reason for this behaviour is that to trigger a captive portal for SSL/TLS (https://) pages, an SSL/TLS certificate is needed at the portal. And the free self-signed certificates are not an option due to the warning messages they generate when a page using them is visited making the captive portal untrusted.

As a solution, there is now an **optional paid plugin** available: the [HTTPS Captive Portal plugin](https://github.com/v1s1t0r1sh3r3/https-captive-portal). It enables serving the captive portal over HTTPS with a **legitimate certificate**, avoiding security warnings. Access is restricted to [GitHub sponsors](https://github.com/sponsors/v1s1t0r1sh3r3) with an active monthly sponsorship of $10 or higher, and the plugin is valid for 3 months per certificate cycle.

**Motivation**: The plugin has real maintenance costs (domain + cert) and your sponsorship also helps support the `airgeddon` project so it can remain open source and free.

But of course, you can still customize your captive portal manually to set a certificate if you want, more info about it [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20&%20Troubleshooting#can-the-evil-twin-captive-portal-page-be-customized-if-so-how).

____

#### What is DoS Pursuit Mode exactly?

During a standard Evil Twin attack, your wireless VIF capable card is split into two logical interfaces. One to create the fake Access Point and another to perform the DoS in monitor mode. During the attack, if the target AP is configured in channel "Auto" and if the victim resets/reboots it due to lack of connectivity resulting from the Denial of Service (DoS) attack, once reset/rebooted, it may switch to another channel rendering our attack performing DoS over the wrong channel and the victim re-establish the connectivity.

To avoid the above situation, `airgeddon` implemented DoS Pursuit Mode. To enable this mode in Evil Twin attacks you'll need an additional (second) wireless card that supports monitor mode. The first card will be used as normal (DoS and fake AP) and it needs to be VIF capable. For more information about what VIF is, check [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20&%20Troubleshooting#what-is-vif). The second one (no need to be VIF capable) will be used to scan in the background and check if the target AP changed the channel it's on. If the situation described before happens and the target AP switches its channel, it will be detected by `airgeddon`, and the attack will re-launch the DoS and the fake AP over the new channel alerting us about this. In this way, the target AP is "pursued" even on channel hopping making the Evil Twin a much more effective attack. Another advantage is that the attack can be performed unattended in this mode. DoS Pursuit Mode is also available in the DoS attack menu. 

____

#### My Linux has a weird wireless interface name like `wlx00c0ca9208dc` instead of `wlan0`, and I'm getting errors. What can I do?

For some Linux distributions like Ubuntu, Parrot OS, and Debian, the default naming for network devices uses the new nomenclature. This can cause errors while using `airgeddon` because some third-party tools that `airgeddon` uses aren't compatible with this wireless device name nomenclature. 

It's better to use the old wifi interface naming that is fully compatible with all the dependencies in `airgeddon`. From `airgeddon>=11.20` there is an integrated check showing a warning and the recommendation for the change upon interface selection. Information on this can be found [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Consistent-Network-Device-Naming).

____

#### When I start airgeddon, I see this message "No graphics system was detected"

This message appears when `airgeddon` can't connect to your X Windows System for whatever reason. Maybe you have a restricted configuration. From `airgeddon>=11.11` the message is self-explanatory. The tool will detect if there is an existing graphics system (X windows or Wayland) and it will suggest a command to be executed before launching `airgeddon`.

Try; launching the command `xhost +` before launching `airgeddon` if you have an X Windows system. Try; to launch the command `xhost +SI:localuser:root` before launching `airgeddon` if you have Wayland graphics. That should fix the problem. More details are available here: [Wayland section at wiki](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Wayland).

Maybe your system is headless (without a graphical system), or maybe you just want not to use it. In that case, other options are available. Tmux can be used instead of xterm. It can be set in the hidden `.airgeddonrc` file. More info about it [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Options).

____

#### When I scan for wireless networks, no networks are found

This can happen to anybody due to a frozen wireless adapter and is usually solved by unplugging and replugging your USB wireless card. Sometimes could mean that the chipset of your adapter is not a good one. But it can also happen for well working and compatible chipsets under special circumstances: the most probable scenario where this is happening while using a working and compatible chipset is when you are using `airgeddon` inside a VM (Virtual Machine) and typically this happens in VirtualBox for some adapters (typically some Ralink RTxxxx chipsets).

Quick (and painful) fixes:
 - Use native Linux
 - Use VMware

This problem does not usually occur in VMWare or using native Linux running on hardware, not in a VM.

Another workaround would be to try changing the USB speed. Either plug your USB wifi card into a different USB port (from 2.0 to 3.0, or to 1.1 or vice versa if available) or change the USB speed settings within your VM (from 2.0 to 3.0 or vice versa). It's also recommended to power off the VM to do these changes. If using VirtualBox, its also recommended to install the Extension Pack from [here](https://www.virtualbox.org/wiki/Downloads).

____

#### When I use a non-latin-chars language like chinese, I see odd chars on xterm windows

This happens due to your xterm configuration. It has a very easy fix. Edit `/etc/X11/app-defaults/XTerm` file and add this line to the end of the file:

```
XTerm*faceName: DejaVu Sans Mono:antialias=True:pixelsize=10
```

____

#### I've lost Internet access when launched non-captive portal Evil Twin attack. Why?

When launching an Evil Twin attack that differs from the captive portal, access to the Internet is necessary for the attack to be effective. Depending on the interface providing internet access, it is possible to lose that access upon launching the attack, making it ineffective. This issue arises due to airgeddon's interaction with Network Manager and is likely because the Internet access is provided by a wireless interface.

A simple solution is to obtain Internet access through an Ethernet interface. Network Manager does not affect Internet access on these types of interfaces, ensuring there will be no issues.

Another solution is to configure `airgeddon` with the option `AIRGEDDON_FORCE_NETWORK_MANAGER_KILLING` set to "false". This will prevent Network Manager from disrupting the Internet connection. It can be set from the "Options & language menu", or in the hidden `.airgeddonrc` file. More info about how to do it [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Options). In addition, some tweaking will still be needed because, after setting this option, Network Manager is now affecting the interface that is creating the fake AP during the attack. Therefore, besides changing the option mentioned above, it is necessary to run the command `nmcli device set <interface> managed no` on the fake AP wireless interface used during the Evil Twin attack. This will stop Network Manager from managing the specified interface, preventing issues when launching the attack and keeping the AP active. As a result, the Evil Twin attack can be carried out flawlessly using a wireless interface providing Internet access.

____

#### I'm having problems deauthing (DoS) or creating an AP on 5Ghz

If your issue occurs only on 5Ghz networks, it's likely that your regulatory domain is not properly set. From `airgeddon>=11.11`, an integrated check ensures this before launching any Evil Twin attack. Use the command `iw reg get` to check the current configuration, and `iw reg set XX` (where XX is your country code) to set it. For example, for Spain, the command would be `iw reg set ES`. After setting it, verify with `iw reg get`, and if it's correct, try deauthing on your 5Ghz target again. You can find information about the allowed channel list for each country and the country codes [here](https://en.wikipedia.org/wiki/List_of_WLAN_channels), [here](https://www.arubanetworks.com/techdocs/InstantWenger_Mobile/Advanced/Content/Instant%20User%20Guide%20-%20volumes/Country_Codes_List.htm) and [here](https://github.com/Jm-Taylor/RPI-5Ghz-Config).

A common symptom of misconfiguration is when DoS attacks on 5Ghz channels fail entirely, or the fake AP created in hostapd shows errors or warnings about DFS or radar channels. Similarly, in the 2.4Ghz band, a misconfigured regulatory domain might prevent the use of channels 13 and 14, which are restricted or unavailable in some countries. After setting the country code correctly, try the attack again. However, success is not guaranteed, as explained below.

Bear in mind that even with the country code set, certain 5Ghz channels may be unavailable due to country-specific restrictions, such as DFS (Dynamic Frequency Selection) channels. If the target network operates on one of these restricted channels, the attack may not succeed. Attempting to bypass this by setting a country code that doesn't match your actual location might be illegal. To avoid legal issues, check the list of available channels and frequencies in your country. The `airgeddon` team always encourages you to respect the law.

____

#### Why is my integrated WiFi card detected as an Ethernet interface in a virtual machine?

This is a common limitation of virtual machines (VMs) and is not specific to `airgeddon`. Most virtualization platforms, such as VirtualBox and VMware, do not support direct passthrough of integrated wifi adapters. Instead, they emulate network interfaces as Ethernet connections, which means the VM cannot access the wireless capabilities of the card.

To overcome this limitation, it is recommended to use a compatible external USB wifi adapter that supports monitor mode, packet injection and [VIF](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20&%20Troubleshooting#what-is-vif). USB wifi adapters can be passed through directly to the VM, allowing `airgeddon` to interact with the wireless interface as needed. Be sure to configure USB passthrough in your virtualization software and check that your system recognizes the adapter correctly setting the appropriate USB speed in the VM configuration.

Check the list of fully working VIF (Virtual Interface Functionality) capable chipsets/cards/adapters [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Cards-and-Chipsets).

____

#### Why my VIF capable wireless adapter is not deauthing correctly only during evil twin attacks?

This issue affects VIF-capable wireless adapters, but it is important to clarify that MediaTek chipsets must be considered separately from the rest. See what is VIF [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20&%20Troubleshooting#what-is-vif).

For non-MediaTek chipsets (such as Ralink or Atheros), this is a kernel-related bug that appears starting from kernel version 6.2 and later. These chipsets are highly capable for VIF functionality and are featured in adapters like the Alfa AWUS036NHA, AWUS052NHS or AWUS036NH. Under normal conditions, these adapters can perform deauthentication attacks successfully, but when the VIF feature is used (commonly required during evil twin attacks), the deauthentication process fails.

This problem has been documented in the kernel.org bug tracker [here](https://bugzilla.kernel.org/show_bug.cgi?id=218763) and reported multiple times. Kernel version 6.1 works correctly, and the malfunction only starts from 6.2 onward for these chipsets. The good news is that a fix for this bug has already been identified and is expected to be merged into Linux kernel 6.19, although it was backported to 6.12.66 or 6.18.6 kernel versions depending on the distribution. Once that fix is available, VIF-based deauthentication attacks should work again for all affected chipsets except MediaTek.

MediaTek chipsets were historically a special case. Although they are also VIF-capable, they were affected by this issue even in kernel versions earlier than 6.2, and the official upstream fixes do NOT solve the problem for MediaTek-based devices.

However, this situation has now changed. A custom patched kernel (v7.0.0) has been built that fixes the VIF deauthentication issue for MediaTek chipsets as well. With this kernel, MediaTek adapters can properly perform deauthentication attacks while using VIF interfaces during evil twin attacks.

As a workaround:

- For non-MediaTek chipsets, you can use kernel 6.1 or any kernel version where the fix has been properly backported by your distribution (6.19 or 6.12.66 or 6.18.6)
- For MediaTek chipsets, you should use the custom 7.0.0 patched kernel, which restores full VIF functionality

If you’re having trouble finding a suitable kernel, some precompiled kernels (including the custom MediaTek-fixed one) have been uploaded to the repository [airgeddon_deb_packages](https://github.com/v1s1t0r1sh3r3/airgeddon_deb_packages) for Debian, Ubuntu, Kali, and Parrot Linux, supporting different architectures. You can find them in the `useful_kernels/kali-parrot` folder:

[https://github.com/v1s1t0r1sh3r3/airgeddon_deb_packages](https://github.com/v1s1t0r1sh3r3/airgeddon_deb_packages)

You can install the kernel from the downloaded .deb file using the command `dpkg -i <kernel_file.deb>`. After installation, you will need to reboot your system and select the newly installed kernel from your Linux boot menu (typically in the GRUB menu). This way, you’ll be able to enjoy the full potential of your VIF-capable adapters, including MediaTek, while using the patched kernel.

#### Mediatek monitor mode regression affecting injection and scanning

A regression affecting MediaTek wireless drivers was introduced in certain Linux kernel versions, causing monitor mode to malfunction even when virtual interfaces ([VIF](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20&%20Troubleshooting#what-is-vif)) are not in use. This issue impacted normal monitor-mode operation, breaking frame injection and causing incorrect scan results, such as missing ESSIDs and an unusually low number of detected networks. The problem was documented in the official kernel bug tracker [here](https://bugzilla.kernel.org/show_bug.cgi?id=220924).

This issue is different and unrelated to the previously documented MediaTek VIF regression described [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ-&-Troubleshooting#why-my-vif-capable-wireless-adapter-is-not-deauthing-correctly-only-during-evil-twin-attacks) in the airgeddon FAQ. While the earlier bug specifically affects VIF-based attacks, this regression impacted standard monitor mode functionality.

The regression did not occur in Linux kernel 6.17.8, where monitor mode, injection, and scanning worked correctly on MediaTek-based adapters, but it was present in 6.17.10.

**This issue has now been resolved**, and it has been confirmed that monitor mode, injection, and scanning are working correctly again in Linux kernel **6.18.5** or higher. However, it is currently unknown in which exact kernel version the fix was introduced.

Users affected by this problem are advised to use kernel 6.18.5 or newer, or remain on 6.17.8 or earlier if upgrading is not possible, until more precise information about the fix introduction becomes available.

#### What is MFP?

MFP (Management Frame Protection), also known as PMF (Protected Management Frames), is a security feature defined in the IEEE 802.11w amendment. Its purpose is to protect certain Wi-Fi management frames from being forged, modified, or spoofed by attackers. It is most commonly associated with WPA3 networks. Although 802.11w protection can also be used with WPA2, it is less commonly enabled there and has traditionally been found mainly in enterprise environments, as compatible equipment has historically been more expensive.

MFP can operate in three different modes:

- **Disabled**: Management frame protection is not used. Traditional deauthentication and disassociation attacks can generally be performed successfully against connected clients.
- **Capable**: The access point supports MFP, but its use is optional. Compatible clients can negotiate and use protected management frames, while legacy or incompatible clients may still connect without protection. This configuration is commonly found in WPA2/WPA3 Transitional networks (mixed mode), where some devices may remain vulnerable to traditional DoS attacks.
- **Required**: Management frame protection is mandatory. Only clients that support MFP can connect to the network, and protected management frames are enforced. Traditional deauthentication and disassociation attacks will not work against these protected clients.

MFP is enabled by default in WPA3 networks. In pure WPA3 deployments, the MFP state is always **Required**, meaning that all connected clients must support protected management frames. Because of this requirement, classic Wi-Fi DoS techniques based on forged deauthentication or disassociation frames are ineffective against WPA3-protected clients.

When a network is configured as **Capable**, protection depends on the capabilities of each connected device. Clients supporting MFP will be protected, while older or incompatible devices may still be susceptible to traditional deauthentication-based DoS attacks.

Although traditional deauthentication attacks do not work against pure WPA3 networks with MFP required, some specialized techniques and plugins have been developed to perform Denial of Service attacks against WPA3 environments. You can find some airgeddon-compatible plugins [here](https://github.com/OscarAkaElvis/airgeddon-plugins), [here](https://github.com/Janek79ax/dragon-drain-wpa3-airgeddon-plugin) or [here](https://github.com/Nuseo1/airgeddon_plugins).

---

---

#### I can't capture a handshake. What could be wrong?

Capturing a handshake means intercepting the exchange that takes place when a legitimate client connects or reconnects to an Access Point (AP). Just seeing the network in a scan does not mean that a handshake is available. Your adapter must be listening on the correct channel when that exchange happens and receive enough of it to obtain a valid capture.

**For offline password cracking, this method applies to WPA/WPA2-Personal (PSK).** WPA3-Personal uses SAE, which is designed to resist offline dictionary attacks: simply capturing an SAE exchange or the subsequent four-way handshake does not allow you to test password guesses offline as you would with WPA/WPA2-PSK. On WPA2/WPA3 mixed networks, this depends on the security mode actually used by the client. `airgeddon` also supports a WPA3 downgrade attack to try to make a client reconnect using WPA2 instead of WPA3, but its success is limited and depends on the target's configuration and the client's behavior.

If you are targeting WPA/WPA2-Personal and cannot capture a handshake, check these possible causes:

- **There are no clients connecting or reconnecting.** An AP alone cannot provide a client handshake. Even if clients are already connected, you need to capture a new connection or reconnection. If there are no legitimate clients within range attempting to connect, there will be no handshake to capture.

- **The signal is too weak.** You need to receive traffic from both the AP and the client. Seeing the AP with a good signal does not guarantee that you can hear the client, which may be farther away or transmit with less power. Distance, obstacles and interference can cause incomplete captures. Try a better position within your authorized testing area.

- **The DoS (deauthentication) attack is not working.** Deauthentication is used to encourage connected clients to disconnect and reconnect, giving you an opportunity to capture the exchange. It does not guarantee a reconnection or a successful capture. Protected Management Frames (PMF/MFP), adapter or driver limitations, and poor radio conditions can prevent it from working. For more information about troubleshooting DoS, check [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20%26%20Troubleshooting#dos-deauth-is-not-working-what-can-i-do).

- **Your adapter or driver is causing problems.** Not all Wi-Fi adapters are suitable for this task, even if they support monitor mode. Reliable packet capture is necessary, and packet injection is also needed for deauthentication. An adapter may detect networks successfully while failing at one of these tasks due to chipset or driver limitations. If you are considering a better adapter, check the recommended chipsets/cards/adapters [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Cards%20and%20Chipsets).

- **You are listening to the wrong AP or channel.** Several APs can share the same network name (SSID). The client must connect to the specific AP (BSSID) you are monitoring, on the channel being captured. This is why we recommend scanning and selecting the target through `airgeddon` before starting the handshake capture: `airgeddon` will automatically configure the capture for the selected AP and its channel.

A useful way to narrow down the problem is to test on your own WPA2-Personal network: start the capture, then manually disconnect and reconnect one of your devices. If that works, the capture setup is functional, and the original problem is more likely related to client activity, radio conditions or ineffective deauthentication.

---

#### How does the WPA3 downgrade attack work, and why doesn't it always succeed?

WPA2/WPA3 Transitional networks (Mixed mode) allow clients to connect using either WPA2-PSK or WPA3-SAE with the same password. This provides compatibility with older devices, but accepting WPA2 connections also creates an opportunity for a downgrade attack.

The goal is to make a legitimate client attempt a WPA2 connection instead of WPA3, then capture authentication data that can be used for offline password cracking. In `airgeddon`, this works as follows:

1. The target must be a WPA2/WPA3 Transitional network (Mixed mode), allowing both WPA2-PSK and WPA3-SAE connections. Using `hostapd-mana`, `airgeddon` creates a fake AP with the same network name (SSID) as the target, on the same channel, but advertising only WPA2-PSK.

2. A DoS attack is launched against the legitimate AP to encourage clients to disconnect and reconnect. Deauthentication and disassociation attacks can affect WPA2 clients that have not negotiated Management Frame Protection (MFP, also called PMF). WPA3 requires MFP, so correctly implemented WPA3 connections are protected against these attacks. WPA2 connections using MFP are also protected. This limitation concerns deauthentication and disassociation; the effectiveness of other DoS methods depends on the target and does not guarantee that clients will reconnect. For more information about MFP, check [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20%26%20Troubleshooting#what-is-mfp).

3. A client may attempt to connect to the fake AP using WPA2. This is the key condition: the client must accept the WPA2-only AP as a valid candidate for its saved network. Some clients will do this, while others will reject it because of their configuration or downgrade protections.

4. `hostapd-mana` captures the initial WPA2 handshake exchange with the client. Although authentication cannot be completed without the correct password, the first two messages of the four-way handshake are enough to attempt offline password cracking. The fake AP sends the first message, and the client generates its response using the saved network password. From this exchange, `hostapd-mana` produces a hash, which `airgeddon` offers to save. You can then use `airgeddon` to attempt offline cracking of this hash by testing password candidates.

**Capturing the hash does not reveal the password automatically.** A separate cracking attempt is still required, and a strong password may remain impractical to recover. Since WPA2 and WPA3 share the same password in Transitional networks (Mixed mode), recovering it through the WPA2 exchange also reveals the password used for WPA3.

Success is limited for several reasons:

- **The client may refuse the downgrade.** Support for WPA2/WPA3 Transitional networks (Mixed mode) does not mean that every client will accept a WPA2-only imitation of the network. Modern clients may remember the network's security capabilities or enforce protections that prevent this.
- **The client may stay connected to the legitimate AP.** In particular, MFP protects against forged deauthentication and disassociation frames when negotiated. For more information about DoS limitations, check [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/FAQ%20%26%20Troubleshooting#dos-deauth-is-not-working-what-can-i-do).
- **There may be no suitable clients within range.** At least one legitimate client must attempt to connect to the fake AP during the attack.
- **Radio conditions or adapter limitations may prevent the attack from working.** The fake AP must be visible to the client, and your adapter must reliably support the modes needed by the attack. Recommended chipsets/cards/dapters can be found [here](https://github.com/v1s1t0r1sh3r3/airgeddon/wiki/Cards%20and%20Chipsets).

This attack does not change the legitimate AP's configuration or crack SAE directly. It relies on a client accepting WPA2 for a network that also supports WPA3. A client configured to require WPA3-SAE will not provide the WPA2 exchange needed by this method.

---

* * *
#### Why are WPS attacks rarely successful nowadays?

WPS (Wi-Fi Protected Setup) attacks are much less reliable today than they were in the past. Vulnerabilities such as Pixie Dust and Null PIN resulted from specific implementation flaws in some vendors' devices. They are not weaknesses that affect every router with WPS enabled.

Many routers now have WPS disabled. Others limit PIN attempts and lock WPS after several failures. Some are configured to use PBC (Push Button Configuration), which requires someone to physically press a button on the router before a WPS connection can be established.

For these reasons, finding a router with WPS enabled does not mean a WPS attack will work. The chances of success depend on the router's implementation and configuration, and are generally low on modern devices.