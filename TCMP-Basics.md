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
### Ping

## Basic NFC Command Family `[0x00h,0x01h]`
The Basic NFC command family defines several commands for performing several basic operations on NFC tags. In particular, this family include commands for reading and writing NDEF data from a variety of tag types.

