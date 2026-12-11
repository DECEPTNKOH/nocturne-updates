# Nocturne v0.14.0-alpha.3

- Disable Xray access logs and bound daemon and engine log files to 256 KiB each.
- Set Go heap and GC targets for engine processes.
- Check tunnel health every five minutes during idle, retaining reactive checks and the active cadence.
