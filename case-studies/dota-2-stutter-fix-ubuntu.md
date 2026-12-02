# dota-2-stutter-fix-ubuntu

This Linux tooling project diagnosed recurring menu stalls in Dota 2 on a specific Ubuntu, XFCE, X11 and NVIDIA setup.

## Features

- Frame-time capture and before/after comparison.
- A compatibility-checked adjustment to a custom monitor manager.
- Installation, verification and rollback tooling.

## Stack and architecture

Python and shell scripts package the fix and its checks. The diagnosis examined how a display query in the monitor manager interacted with the X11 session. The patch adjusted that query to use cached display information.

## Implementation and status

Matched captures recorded 81 frames above 100 ms before the change and 2 afterward. Version 1.0.0 documents the measured environment and limits the patch to the recognized monitor-manager setup.
