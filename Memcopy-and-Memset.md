## SNDK_memcopy
To transfer your data ROM to RAM  

`uint16 ram_addr` the address in VRAM (0x0000-0x8000, the real address is multiplied by two, so you have 64 KiB).  
`label` the label of your data.  
`uint16 size` the number of bytes to be transferred.  



Example:
```
SNDK_SendVRAM 0x4000,DATA_FONT_SNDK_S,0x400
```
