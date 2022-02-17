# Working with FIDO2/CTAP2 devices from command line

> alias fido2="java -jar ~/Downloads/fido2.jar"

## Device selection
By default attached HID authenticator is used.

To use a NFC reader, use

    fido2 -N [<optional PC/SC reader name>]

If you have many authenticators, you can specify one wit

    fido2 -H <HID device name or serial or index>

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