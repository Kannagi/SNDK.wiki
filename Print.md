## SNDK_Print
The function displays text on a multi-line.

## SNDK_PrintLine
The function displays text on a single line.

- `uint16  adr` text address.
- `uint8  bank` text bank.
- `uint16 posx` position in x *8 pixels.
- `uint16 posy` position in y *8 pixels.
- `uint8   pal` palette used.

## SNDK_PrintChar
The function write one character

## SNDK_PrintLineFill
The function filled x characters

## SNDK_PrintLineErase
The function delete a certain number of characters.

- `uint16 posx` position in x *8 pixels.
- `uint16 posy` position in y *8 pixels.
- `uint8 nchar` delete x character.

## SNDK_PrintNumber8
The function displays an 8-bit number.

## SNDK_PrintNumber16
The function displays an 16-bit number.

## SNDK_PrintHexa8
The function displays an 8-bit hexadecimal number.

## SNDK_PrintHexa16
The function displays an 16-bit hexadecimal number.

## SNDK_PrintDec2
The function displays an 8-bit decimal number.

## SNDK_PrintDec4
The function displays an 16-bit decimal number.

## SNDK_PrintDec8
The function displays an 32-bit decimal number.

- `uint16 number` number.
- `uint16 posx` position in x *8 pixels.
- `uint16 posy` position in y *8 pixels.
- `uint8   pal` palette used.

## Define for pal

`SNDK_FONTPAL0` `SNDK_FONTPAL1` `SNDK_FONTPAL2` `SNDK_FONTPAL3` 