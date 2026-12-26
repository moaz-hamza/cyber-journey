# 03 - Cold Boot: Assembling a Computer

Room: Pre Security - Cold Boot
Date: 2026-12-26

## What it was about
A 3D lab where I build a computer from its parts, then power it on and boot it. The machine is a forensic recovery unit, and the goal is to get the evidence file off it.

## What I did
- Placed all 7 parts into the case: CPU, RAM, SSD, GPU, PSU, network adapter, I/O panel
- Powered the machine on
- Booted it and recovered the evidence file (the flag)

## What I understood
The order matters. The power button sends a signal to the PSU, then the firmware (UEFI, or BIOS on older machines) starts up, then POST checks that every required part is present and working, then the system picks a boot device, then the bootloader loads the operating system into RAM.

If a required part is missing, the machine does not boot at all. POST is the step that catches that.

## Words I learned
- CPU, RAM, SSD, GPU, PSU
- Motherboard
- Network adapter, I/O panel
- POST (Power-On Self Test)
- UEFI / BIOS
- Bootloader
