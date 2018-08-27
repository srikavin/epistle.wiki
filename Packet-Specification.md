### Packet Format

The first 2 bytes are the packet signature, stored as a short.

The next 4 bytes are the frame length, stored as an integer.

The next x bytes are the frame.

The final byte is 0x2 (End of Packet).