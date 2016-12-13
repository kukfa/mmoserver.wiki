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