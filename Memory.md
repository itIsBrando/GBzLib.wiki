`memory.asm` contains routines for block memory management.

List of routines:
 - [memcpy](#memcpy)
 - [memset](#memset)

# memcpy
 - Block copies data from `HL` to `DE`

**Parameters**: `HL` - source destination, `DE` - destination pointer, `BC` - size of data in bytes

**Destroys**: `All`


# memset
 - Fills a block of data with the value in `A`

**Parameters**: `A` - byte, `HL` - designation pointer, `BC` - size of data in bytes

**Destroys**: `AF`, `BC`, `D`, `HL`