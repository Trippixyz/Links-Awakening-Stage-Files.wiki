# LEB File

## File Header
|Offset|Size|Description|
|------|----|-----------|
|0x00  |2   |Magic Number (0x3D01)|

## Unk0 Block
|Offset|Size|Description|
|------|----|-----------|
|0x02  |2   |Number Of Unk0 Items|
|0x04  |4   |unknown(?)|
|0x08  |4 per Unk0 Item| Unk0 Items|

After that Unk0 follows:

## Unk0 Item(Color?)
|Offset|Size|Description|
|------|----|-----------|
|0x00  |4   |Unknown Purpose(RGBA Color?)|