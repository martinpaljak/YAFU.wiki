# Working with FIDO2/CTAP2 devices from command line

> alias fido2="java -jar ~/Downloads/fido2.jar"

## Device selection
By default attached HID authenticator is used.

To use a NFC reader, use

    fido2 -N [<optional PC/SC reader name>]

If you have multiple readers, list them with `fido2 -N`:
```
$ fido2 -N
PC/SC readers:
- Yubico YubiKey FIDO+CCID 01
- Yubico YubiKey FIDO+CCID
- ACS ACR1252 Dual Reader
```

If you have many authenticators, you can specify one with

    fido2 -H <HID device name or serial or index>

If you have multiple FIDO USB tokens connected, list them with `fido2 -H`:
```
$ fido2 -H
HID devices:
- Yubico - Yubikey 4 U2F+CCID (0x1050:0x0406)
- Yubico - YubiKey FIDO+CCID (0x1050:0x0406)
```

## Get authenticator info

    fido2 -i

Example with a YubiKey 5C Nano:
```
$ fido2 -i                                                          
{
  versions : [ "FIDO_2_0", "FIDO_2_1_PRE" ],
  extensions : [ "credProtect", "hmac-secret" ],
  aaguid : "16 ee882879721c491397753dfcce97072a",
  options : {
    rk : true,
    up : true,
    plat : false,
    clientPin : true,
    credentialMgmtPreview : true
  },
  maxMsgSize : 1200,
  pinUvAuthProtocols : [ 2, 1 ],
  maxCredentialCountInList : 8,
  maxCredentialIdLength : 128,
  transports : [ "usb" ],
  algorithms : [ {
    alg : -7,
    type : "public-key"
  }, {
    alg : -8,
    type : "public-key"
  } ],
  minPINLength : 4,
  firmwareVersion : 328707
}
```

With X-FIDO applet over NFC reader:

```
$ fido2 -N 1252 -i -debug                                                                                                                                        
SCardConnect("ACS ACR1252 Dual Reader", T=*) -> T=1, 3B8980015343453720000020204A
A>> T=1 (4+0008) 00A40400 08 A0000006472F0001 00
A<< (0006+2) (339ms) 5532465F5632 9000
>> authenticatorGetInfo
A>> T=1 (4+0001) 80100000 00  0001040000
A<< (0177+2) (37ms) 00AC0183665532465F5632684649444F5F325F306C4649444F5F325F315F50524502826B6372656450726F746563746B686D61632D7365637265740350AC5EBF97149E4B1C977300DB72D399E204A662726BF5627570F5627576F464706C6174F469636C69656E7450696EF47563726564656E7469616C4D676D7450726576696577F50519025806810107080818400981636E66630A81A263616C672664747970656A7075626C69632D6B65790D060E0D 9000
<< CTAP1_ERR_SUCCESS
{
  versions : [ "U2F_V2", "FIDO_2_0", "FIDO_2_1_PRE" ],
  extensions : [ "credProtect", "hmac-secret" ],
  aaguid : "16 ac5ebf97149e4b1c977300db72d399e2",
  options : {
    rk : true,
    up : true,
    uv : false,
    plat : false,
    clientPin : false,
    credentialMgmtPreview : true
  },
  maxMsgSize : 600,
  pinUvAuthProtocols : [ 1 ],
  maxCredentialCountInList : 8,
  maxCredentialIdLength : 64,
  transports : [ "nfc" ],
  algorithms : [ {
    alg : -7,
    type : "public-key"
  } ],
  minPINLength : 6,
  firmwareVersion : 13
}
SCardDisconnect("ACS ACR1252 Dual Reader", true) tx:24/rx:161 in 410ms
```

## Available commands
```
$ fido --help                                                                                                                                                               
Option                               Description                       
------                               -----------                       
-H, --hid [String: device]           Use specific HID device           
-N, --nfc [String: reader]           Use specific NFC reader           
-V, --version                        Show program version              
--blocked <Boolean: true/false>      Block it                          
--change-pin <String: new PIN>       Set new PIN                       
--credential <String: hex>           CredentialID                      
--debug                              Show wire traces                  
--disabled <Boolean: true/false>     Disable it                        
--discoverable, --rk                 Discoverable                      
--domain <String: domain>            Origin/domain of RP               
-g, --getAssertion <String: [user@]  CTAP2: get assertion              
  domain>                                                              
-h, --help                           Show information about the program
--hmac-secret [String]               hmac-secret                       
-i, --getInfo                        CTAP2: get info                   
-l, --list-credentials               List credentials (pre)            
-m, --makeCredential <String:        CTAP2: make credential            
  user@domain>                                                         
--no-presence, --no-up               Do not require UP                 
-p, --pin <String: PIN>              Use PIN                           
--protect [Integer]                  Use credProtect                   
--pubkey <String: key>               Credential public key             
--uid <String: uid>                  User identifier                   
--username <String: user>            Username                          
--uv, --verification                 do UV                             
--verbose                            Show CBOR messages                
--x-auth <String: secret>            Use admin secret                  
--x-create <String: type>            Create something                  
--x-delete <String: type>            Delete something                  
--x-info                             Show token info                   
--x-list <String: type>              List things                       
--x-read <String: type>              Read something                    
--x-update <String: type>            Update something            
```