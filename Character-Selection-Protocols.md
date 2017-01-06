The character selection process is the first thing to happen after the client disconnects from the login server and connects to the game server. The majority of the character selection functionality uses [PacketType 02](https://github.com/kukfa/mmoserver/wiki/Game-Server-Packet-Types#type-02), ChannelType 04. Below are the specific channel types with their associated functions:
  * 0400: "Connected" packet
  * 0401: "Disconnected" packet
  * 0402: "CharacterCreated" packet
  * 0403: "GotCharacter" packet
  * 0404: Character creation
  * 0405: Unknown

Typical packet sequence:

[Sender] Packet
  1. (Client connects to game server)
  2. [C] [PacketType 01](https://github.com/kukfa/mmoserver/wiki/Game-Server-Packet-Types#type-01)
  3. [S] Init packets
  4. [C] Connected packet
  5. [S] Connected packet
  6. [C] Empty GotCharacter packet
  7. (At this point, the server can send other character selection packets as needed. Options include:)
    * GotCharacter, to send a character
    * Character creation, to enter character creation screen
    * Disconnect, to cancel

# Init
Two separate packets that are sent before any other character selection packets. The first packet is for 'authorizing' the client's connection to the gameserver. The second packet is for connecting the client via DFCMessageClient (see log message: "DFCMessageClient::processConnected Client(1.50) is now connected.").

Structure:
  1. [Packet02](https://github.com/kukfa/mmoserver/wiki/Game-Server-Packet-Types#type-02)
    * Data: 03
    * This can actually be any packet type (?), as long as an 03 is sent as the packet's data
  2. [Packet02] (https://github.com/kukfa/mmoserver/wiki/Game-Server-Packet-Types#type-02)
    * Data: 00 03 00 01 32 00 (This is the 'unknown data' at the beginning, not the channel data)
      * If the first byte is not 00, the client attempts to queue the message up as if it were a regular DFCMessage
      * The next 2 bytes form a single 2-byte value, in little-endian order
        * If the value is 03 -> DFCMessageClient::processConnected
        * If the value is 04 -> DFCMessageClient::processDisconnected
      * The fourth byte is the number before the period in the log file (i.e. the 1 in 1.50)
        * Actual purpose unknown, just mimicking log files at this point
      * The fifth and sixth bytes are the number after the period in the log file, in little-endian order (i.e. the 50 in 1.50)
        * Actual purpose unknown, just mimicking log files at this point

# Connected
Sent by both sides to initiate the character selection process. Must be sent before any of the other character selection packets.

Structure:
  1. [2] ChannelType (0400)
    * No additional data necessary (just send ChannelType)

# Disconnected
Structure:
  1. [2] ChannelType (0401)
    * No additional data necessary (just send ChannelType)

# CharacterCreated
Sent by both the client and server when creating a character. The client will send its version of the packet first, then expects the server's version of the packet in response.

## Sent by client
Sent after the player presses the Accept button in the character creation screen. Contains a brief amount of information about the character that was created, which is used to reconstruct the character object on the server side.

Packet structure:
  1. [2] ChannelType (0402)
  2. [Varies] Character name in ASCII, followed by a null-byte at the end
  3. [Varies] Class of character that was created, in the form of "avatar.classes.ClassGender"
    * e.g. avatar.classes.FighterMale
  4. [6] Individual bytes signifying the character design choices made by the player:
    * [1] ??? (outside of player's control)
    * [1] ??? (outside of player's control)
    * [1] Face
    * [1] ??? (outside of player's control)
    * [1] Hair
    * [1] Hair color

## Sent by server


# GotCharacter
Used by both the client and server for transferring character info. The client will send its version of the packet first, which is followed by the server sending its version of the packet in response.

## Sent by client
Used to request character data.

Packet structure:
  1. ChannelType [0403]
    * No additional data

## Sent by server
Used to send the player's characters in serialized form.

The serialization process sends a character by sending representations of the different [programming] objects that combine to form the character. These objects (instances of programming classes) contain bits of information about the character being sent. The objects being serialized can contain other objects within them.

Objects contain certain information (can be thought of as metadata) that allows the client to recognize and process them. This information includes a version number (the version of the serialization scheme being used; 0x2D is the latest), a 'native class' (visually, the name before the '::' in the game client's symbols), and a 'GCobject' (which is believed to inherit from the native class). Often the native class and the GCobject will be the same thing.

Native classes can contain Nodes that hold information about the class. These nodes are native classes themselves, and need to be serialized as such (including GCobjects).

Similarly, GCobjects contain Properties that hold information as well (e.g. hair color). However, these Properties are not classes and do not need to be serialized as such. They usually have a 4-byte field for the value of the given Property.

In serialization version 2D, 4-byte hashes are used as identifiers for many different things (native classes, GCobjects, Nodes, etc.). The function in the game client that performs the hashing is the String::HashString function. The exact algorithm has not been identified or reconstructed in a high-level program, but hashes can be calculated by triggering the function with your desired string as a parameter, and observing the value in the EAX register before the function returns (this is the hash). The actual identifiers for these various things are the hashed version of their name (e.g. Hash(Player) maps to Player).

A class is serialized as follows (DFCInputStream::readObject):
  1. [1] Version (2D)
  2. [4] Native class identifier, little-endian
  3. [4] Unknown
  4. Unknown string (operator>>(DFCInputStream &,String &))
  4. [4] Number of nodes to read, little-endian (DFCNode::readObject)
    * Entire serialized node classes are inserted here
    * If nodes are included, add 00 after all nodes have been serialized
  5. [4] GCObject identifier, little-endian (GCObject::readObject)
  6. [4] GCObject property identifier, little-endian (GCObject::readObject)
    * This is all 0's if no properties (and disregard #8)
  7. [4] GCObject property value, little-endian (GCObject::readObject)
  * Repeat 7 and 8 for all properties

The class used to represent characters is the Player class, followed by an Avatar class. The Avatar class has different nodes that contain its properties: Modifiers, Manipulators, UnitBehavior, Skills, Equipment, and UnitContainer.

Putting everything together, here's what a packet looks like for sending a serialized character:
  1. [2] ChannelType (0403)
  2. [1] Number of characters being sent
  3. [4] Character ID, big-endian
  4. Serialized Player object
    1. Native class: Player
    2. GCObject: Player
  5. String of unknown purpose
  6. String of unknown purpose
  7. [4] Unknown
  7. [4] Unknown
  8. Serialized Avatar object
    1. Native class: Avatar
    2. 6 nodes
      * Modifiers
      * Manipulators
      * UnitBehavior
        * GCObject: DefaultBehaviorObject
      * Skills
      * Equipment
      * UnitContainer
    2. GCObject: FighterMale
      * Property: Skin
      * Property: Face
      * Property: FaceFeature
      * Property: Hair
      * Property: HairColor
      * Property: TotalWorldTime
      * Property: LastKnownQueueLevel
      * Property: HasBlingGnome
  9. [1] Unknown
  10. [1] Unknown (PlayerPreferences::ReadDataFromDisk)
  11. String: Difficulty setting (PlayerPreferences::ReadDataFromDisk)
    * Normal, Formidable, Extreme, Insane
  12. [1] Unknown (PlayerPreferences::ReadDataFromDisk)
  13. [1] Unknown (PlayerPreferences::ReadDataFromDisk)
  14. [4] Unknown (Player::readObject)

# Character creation
Used by the server to tell the client to enter the character creation screen.

Structure:
  1. [2] ChannelType (0404)
    * No additional data necessary (just send ChannelType)