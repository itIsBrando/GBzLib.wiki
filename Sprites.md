`sprite.asm` contains routines for OAM control.

*Note: this library requires `video.asm`*

List of routines:
 - [obj_init](#obj_init)
 - [obj_blit](#obj_blit)
 - [obj_set_tile](#obj_set_tile)
 — [obj_set_flag](#obj_set_flag)
 - [obj_move](#obj_move)

# obj_init
 - Initializes shadow OAM

**Parameters**: `None`

**Destroys**: `All`


# obj_blit
 - Copies sprites from shadow RAM to OAM.
 - Call this routine when you want your sprites to appear in OAM.
  - preferably during VBlank

**Parameters**: `None`

**Destroys**: `AF`, `B`, `DE`, `HL`


# obj_set_tile
 - Sets the tile number for a sprite.

**Parameters**: `A`-sprite number (0-39), `D`-tile number

**Destroys**: `AF`, `DE`, `HL`


# obj_set_tile
 - Sets the flag byte for a sprite.
@todo complete doc

**Parameters**: `A`-sprite number, `D`-flag

**Destroys**: `AF`, `DE`, `HL`


# obj_move
 - Sets the position of a sprite.
 - Remember that the top left position of a sprite is at coordinate (8, 16).

**Parameters**: `A`-sprite number, `H`-x, `L`-y

**Destroys**: `F`, `DE`, `HL`