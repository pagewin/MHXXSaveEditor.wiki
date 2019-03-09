## Weapons

Offset (Hex)|Size|Description
------------|----|-----------
0000|2 |Equipment [Type and Level](#equipment-type--level)
0002|2 |Equipment ID
0004|2 |Unknown
0006|2 |Decoration 1
0008|2 |Decoration 2
000A|2 |Decoration 3
000C|24|Unknown

## Insect Glaive

Offset (Hex)|Size|Description
------------|----|-----------
0000|2 |Equipment [Type and Level](#equipment-type--level)
0002|2 |Equipment ID
0004|2 |Unknown
0006|2 |Decoration 1
0008|2 |Decoration 2
000A|2 |Decoration 3
000C|1 |Kinsect Type
000D|1 |Kinsect Level
000E|1 |Power Level
000F|1 |Weight Level
0010|1 |Speed Level
0011|1 |Fire Level
0012|1 |Water Level
0013|1 |Thunder Level
0014|1 |Ice Level
0015|1 |Dragon Level
0016|2 |Unknown
0018|1 |Power EXP
0019|1 |Weight EXP
001A|1 |Speed EXP
001B|1 |Unknown
001C|1 |Fire EXP
001D|1 |Water EXP
001E|1 |Thunder EXP
001F|1 |Ice EXP
0020|1 |Dragon EXP
0021|3 |Unknown

## Armor

Offset (Hex)|Size|Description
------------|----|-----------
0000|2 |Equipment [Type and Level](#equipment-type--level)
0002|2 |Equipment ID
0004|2 |Transmogrify Equipment ID
0006|2 |Decoration 1
0008|2 |Decoration 2
000A|2 |Decoration 3
000C|24|Unknown

## Talismans

Offset (Hex)|Size|Description
------------|----|-----------
0000|2 |Equipment [Type and Level](#equipment-type--level)
0002|2 |Equipment ID
0004|2 |Unknown
0006|2 |Decoration 1
0008|2 |Decoration 2
000A|2 |Decoration 3
000C|1 |Skill 1 ID
000D|1 |Skill 2 ID
000E|1 |Skill 1 Level
000F|1 |Skill 2 Level
0010|1 |Slots
0011|1 |Unknown
0012|1 |Grade ID (Rarity Group)
0013|18|Unknown

## Palico Equipment

Offset (Hex)|Size|Description
------------|----|-----------
0000|2 |Equipment Type (May also contain level, but unlikely for Palico equipment, thus level can be ignored)
0002|2 |Equipment ID
0004|2 |Transmogrify Equipment ID
0006|31|Unknown

## Equipment Type & Level

Equipment type and level is packed together in 2 bytes.
First 6 bits = transmog equip level 
Following second 5 bits = actual equip level
Last 5 bits = equip type.