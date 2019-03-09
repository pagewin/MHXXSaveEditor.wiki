## Guild Card

Offset (Hex)|Size|Description
------------|----|-----------
0000|12|Name (UTF-16) (if full-width forms or mixed forms) [Reference](https://en.wikipedia.org/wiki/Halfwidth_and_fullwidth_forms)
000C|12|Name extend (UTF-16) (if half-width only) [Reference](https://en.wikipedia.org/wiki/Halfwidth_and_fullwidth_forms)
0018|1|Weapon type
0019|1|Voice
001A|1|Eye color
001B|1|Clothing
001C|1|Gender
001D|1|Hunting style
001E|1|Hairstyle
001F|1|Face
0020|1|Features
0021|3|Unknown
0024|4|Chest armor pigment
0028|4|Arms armor pigment
002C|4|Waist armor pigment
0030|4|Legs armor pigment
0034|4|Head armor pigment
0038|4|Skin color
003C|4|Hair color
0040|4|Features color
0044|4|Clothing color
0048|320|Unknown
0188|580|[Prowler](#palico)
03CC|580|First [Palico](#palico)
0610|580|Second [Palico](#palico)
0854|10|Unknown
085E|2|Total completed Village (Low) quests
0860|2|Total completed Village (High) quests
0862|2|Total completed Hub (Low) quests
0864|2|Total completed Hub (High) quests
0866|2|Total completed G Rank quests
0868|2|Total completed Special Permit quests
086A|2|Total completed Arena quests
086C|44|Unknown
08B0|8|Guild Card ID
08B8|2|Unknown
08BA|30|Village Weapons Usage (15 Weapons, 2 bytes each)
08D8|30|Hub Weapon Usage (15 Weapons, 2 bytes each)
08F6|30|Arena Weapon Usage (15 Weapons, 2 bytes each)
0914|4|Play Time
0918|160|[Hunting Log](#hunting-log) 1
...|...|...
0EB8|160|[Hunting Log](#hunting-log) 10
0F58|716|Monster Hunts ?
1224|342|Arena Quest best time data (4 bytes per entry, 5 entries per quest, 10 quests)
137A|??|Unknown

## Palico

Offset (Hex)|Size|Description
------------|----|-----------
000|12|Name (UTF-16)
012|12|Unknown
024|4|Coat RGBA value
028|4|Right Eye RGBA Value
02C|4|Left Eye RGBA Value
030|4|Vest/Apron RGBA Value
034|20|Unused color values (RGBA - always sets of 00 00 00 FF)
04C|4|Experience
050|1|Level
051|1|Bias
052|1|Enthusiasm
053|1|Target
054|8|Equipped Support Move 1-8
05C|8|Equipped Skill 1-8
064|16|Support Move 1-16
074|12|Skill 1-12
080|2|Support Move RNG
082|2|Skill RNG
084|4|Original owner's ID (first half of Guild Card ID)
088|3|Bias-specific ID (has no effect on legality)
08B|1|Palico ID (always 0?)
08C|60|Greeting
0C8|32|Name Giver
0E8|32|Previous Master
108|288?|Unknown

## Hunting Log

Offset (Hex)|Size|Description
------------|----|-----------
00|6|Unknown
06|2|Time taken to complete?
08|32|Title of the quest
28|28|Unknown (Time? Rare Reward? Size Record?)
44|22|Unknown (First Character) (UTF-16 Name @00)
5A|16|Second Hunter Name (UTF-16)
6A|6|Second Hunter Terminator (90 D9 FF 0F 28 7E)
70|16|Third Hunter Name (UTF-16)
80|6|Third Hunter Terminator (90 D9 FF 0F 28 7E)
86|16|Fourth Hunter Name (UTF-16)
96|6|Fourth Hunter Terminator (90\|00 D9\|00 FF 0F 28 7E)
9C|1|First Hunter Weapon Type
9D|1|Second Hunter Weapon Type
9E|1|Third Hunter Weapon Type
9F|1|Fourth Hunter Weapon Type