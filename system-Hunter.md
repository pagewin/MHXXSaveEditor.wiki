## Character

Offset (Hex)|Size|Description
------------|----|-----------
00000|32|Name
00020|4|Play time
00024|4|Funds
00028|2|Hunter Rank
0002A|1|Unknown
0002B|1|Unknown
0002C|2|Hunter Art 1
0002E|2|Hunter Art 2
00030|2|Hunter Art 3
00032|526|Unknown
00240|1|Weapon type
00241|1|Voice
00242|1|Eye color
00243|1|Clothing
00244|1|Gender
00245|1|Hunting style
00246|1|Hairstyle
00247|1|Face
00248|1|Features
00249|17|Unknown
00260|4|Skin color
00264|4|Hair color
00268|4|Features color
0026C|4|Clothing color
00270|4|Unknown
00278|5,463|[Item](#items) box slots 1-2300 (actual size is 5462.5, 19bits for each item)
017CF|4,156|Unknown
0280B|4|HR points
0280F|4|Funds
02813|4|Unknown
02817|4|Academy points
0281B|4|Bherna points
0281F|4|Kokoto points
02823|4|Pokke points
02827|4|Yukumo points
0282B|13,947|Unknown
05EA6|274|Monster Hunts (Kills)
05FB8|274|Monster Hunts (Captures)
060CA|548|Monster Sizes/Crown Sizes (4 bytes per monster)
062EE|36|[Equipment](MHXX-Equipment-Structure) box slot 1
...|...|...
17C0A|36|[Equipment](MHXX-Equipment-Structure) box slot 2000
17C2E|36|[Palico equipment](MHXX-Equipment-Structure) box slot 1
...|...|...
208AA|36|[Palico equipment](MHXX-Equipment-Structure) box slot 1000
208CE|7101|Unknown
2248B|4|Play time
2248F|5,816|Unknown
23B47|1|Weapon type
23B48|1|Voice
23B49|1|Eye color
23B4A|1|Clothing
23B4B|1|Gender
23B4C|1|Hunting style
23B4D|1|Hairstyle
23B4E|1|Face
23B4F|1|Features
23B50|17|Unknown
23B67|4|Skin color
23B6B|4|Hair color
23B6F|4|Features color
23B73|4|Clothing color
23B77|6|Unknown
23B7D|32|Name
23B9D|25|Unknown
23BB6|324|[Palico](system-Palico) 1
...|...|...
2A4C2|324|[Palico](system-Palico) 60
2A606|641,975|Unknown
C71BD|4,984?|[Player Guild Card](MHXX-Guild-Card-Structure)
11D629|60|Shout out 1
...|...|...
11E12D|60|Shout out 48
11E169|60|Automatic shout out 1
...|...|...
11E781|60|Automatic shout out 27

## Items

Item lists are bit packed with each item being 19 bits long. The 12 low bits are the item ID and the 7 high bits are the item count.