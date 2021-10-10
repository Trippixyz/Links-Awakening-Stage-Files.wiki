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
|0x08  |4 per Unk0 Item|[Unk0 Items](https://github.com/Trippixyz/Links-Awakening-Stage-Files/wiki/LEB-File#unk0-itemcolor)|
|0x00  |4   |unknown(?)|

### Unk0 Item(Color?)
|Offset|Size|Description|
|------|----|-----------|
|0x00  |4   |unknown(RGBA Color?)|

## Unk1 Block
|Offset|Size|Description|
|------|----|-----------|
|0x00  |4   |Block Size|
|0x04  |4   |unknown(?)|
|0x08  |16 per Unk1Item|[Unk1 Items](https://github.com/Trippixyz/Links-Awakening-Stage-Files/wiki/LEB-File#unk1-item)|

### Unk1 Item(?)
|Offset|Size|Description|
|------|----|-----------|
|0x00  |16  |Unknown(?)|

## Unk2 Block
|Offset|Size|Description|
|------|----|-----------|
|0x00  |4   |Block Size|
|0x04  |4   |unknown(?)|
|0x08  |4 per Unk2Item|[Unk2 Items](https://github.com/Trippixyz/Links-Awakening-Stage-Files/wiki/LVB-File#unk2-item)|

### Unk2 Item(?)
|Offset|Size|Description|
|------|----|-----------|
|0x00  |4   |unknown(?)|