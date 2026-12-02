# FLOP-Desktop-Dashboard

FLOP-Desktop-Dashboard brings node readiness, Docker status and recent operating history into an XFCE desktop interface.

## Features

- GTK status views for node readiness, Docker counts and recent trends.
- Bounded local sampling and background refresh.
- Redacted log views with search, pause and export.

## Stack and architecture

Python, GTK and SQLite provide the desktop interface and local history. Background workers read status from Docker and the monitoring backend, then share lightweight snapshots with the UI. Server services continue independently of the desktop session.

## Implementation and status

The implementation integrated live status, historical views and container inspection into a private desktop utility. The repository includes tests for desktop data handling.
