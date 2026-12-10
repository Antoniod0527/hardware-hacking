# Flipper Zero

Notes from messing around with the Flipper Zero on my own cards, fobs, and remotes. Running stock firmware, updated through qFlipper.

## 125 kHz RFID

Read and emulated my own low frequency key fob in a few seconds. These have zero encryption, so anything that can read them can copy them.

## NFC

Basic NFC tags were fully readable. My newer encrypted cards only gave up basic ID info, which is how it's supposed to work.

## Sub GHz

Captured the remote for my LED light strips and replayed it. Worked first try because the remote sends the same code every time.

Tried the same thing on my car key fob and it didn't work. Car fobs use rolling codes, so a recorded signal is already expired by the time you replay it. Seeing both side by side is what made the difference make sense to me.

## Infrared

Used the universal remote library on my TV. Took control right away.

## BadUSB

Ran the same harmless Notepad payload as my [rubber ducky](../rubber-ducky/). Same result, the laptop trusted it as a keyboard.

## how to defend against this stuff

- Don't use plain 125 kHz cards for anything that matters. Use cards with real encryption.
- Rolling codes for anything with a remote
- Treat physical access as part of your attack surface
