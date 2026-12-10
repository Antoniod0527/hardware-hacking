# hardware-hacking

Builds and experiments with the hardware tools pentesters use. I wanted to see how these attacks actually work instead of just reading about them, mostly so I'd understand what stops them.

Everything here was built and used on my own devices and network only.

- [wifi-pineapple](wifi-pineapple/): DIY rogue access point on a GL.iNet travel router
- [rubber-ducky](rubber-ducky/): DIY USB keystroke injector on a Raspberry Pi Pico
- [flipper-zero](flipper-zero/): RFID, NFC, sub GHz, IR, and BadUSB testing

The common thread across all three: devices trust each other way too easily by default. My phone trusts any network with a familiar name, my laptop trusts anything that says it's a keyboard, and cheap remotes trust whoever repeats their signal. The fixes are mostly settings and habits, not expensive tools.
