The file format  for Ultima IV's dungeons is thankfully not very complicated. The programmers probably didn't want it to be.

* Each dungeon level is 64 bytes. There are 8 levels in a dungeon. The dungeons are 8x8 and squares are read from west to east, then north to south. 0x00 is open space, 0x10/20 are stairs, and 0xf0 is a wall. 0xd0-0xdf are rooms.
* Each dungeon room gets 128 bytes.
  * bytes 0-f are reserved for creating special passages. Each block of 4 bytes determines how to activate them.
    * byte 0 is the tile to change to. room.bmp will show which that is.
    * byte 1 is the tile location to step on. The high nibble is x (from upper left) and the low is y (from upper left).
    * byte 2 is a tile location that changes when you step on byte 1. If it is 0, nothing happens. The high nibble again is x, and the low is y.
    * byte 3 is another tile location like byte 2. Often it will be 0 when byte 2 isn't, since the game may only want to change one square.
  * bytes 10-1f are IDs of monsters in the room, with 0 being no monster
  * bytes 20-2f are X-coordinates of monsters, if present
  * bytes 30-3f are Y-coordinates of monsters, if present
  * bytes 40-4f are the x- and y- coordinates of your party approaching from the north. 40 is the avatar's x, and 48 is the avatar's y, from the upper left. 41/49 is for the person in slot #2, and so on.
  * 50-5f is for the east, 60-6f for the south, 70-7f for the west.
  * 80-f6 is for the 11x11 dungeon room itself, the tiles, again west to east then north to south.
  * f7-ff is the final 9 blank tiles.

Back [Home](Home).