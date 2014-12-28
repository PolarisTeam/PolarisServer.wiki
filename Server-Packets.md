> [Wiki](Home) ▸ [[Packets]] ▸ **Server Packets**

## 0x11 - 0x1 "Login Response Packet"

### Packet Structure
|Position|Field|Type|Notes|
|---|---|---|---|
|0x0|Packet Header|Packet Header|Possible flags: 0x0 and 0x0|
|0x8|Unknown|uint8|No Notes|
|0x9|Unknown|uint8[3]|No Notes|
|0xC|String Magic|uint32|Sub 0xB6, Xor 0x8BA4|
|0x10|UTF-16 String|PSO2 String|Login error message. May be blank in case of successful login.|
|→0x0|Unknown|uint8[0xC]|No Notes|
|→0xC|UTF-16 String|char16[0x20]|Fixed-length block name.|
|→0x4C|Unknown|float32[0x2C]|0xB0 bytes long. A block of floating-point numbers whose purpose is unknown.|
|→0xFC|Unknown|uint8[0xC]|No Notes|
This packet is sent to the client following a successful or failed login attempt. 