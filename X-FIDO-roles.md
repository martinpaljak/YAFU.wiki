## M(anufacturer)
  - installs the applet to a secure element (JavaCard)
  - has access to GlobalPlatform secure channel keys
  - configuration via proprietary APDU over two-way SCP04 with AES
  - AES keys stored by GP security domain
  - configures basic settings and allowed features of the applet
  - initializes Authority identity, if any
## A(uthority)
  - represented by RP origin (eg manage.example.com) and public key (P-256) stored in the applet
  - authenticated with static-static ECDH+HKDF-SHA-256 with a per-card counter and per-card static key (for mutual authentication) OR with static-ephemeral ECDH with static Authority key and ephemeral card key.
  - configuration changes via one way proprietary channel or two-way XCBOR vendor FIDO command
## O(wner)
  - Cardowner
  - Represented by a PIN (or biometrics, ...)

----
See also:
- https://github.com/martinpaljak/FIDO2/wiki/X-FIDO-message-authentication-and-secure-channels