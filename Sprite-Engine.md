## SNDK_SpriteEngine
Manage sprites and their animation automatically

- `uint16 oam` OAM address
- `uint16   n` Number of sprites (multiple of two and 16 maximum)
- `uint8 ndma` DMA transfer per frame (0, 1 or 2)

```
call SNDK_SpriteEngine: 0,8,2