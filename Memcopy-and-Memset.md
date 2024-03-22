## SNDK_memcopy
To transfer your data ROM to RAM  

`ram_addr` the address in RAM.  
`label` the label of your data (ROM).  
`uint16 size` the number of bytes to be transferred.  

Example:
```
SNDK_memcopy SNDK_PALSPR0,RANDI_PAL,0x20
```


## SNDK_memset
Filled a value in RAM  .

`ram_addr` the address in RAM.  
`label` the label of your data value (ROM).  
`uint16 size` the number of bytes to be transferred.  

Example:
```
SNDK_memcopy BUFFER,DATA_SET,0x200

DATA_SET:
.data.b 0x05
```
