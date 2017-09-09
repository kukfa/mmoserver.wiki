This page is an overview of the custom protocol used to communicate with the game server. Documentation for the actual use cases of these packets (e.g. character selection, zone loading...) can be found on other pages.

# Packet structure
So far, there are 4 different structures used to send a packet. 3 of these involve compressing the packet data with Zlib at the default compression level.
*Note: there is still some uncertainty in the packet structures -- these are being actively reverse engineered, and are subject to change.*

## Zlib Packet 1
ZlibPacket1 packets are structured as follows:
  1. [1] Packet type
  2. [3] DFCMessage destination address
  3. [4] Compressed size of packet data + 12 (little-endian)
  4. [3] DFCMessage source address
  5. [5] ??
  4. [4] Uncompressed size of packet data (little-endian)
  5. [Variable] Zlib-compressed packet data

## Zlib Packet 2
ZlibPacket2 packets are structured as follows:
  1. [1] Packet type
  2. [3] Unknown data
  3. [4] Compressed size of packet data + 4 (little-endian)
  4. [Variable] Zlib-compressed packet data
  5. [4] Uncompressed size of packet data (little-endian)

## Zlib Packet 3
ZlibPacket3 packets are structured as follows:
  1. [1] Packet type
  2. [3] DFCMessage destination address
  3. [4] Compressed size of packet data + 7 (little-endian)
  4. [3] DFCMessage source address
  5. [4] Uncompressed size of packet data (little-endian)
  6. [Variable] Zlib-compressed packet data

## Uncompressed
This packet format does not use compression, and is structured as follows:
  1. [1] Packet type
  2. [3] DFCMessage destination address
  3. [4] Length of data (little-endian)
  4. [Variable] Packet data


# Packet Types
The following packet types have been discovered in the game client:

## Type 01
TODO

## Type 02
Uses Packet4

Valid ChannelTypes:
  * 03: UserManagerClient
    * Followed by 00: Connected
    * Followed by 01: Rosters
    * Followed by 02: AddContact
    * Followed by 03: RemoveContact
    * Followed by 04: AddIgnore
    * Followed by 05: RemoveIgnore
    * Followed by 06: RosterNotify
    * Followed by 07: RosterPropertyChanged
    * Followed by 08: RostersWritable
    * Followed by 09: Users
    * Followed by 0A: UserListEvent
    * Followed by 0B: FriendsPublicity
  * 04: CharacterManagerClient
    * Followed by 00: Connected
    * Followed by 01: Disconnected
    * Followed by 02: CharacterCreated
    * Followed by 03: GotCharacter
    * Followed by 04: Character Creation
    * Followed by 05: Select Character
  * 06: ChatClient
  * 07: ClientEntityManager
    * Followed by 01: EntityCreate
    * Followed by 02: EntityInit
    * Followed by 03: EntityUpdate
    * Followed by 05: EntityRemove
    * Followed by 06: End packet
    * Followed by 07: Error?
    * Followed by 08: EntityCreateInit
    * Followed by 0c: RandomSeed
    * Followed by 0d: Interval
    * Followed by 14: Reset
    * Followed by 15: ClearEntityManager
    * Followed by 1e: ClearSubEntities
    * Followed by 1f: InitSubEntities
    * Followed by 20: InitSubEntity
    * Followed by 32: ComponentCreate
    * Followed by 33: ComponentInit
    * Followed by 35: ComponentUpdate
    * Followed by 36: UpdateComponent
    * Followed by 46: Connected
  * 09: GroupClient
    * Followed by 30: Connected
    * Followed by 32: Invitation
    * Followed by 33: Unvitation
    * Followed by 34: InviteResult
    * Followed by 35: UserChangedGroup
    * Followed by 42: AddUser
    * Followed by 43: RemoveUser
    * Followed by 44: SetLeader
    * Followed by 45: ChangedUserLevel
    * Followed by 47: ChangedDesiredPublicity
    * Followed by 48: ChangedFindMode
    * Followed by 49: MemberDisconnected
    * Followed by 4A: MemberReconnected
    * Followed by 4B: MemberHealthManaChange
    * Followed by 4C: UserChangedZone
    * Followed by 4D: ChangedInviteMode
    * Followed by 4E: ChangedPVPStatus
    * Followed by 4F: ReadPVPDuelStatus
    * Followed by 50: JoinTalkbackGroup
    * Followed by 51: EnterPVPZoneBailed
    * Followed by 52: EnterPVPQueueYellow
    * Followed by 53: AutoJoinError
    * Followed by 54: EnterPVPQueueDisconnected
    * Followed by 55: MonsterDifficultySet
    * Followed by 56: Error (can't goto player)
    * Followed by 57: Nothing
  * 0a: TradeRequested
  * 0d: ZoneClient
    * Followed by 00: Connected
    * Followed by 01: Ready
    * Followed by 02: Disconnected
    * Followed by 05: InstanceCount
  * 0f: PosseClient

Structure:
  1. [3] "Numbering" bytes
    * In the log file, a certain numbering scheme is used (e.g. 1.50)
      * Example: "DFCMessageClient::processConnected Client(1.50) is now connected."
    * The first byte is the number before the period
    * The second and third bytes are the number after the period, in little-endian order
  2. [1] ChannelType
  3. [Variable] Channel data

## Type 04
Uses Packet4

Structure:
  * ???

## Type 06
Uses Packet4

Structure:
  * ???

## Type 08
Uses ZlibPacket1

Structure:
  * ???

## Type 0a
Uses ZlibPacket3

Valid ChannelTypes:
  * 03: Unknown
  * 04: Unknown
  * 06: Unknown
  * 07: Unknown
  * 09: Unknown
  * 0a: TradeRequested
  * 0d: Load into zone

Structure:
  1. [1] ChannelType
  2. [Variable] Channel data

## Type 0c
Uses ZlibPacket2

Structure:
  * ???

## Type 0e
Uses ZlibPacket1

Structure:
  * ???

## Type 10
Uses Packet4

Structure:
  * ???

## Type 12
Uses ZlibPacket2

Structure:
  * ???

## Type 14
Uses ZlibPacket2

Structure:
  * ???

## Type 16
Uses ZlibPacket2

Structure:
  * ???

## Type 18
Uses ZlibPacket1

Structure:
  * ???

## Type 1a
Uses ZlibPacket3

Valid ChannelTypes:
  * 04: Unknown
  * 06: ChatClient
  * 07: ClientEntityManager
  * 09: Unknown
  * 0a: TradeRequested
  * 0d: Load into zone
  * 0f: Unknown

Structure:
  1. [1] ChannelType
  2. [Variable] Channel data