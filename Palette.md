## Transfert
To transfer your palette you must use `SNDK_memcopy`

- `SNDK_PALSPR0` - `SNDK_PALSPR7` For the sprite palettes.  
- `SNDK_PALBG0`  For the BG3 palettes.  
- `SNDK_PALBG1` - `SNDK_PALBG7` For the BG1 & BG2 palettes.  

Example:
```
SNDK_memcopy SNDK_PALSPR0,RANDI_PAL,0x20
```