# DIY Rubber Ducky

USB stick that pretends to be a keyboard and types commands way faster than a person can. Computers trust keyboards automatically, so it doesn't need any drivers or permission.

## parts

- Raspberry Pi Pico
- CircuitPython with the open source [pico-ducky](https://github.com/dbisu/pico-ducky) project, which runs DuckyScript
- Clear heat shrink as a case

## build

1. Flashed CircuitPython by holding BOOTSEL and dragging the UF2 file onto the Pico
2. Copied over pico-ducky and the HID libraries it needs
3. Added a jumper wire as a safe mode switch, so I can plug it in to edit payloads without it running them
4. Tested on my own Windows laptop

## demo payload

[payloads/hello-notepad.txt](payloads/hello-notepad.txt) opens Notepad and types a message. That's it. Shows the idea without doing anything harmful.

## what I noticed

- Windows set it up as a keyboard instantly, no warning
- The payload finished in about 2 seconds. Even knowing it was coming I couldn't react in time.
- A locked screen stopped it completely. The keystrokes just went into the password box.

## how to defend against it

- Lock your screen every time you walk away
- Endpoint policies that block or require approval for new USB keyboards
- Don't plug in random USB devices
- Some tools can flag typing that's faster than humanly possible

## takeaway

The cheapest defense beat the whole thing. If someone gets a few seconds at an unlocked computer, most other security doesn't matter.
