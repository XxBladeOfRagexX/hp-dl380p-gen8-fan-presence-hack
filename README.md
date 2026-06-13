# HP DL380p Gen8 Fan Presence Hack

This project documents a successful fan presence bypass and low-noise fan modification for the HP ProLiant DL380p Gen8.

## Tested Hardware

- HP ProLiant DL380p Gen8
- Intel Xeon E5-2690
- HP iLO 4 v2.77
- HP iLO 4 v2.82

## Results

✅ No fan errors during POST

✅ No fan errors after reboot

✅ All fans detected as OK

✅ Fan redundancy maintained

✅ Stable operation under load

## Why this project exists

HP Gen8 servers are known for increasing fan speeds or reporting fan errors when non-original fans are used.

This repository documents a working hardware modification that allows the use of quieter fans while maintaining normal system operation.

## Current Status

- Presence hack verified
- Boot tests passed
- Stress tests passed
- iLO 2.77 verified
- iLO 2.82 verified
- Thermalright fan testing in progress

## Disclaimer

Perform all modifications at your own risk.
