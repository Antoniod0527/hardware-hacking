# DIY WiFi Pineapple

Homemade version of the Hak5 WiFi Pineapple. It can pretend to be a WiFi network, which let me see how evil twin attacks work against my own phone and laptop.

## parts

- GL.iNet GL-AR150 travel router (Atheros chipset, OpenWrt supports it well)
- Alfa AWUS036NHA USB adapter as a second radio, so one radio handles clients and the other listens
- OpenWrt based community Pineapple firmware
- USB power bank so the whole thing fits in a small case

## build

1. Picked hardware with chipsets that support both AP mode and monitor mode. That's the main thing that decides whether this works.
2. Flashed the router through its stock web page
3. Plugged in the Alfa adapter and checked that both radios showed up
4. Changed every default password and put the management page on its own network

## what I tested (my devices only)

**Evil twin.** I made an open network with the same name as a coffee shop network my phone had joined before. My phone connected to it by itself, no prompt.

**Probe requests.** My devices were constantly broadcasting the names of networks they had saved. That's basically a list of names an attacker can copy.

**What's visible on an open network.** Even with HTTPS, the rogue AP could see DNS lookups, so it knew which sites my device was trying to reach.

## how to defend against it

- Use WPA2/WPA3 Enterprise with certificate checking on work networks
- Turn off auto join for open networks and forget public networks after using them
- Use a VPN on networks you don't control
- Wireless intrusion detection can catch a rogue AP using a familiar name

## takeaway

Watching my phone join the fake network on its own was the moment it clicked. Now I forget public networks right after I use them.
