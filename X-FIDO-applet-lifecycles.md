## Lifecycles
- INSTALLED
  - Applet has been loaded to the chip. All commands until CONFIGURED state are assumed to be with (M)anufacturer role
  - GlobalPlatform: SELECTABLE
- CONFIGURED
  - `{set: config}` has been written (attestation data)
  - GlobalPlatform: SELECTABLE
- LOCKED
  - `pin.tries` reaches 0 AND `pin.destruct=false` AND `pin.managed=true`
  - GlobalPlatform: CARD_LOCKED (if `config.gp=true`)
- TERMINATED
  - `pin.tries` reaches 0 AND `pin.destruct=true`
  - GlobalPlatform: TERMINATED (if `config.gp=true`)
----
See also:
- https://github.com/martinpaljak/FIDO2/wiki/X-FIDO-roles
- https://github.com/martinpaljak/FIDO2/wiki/X-FIDO-message-authentication-and-secure-channels