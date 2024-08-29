## SNDK_LoadBG
Loads a map automatically

`uint16 nmap` number map  
`uint16 positionx` initialize map in position x  
`uint16 positiony` initialize map in position y

Example:
```
call SNDK_LoadBG:1,100,100
```
### SNDK_MAPLIST

## SNDK_LimiteBG
Allows to limit the map BG1 or BG 2 automatically

Example:
```
call SNDK_LimiteBG1:
call SNDK_LimiteBG2:
```

## SNDK_ScrollMultiBG
Allows horizontal and/or vertical scrolling

`uint16 flag` indicate which scrolling you want to activate.  
The flags are: `SNDK_BG1SV` `SNDK_BG1SH` `SNDK_BG2SV` `SNDK_BG2SH`  

Example:
```
call SNDK_ScrollMultiBG: (SNDK_BG1SV | SNDK_BG1SH)
```