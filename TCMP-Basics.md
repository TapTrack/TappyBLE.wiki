# Overview
The Tappy Command Messaging Protocol (TCMP) is the communication protocol used to tell a TappyBLE what to do, as well as get responses back from the Tappy. The TCMP protocol defines a method of transmission as well as separating all commands into Command Families. The details of the transmission protocol and the format of commands are not going to be covered here as the SDK handles those details, but details are available from TapTrack if they are necessary.

# Command Families
Tappy Commands are grouped into families based off of their function. Command families are specified by a two-byte command family identifier. Within the command family, a single byte command/response code is used for identifying specific commands or responses. Note that command ids and response ids are independent -- thus, it is possible for a command family to specify command and response codes that overlap. Therefore, in order to correctly interpret a TCMP message, one must know whether the TCMP message is a _command_ set to the Tappy or a _response_ from the Tappy. Several built-in command families are described below; however, this specification is here for convenience and may be out of date relative to the official specification available from TapTrack directly.

## Universal Commands
There are a couple of commands and responses supported by all families.
### Application-error
Some sort of error occurred in command family-specific operation, all use the same format with an error code, error byte, NFC controller status, and an optional English description of the error in ASCII. The error code is generally sufficient for determining the problem, the additional bytes are primarily used for internal debugging. Note that the System command family does not follow this standard.
### Family version 
Requests the version of the command family supported by this Tappy. A command family version contains a single byte major version and a single byte minor version.

## System Command Family `[0x00h,0x00h]`
The System command family specifies several commands for retrieving information about the Tappy device itself.
### Commands
#### Get Hardware version
Requests that the Tappy reply with its hardware version.
#### Ping
Requests that the Tappy respond with a ping reply of its own.
#### Get Battery Level
Request the Tappy's current battery level
#### Get Firmware Version
Request the Tappy's firmware version
#### Get Hardware Version
Request the hardware revision of the Tappy
#### Set Config Item
Sets a configuration byte to change the TappyBLE operation. Currently, the only config setting that should be altered is 0x01h, where setting any value other than 0x00 will enable type 2 enumeration. When type 2 enumeration is enabled, the Tappy will attempt to determine what chip was used in NFC Forum Type 2 tags it encounters. This feature is disabled by default as it is a fairly lengthy process that unnecessarily hinders tag read performance in most applications.
### Responses
#### Config Item Response
Informs the user that a configuration byte was successfully set
#### CRC Mismatch
CRC check failed on a command. TCMP packet was probably corrupted in transport.
#### Firmware Version Response
Response to a firmware version request. Contains a single-byte major version as well as a single-byte minor version.
#### Get Battery Level Response
Response to a battery level request. Contains a single byte equal to the battery percentage with 5% resolution.
#### Hardware Version Response
Response to a hardware version request. Contains a single-byte major version as well as a single-byte minor version.
#### Improper Message Format Response
TCMP message was received, but the format was 
#### Lcs Mismatch Error Response
Length checksum on packet incorrect. Generally indicates a transport-level error.
#### Length Mismatch Error Response
Packet is the incorrect length. Generally indicates that a packet was dropped.
#### Ping response
Tappy reponse to a ping command


## Basic NFC Command Family `[0x00h,0x01h]`
The Basic NFC command family defines several commands for performing several basic operations on NFC tags. In particular, this family include commands for reading and writing NDEF data from a variety of tag types. 
### Commands
Several commands specify a timeout and a polling type.
 
Timeout is a single byte duration in seconds (0x00 for indefinite). The Tappy may end up polling for a second longer than was specified, depending on where its hardware timer ticks fall. Different commands have different behaviour when the timeout is reached.

At a hardware level, the Tappy supports two polling modes. In the first polling mode, the Tappy will only look for NFC Forum Type 1 tags, while in the second it searches for MIFARE Classic as well as NFC Forum Type 2 and 4. The tag type command parameter controls which of these modes the Tappy should execute the command in - `0x01h` corresponds to Type 1-only polling, and `0x02h` instructs the Tappy to look for Classic/Type 2/Type 4. Note that this is not the same as the tag type parameter used in the responses.

The NDEF writing commands all support a locking flag. If this flag is set to anything other than 0x00, the tag will be locked after writing. Note that locking is a one-way operation, there is no way to recover writeability for a locked tag, so use this option with care.
#### Stream Tags
Instructs the Tappy to scan for tags entering its field and report each one it sees. Takes both a timeout and a polling type. When the timeout is reached, the Tappy will send a timeout response regardless of whether it encountered any tags or not. Note that if a tag remains in the TappyBLE's field, it will get reported multiple times.
#### Stream NDEF
Instructs the Tappy to scan for tags entering its field with NFC Forum-compliant NDEF data present. Takes both a timeout and a polling type. When the timeout is reached, the Tappy will send a timeout response regardless of whether it encountered any tags or not. Note that if a tag remains in the TappyBLE's field, it will get reported multiple times.
#### Scan Tag
This command is identical to Stream Tags, but will stop after a single tag is detected. Will only send a timeout response if the timeout is reached without detecting a tag.
#### Scan NDEF
This command is identical to Stream NDEF, but will stop after a single tag is detected. Will only send a timeout response if the timeout is reached without detecting an NDEF-formatted tag.
#### Stop
Cancels an ongoing polling command. Will do nothing if no such process is occurring.
#### Write NDEF Text Record
Instructs the Tappy to write a single text record NDEF message to a tag. Takes three parameters - timeout, lock flag, and the text in a UTF-8 byte array.
#### Write NDEF URI Record
Writes a single URI record to a tag. Takes four parameters - timeout, lock flag, uri code, and URI code. The URI code corresponds to an [[NDEF URI prefix code|NDEF-URI-Codes]].
#### Write NDEF Custom Record
Writes a single custom NDEF record to the tag. Takes three parameters - timeout, lock flag, and the custom message. The custom message should be the bytes of the NDEF record to write.
#### Get Library Version
Request the version of the basic NFC command family the connected Tappy supports.
### Responses
Several responses make use of a tag type parameter that enumerates the type of the tag.
#### Basic NFC Error Response
Uses the standard library error response format.
#### Basic NFC Library Version Response
Uses the standard command family version response format
#### NDEF Found Response
The Tappy has read a tag that contains NDEF data. Response contains the tag UUID, a [[tag type identifier byte|Tag-Type-Codes]], and the NDEF record.
#### Scan Timeout Response
Polling operation has timed out.
#### Tag Found Response
The Tappy has found a tag. Response contains the tag UUID and a [[tag type identifier byte|Tag-Type-Codes]].
#### Tag Written Response
The Tappy has written data to a tag. Response contains the tag UUID and a [[tag type identifier byte|Tag-Type-Codes]].

### Error Codes
`0x01h` - Invalid parameter specified

`0x02h` - RFU

`0x03h` - A polling error occurred. This indicates a hardware-level problem on the Tappy. If it is persistent, please record the error byte as well as the NFC status byte and contact TapTrack.

`0x04h` - Too few parameters specified

`0x05h` - NDEF message too large to fit on presented tag

`0x06h` - Error creating NDEF content

`0x07h` - Error writing NDEF content to tag

`0x08h` - Error locking tag