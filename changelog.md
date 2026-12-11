# Nocturne v0.13.0-alpha.3

- WireProxy sends all five CPS fields using explicit UAPI keys. CI tests the driver's stored state and verifies the keys in the packaged ARM64 binary.
- Subscription refresh rejects the obsolete CPS template and keeps the native AWG profile intact.
- WebUI is restored to the v0.13.0-alpha.1 layout.
