## SNDK_AddDec
Add two decimal numbers

```
SNDK_AddDec var,0x13
result = acc
```

## SNDK_SubDec
Subtract two decimal numbers

```
SNDK_SubDec var,0x13 //number 13
result = acc
```

## SNDK_AddDec2
Add two decimal numbers ( 2 x 16 bits)

```
MODE16
SNDK_AddDec2 var,0x1300,0x1200 //number 13001200
result = acc 
//and var
MODE8
```

## SNDK_SubDec2
Subtract two decimal numbers ( 2 x 16 bits)

```
MODE16
SNDK_SubDec2 var,0x1300,0x1200 //number 13001200
result = acc 
//and var
MODE8
```