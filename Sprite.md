## SNDK_Sprite_SetOAM
Allows to initialize the OAM address (from 0 to 127)

```
call SNDK_Sprite_SetOAM: 64
```

## SNDK_SpriteDraw
Draw Sprite

`uint16 position.x` The X position  
`uint8  position.y` The Y position  
`uint8  tile` tile use  
`uint8 attribute` attribute (palette, flip, priority, tile)  
`uint8 flag` flag (for OAM High, prio, x enable)  

## SNDK_SpriteDrawMeta2x2
Draw a 2x2 meta-sprite

`uint16 position.x` The X position  
`uint8  position.y` The Y position  
`uint8  tile` tile use  
`uint8 attribute` attribute (palette, flip, priority, tile)  
`uint8 flag` flag (for OAM High, prio, x enable)  

### Attribute

- `OAM_YFLIP`
- `OAM_XFLIP`
- `OAM_PRIO0`
- `OAM_PRIO1`
- `OAM_PRIO2`
- `OAM_PRIO3`
- `OAM_PAL0`
- `OAM_PAL1`
- `OAM_PAL2`
- `OAM_PAL3`
- `OAM_PAL4`
- `OAM_PAL5`
- `OAM_PAL6`
- `OAM_PAL7`
- `OAM_TILE`

### Flag
- large size : 0x2, 0x8, 0x20, 0x80
- x enable   : 0x1, 0x4, 0x10, 0x40