# Nocturne v0.12.0-rc.1

- TCP relay deadlines release sockets and pipes after half-close, first-response stalls, or idle periods.
- The tunnel watchdog confirms probe failures before switching engines.
- The process audit reports socket and pipe counts against the actual soft open-file limit.
