These codes are reported by the Tappy to identify the type of the tag it is communicating with. Note that these are **not** related to the the polling type parameter some commands take.

`0x00h` - Unknown tag type, reported when the Tappay cannot identify the tag

`0x01h` - MIFARE Ultralight

`0x02h` - NTAG203

`0x03h` - Ultralight C

`0x04h` - MIFARE Classic 1K

`0x05h` - MIFARE Classic 4K

`0x06h` - MIFARE DESFire EV1 1K

`0x07h` - Generic Type 2, reported when Type 2 enumeration is off or the Tappy cannot fit the tag into a more specific category

`0x08h` - MIFARE Plus 2K CL2

`0x09h` - MIFARE Plus 4K CL2

`0x0Ah` - MIFARE Mini

`0x0Bh` - Other Type 4, reported when the Tappy is unable to fit the tag into a more specific Type 4 tag category (one of the DESFires)

`0x0Ch` - MIFARE DESFire EV1 4K

`0x0Dh` - MIFARE DESFire EV1 8K

`0x0Eh` - MIFARE DESFire (unspecified/unknown size)

`0x0Fh` - 512 byte Topaz

`0x10h` - NTAG 210

`0x11h` - NTAG 212

`0x12h` - NTAG 213

`0x13h` - NTAG 215

`0x14h` - NTAG 216

`0xFFh` - No tag. This is only present for protocol format reasons and should never be reported.