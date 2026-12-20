# Spindle Gauge for Android

[Download Spindle Gauge 0.5.0](https://raw.githubusercontent.com/effo1995/spindle/main/downloads/SpindleGauge-0.5.0.apk)

Open the downloaded APK on your Android phone and choose Install or Update. If Android asks, allow your browser or Files app to install it. Install over the previous version to keep saved runs; do not uninstall first.

The app measures phone acceleration, saves labelled test positions and compares repeated readings at the same entered spindle RPM. Mount the phone securely on the stationary headstock, clear of rotating parts. Stop the machine before adjustments. Keep speed, mounting and setup consistent between runs.

The app has three tabs: **Measure** for test setup and readings, **Compare** for position cards and repeats, and **More** for diagnostics, export and updates. Saved readings remain available after an update.

Version 0.5.0 adds a **five-reading repeatability check**. Run it at steady test RPM with the setup unchanged; it takes about 43 seconds including the hands-off countdown. The app reports observed variation and saves all five summaries only when the complete check passes. Take at least three readings per adjustment position. Comparisons stay explicitly **inconclusive** when the check is missing, readings overlap, the median change is within observed variation, or repeats are insufficient. Numerical ordering alone does not establish improvement. This is an empirical check, not a calibrated accuracy or confidence rating.

Starting with 0.3.0, the app's **Check for updates** button checks this repository for a newer download. In 0.4.0 it is under **More**. Downloads open in your browser, and Android asks you to approve installation. There are no silent installations.

This is an experimental comparison tool, not a calibrated balancing instrument. It cannot determine correction weight or angle, diagnose faults, or establish machine safety. Hardware accuracy and repeatability require validation.
