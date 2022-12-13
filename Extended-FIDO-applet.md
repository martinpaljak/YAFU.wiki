# X-FIDO JavaCard applet

## Overview

X-FIDO is a configurable NFC FIDO2/U2F authenticator software for JavaCard platforms. In addition to being configurable for the device manufacturer, it contains rules that tweak the way the authentication works for different relying parties.

Those rules, device configuration and registered credentials can be introspected and managed by an authenticated administrator (e.g. organization IT department or end user itself) with vendor-specific CBOR messages.

Conceptually, the authenticator exposes its internals via "CBOR-over-APDU", much like web programming these days is "JSON-over-HTTP".

Different APDU interfaces provide different authentication mechanisms for different roles:
- CTAP2 vendor commands
- GlobalPlatform secure channel

## Features
- Supports `U2F_V2`, `FIDO_2_0` (plus parts of `FIDO_2_1_PRE` and `FIDO_2_1`) over NFC (ISO-14443-A) and contact interface
- Necessary extensions:
  - [hmac-secret](https://fidoalliance.org/specs/fido-v2.0-rd-20180702/fido-client-to-authenticator-protocol-v2.0-rd-20180702.html#sctn-hmac-secret-extension)
  - [credProtect](https://fidoalliance.org/specs/fido-v2.1-rd-20210309/#sctn-credProtect-extension)
  - [credentialMgmtPreview](https://fidoalliance.org/specs/fido-v2.1-rd-20210309/#prototypeAuthenticatorCredentialManagement) and "X-FIDO" extensions
- Targets JavaCard 3.0.4+
  - G&D SmartCafe Expert 7.0, NXP JCOP3 SECID, others

## X-FIDO commands
To allow listing and setting different options of the authenticator, proprietary vendor commands on top of standard FIDO2 interface are defined. Like FIDO2/CTAP2 it makes use of CBOR for command framing, but unlike CTAP2 uses human-readable CBOR messages with strings as keys, for easy integration with CBOR command generation JSON/CBOR libraries (like jackson-dataformat-cbor).

## Sending X-FIDO commands
Managed FIDO application defines two vendor commands (see https://fidoalliance.org/specs/fido-v2.0-id-20180227/fido-client-to-authenticator-protocol-v2.0-id-20180227.html#commands):
- managedCBOR (0x50) - payload is plaintext CBOR
- managedXCBOR (0x51) - payload is AES-256-CBC encrypted CBOR

When sent via NFC, the command framing is according to [CTAP2 8.2.4.1](https://fidoalliance.org/specs/fido-v2.0-rd-20180702/fido-client-to-authenticator-protocol-v2.0-rd-20180702.html#nfc-command-framing) and look like the following:

### CBOR command APDU

```
CLA=0x80
INS=0x10
P1=0x00
P2=0x00
LC=<length of DATA (N)>
DATA[0]=0x50 # CBOR command
DATA[1..N]=CBOR encoding of a command
LE=0x00
```

### XCBOR command APDU
```
CLA=0x80
INS=0x10
P1=0x00
P2=0x00
LC=<length of DATA (N)>
DATA[0]=0x51 # XCBOR command
DATA[1]=0xA1 # CBOR map of size 1
DATA[2..4]=0x01 0x58 0x20 # CBOR map with entry 1: containing "byte string" type value with size (here 32)
DATA[5..N]=AES-256(sessionKey, nonce, CBOR encoding of a command)
LE=0x00
```
### Proprietary command response
According to [8.2.4.2 of CTAP2](https://fidoalliance.org/specs/fido-v2.0-rd-20180702/fido-client-to-authenticator-protocol-v2.0-rd-20180702.html#nfc-response-framing):

```<CTAP2 error code> || <CBOR encoding of response data, if any> || 0x9000```

#### General notes
All commands are designed to fit in a non-extended APDU frames, thus SHOULD be sent without extended length conventions.

For every managedXCBOR command-response pair, the payload and response must be AES256-CBC encrypted with the the computed `sessionKey`, where IV of the command is increased for every command and response. To prevent replay attacks, the expected IV (like SSC, Secure Sequence Counter) is randomly set for every new session key (card returned `"nonce"`) . If a command requires authentication, it has to be sent with the XCBOR method, or `CTAP2_ERR_OPERATION_DENIED` is returned.

Commands and responses for XCBOR command are framed as single-element map (CBOR encoding `0xA1` following with the byte string length according to CBOR) containing a byte string, to be compatible with CTAP2 requirement of both command and response payloads to be valid CBOR maps. Management commands are lenient in their parsing: both sized maps and undefined size maps are supported (unlike CTAP2 commands, which require concise binary encoding, see [CTAP2 section 6](https://fidoalliance.org/specs/fido-v2.0-id-20180227/fido-client-to-authenticator-protocol-v2.0-id-20180227.html#message-encoding) for details)
The byte string is always block-aligned. Random padding may be used, as CBOR includes length information. ISO padding of 0x80 + 0x00 bytes (used as "pad80") is used by the card itself.

## CTAP2 errors to expect during management operations
The following CTAP2 level errors can be returned by vendor(X)CBOR:
- CTAP1_ERR_SUCCESS (0x00) - on all commands that don't error
- CTAP1_ERR_INVALID_COMMAND (0x01) - if the CTAP2 command is not supported (not 0x50 or 0x51)
- CTAP1_ERR_INVALID_PARAMETER (0x02) - if the command is otherwise invalid or does not have payload
- CTAP1_ERR_INVALID_LENGTH (0x03) - if the length of XCBOR payload is not block-aligned TODO: replace with CTR mode?
- CTAP2_ERR_CBOR_UNEXPECTED_TYPE (0x11) - if the CBOR payload contains unspported format (like 8 byte unsigned integer where 4 byte is expected or parameter expected to be byte string is of different type)
- CTAP2_ERR_INVALID_CBOR (0x12) - if the CBOR payload contains errors (not valid CBOR)
- CTAP2_ERR_MISSING_PARAMETER (0x14) - if the CBOR payload does not contain needed parameter
- CTAP2_ERR_LIMIT_EXCEEDED (0x15) - if a reading command indexes unavailable items
- CTAP2_ERR_OPERATION_DENIED (0x27) - if the command authentication fails
