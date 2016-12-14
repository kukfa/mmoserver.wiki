This page keeps track of the different packet types that have been discovered in the game client. Documentation for the actual usage of these packets (e.g. character selection, zone loading...) can be found on other pages.

# Packet Structures
So far, there are 4 different structures used to send a packet. 3 of these involve compressing the packet data with Zlib at the default compression level.

## Zlib Packet 1
ZlibPacket1 packets are structured as follows:
  1. [1] Packet type
  2. [3] Unknown data
  3. [4] Compressed size of packet data + 4 (little-endian)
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
  2. [3] Unknown data
  3. [4] Compressed size of packet data + 7 (little-endian)
  4. [3] Unknown data
  5. [4] Uncompressed size of packet data (little-endian)
  6. [Variable] Zlib-compressed packet data

## Packet 4
Packet 4 is uncompressed, and is structured as follows:
  1. [1] Packet type
  2. [3] Unknown data
  3. [4] Length of data (little-endian)
  4. [Variable] Packet data