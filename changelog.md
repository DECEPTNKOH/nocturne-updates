# Nocturne v0.13.0-alpha.6

- Server scanning reports Gateway and transport errors and stops after three consecutive countries fail before probes.
- When a direct Gateway request fails at the transport layer, the scanner can use the active SOCKS5 tunnel without changing the probe paths.
