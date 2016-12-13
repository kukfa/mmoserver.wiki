The login server uses an old version of the [Lineage II login server protocols](http://fursoffers.narod.ru/Packets.htm), version 785a. Some of the details (e.g. error messages) have been adapted to fit the game.

Packets to and from the login server are encrypted using the Blowfish algorithm in ECB mode with a static key (`[;'.]94-31==-%&@!^+]`). Additionally, usernames and passwords are encrypted using the DES algorithm in ECB mode with a static key (`TEST` followed by 4 null-bytes). A checksum algorithm is used to check message integrity.

Each packet begins with a 2-byte field for the packet length, in little-endian order. This is followed by an encrypted blob containing the packet data. Once decrypted, the data consists of a single byte identifying the packet type, followed by the corresponding data for that packet, and the checksum of the data at the end.

# Packet Structure Summary
[Length] Description
  1. [2] Packet length (little-endian)
  2. [Rest of packet] Blowfish-encrypted data blob, comprised of:
    1. [1] Packet type
    2. [Variable] Packet data
    3. [8] Checksum

# Typical Login Sequence
[Sender] Packet type
  1. (Client initiates TCP connection)
  1. [S] Init
  2. [C] RequestAuthLogin
  3. [S] LoginOK -or- LoginFail
  4. [C] RequestServerList
  5. [S] ServerList
  6. [C] RequestServerLogin
  7. [S] PlayOK -or- PlayFail
  8. (Client disconnects from login server and connects to game server)

# Client Packets
The following packets are used by the client:

## RequestAuthLogin
Used to send the username and password to the server. Expects either LoginOK or LoginFail in response.

Note: Game HTML-encodes the `&` and `<` characters, which takes extra space. Credentials are ASCII-only, not Unicode.

Packet structure:
  1. [1] Packet type (00)
  2. [30] Credentials, comprised of:
    1. [24] DES encrypted credentials
      1. [14] Username
      2. [10] Password
    2. [6] Unencrypted password bytes that spill over 8-byte block size for encryption (sigh)
      * Note: Need to combine these with the 8 decrypted password bytes above

## RequestServerList
Requests the list of game servers.

Packet structure:
  1. [1] Packet type (05)
  2. [8] Session key
  3. [7] Null bytes

## RequestServerLogin
Text


# Server Packets
The following packets are used by the server:

## InitPacket
Sends a session ID (?) and the protocol version (785a) to the client. Note: This is a special packet that does not use a checksum.

Packet structure:
  1. [1] Packet type (00)
  2. [4] Session ID (?)
  3. [4] Protocol version, little-endian


## LoginOK
Approves the client's login request and allows it to move to the next stage.

Packet structure:
  1. [1] Packet type (03)
  2. [8] Session key
  3. [24] Unknown data
    * Note: This data takes a specific form
    * `00 00 00 00 00 00 00 00 EA 03 00 00 00 00 00 00 00 00 00 00 02 00 00 00`

## LoginFail
Denies the client's login request.

Reasons:
  * 01 -> Cancels login with "Error connecting to server" message
  * 02 -> Invalid username or password
  * 03 -> Invalid username or password
  * 04 -> Cancels login with "Error connecting to server" message
  * 05 -> Cancels login with "Error connecting to server" message
  * 07 -> Account is already logged in
  * 09 -> Cancels login with "Error connecting to server" message
  * 10 -> Cancels login with "Error connecting to server" message
  * 12 -> Cancels login with "Error connecting to server" message
  * 13 -> Cancels login with "Error connecting to server" message

Packet structure:
  1. [1] Packet type (01)
  2. [1] Reason
  3. [6] Null bytes

## ServerList
Text

## PlayOK
Text

## PlayFail
Text
