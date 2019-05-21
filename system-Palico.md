# Table of Contents
* [Palico](#palico)
  * [Bias](#bias-0x25)
  * [Target](#target-0x27)
  * [Support Move RNG](#support-move-rng-0x54)
  * [Skill RNG](#skill-rng-0x56)
  * [Status](#status-0xe0)
  * [Training](#training-0xe1)
  * [Job](#job-0xe2)
  * [Prowler](#prowler-0xe3)
  * [Scout ID](#scout-id-0x5c)

# Palico

Offset (Hex)|Size|Description
------------|----|-----------
000|32|Name
020|4|EXP
024|1|Level
025|1|[Bias](#bias-0x25)
026|1|Enthusiasm
027|1|[Target](#target-0x27)
028|8|Equipped [Support Move](system-support-move) 1-8
030|8|Equipped [Skill](system-palico-skill) 1-8
038|16|[Support Move](system-support-move) Move 1-16
048|12|[Skill](system-palico-skill) 1-12
054|2|[Support Move RNG](#support-move-rng-0x54)
056|2|[Skill RNG](#skill-rng-0x56)
058|4|Original owner's ID (first half of Guild Card ID)
05C|3|[Scout ID](#scout-id-0x5c)
05F|1|Palico ID
060|60|Greeting
09C|32|Namegiver
0BC|32|Last Master
0DC|4|Unknown
0E0|1|[Status](#status-0xe0)
0E1|1|[Training](#training-0xe1)
0E2|1|[Current job](#job-0xe2)
0E3|1|[Prowler](#prowler-0xe3)
0E4|42|Unknown
10E|1|Unknown
10F|1|Voice
110|1|Eye
111|1|Clothing
112|2|Unknown
114|1|Coat
115|1|Ears
116|1|Tails
117|3|Unknown
11A|4|Coat RGBA value
11E|4|Right Eye RGBA Value
122|4|Left Eye RGBA Value
126|4|Vest/Apron RGBA Value
12A|20|Unused color values (RGBA - always sets of 00 00 00 FF)
13E|6|Unknown

### Bias (0x25)
Byte|Bias
----|----
0|Charisma
1|Fighting
2|Protection
3|Assist
4|Healing
5|Bombing
6|Gathering
7|Beast

### Status (0xE0)
Byte|Status
----|------
0|Not hired
32|Standby (not doing anything)
33|Selected Palico 1
34|Selected Palico 2
40|Meownster Hunter
160|DLC standby
161|DLC standby (duplicate?)
162|DLC selected Palico 1
163|DLC selected Palico 2
168|DLC Meownster Hunter

DLC Palico status trend appears to be the regular value + 128.

### Training (0xE1)
Byte|Training
----|--------
0|?
5|?
21|?

### Job (0xE2)
Byte|Job
----|---
0|No special job
8|Ordering items
16|Dojo

### Prowler (0xE3)
Byte|Prowler
----|-------
0|Not selected as Prowler
1|Selected as Prowler

### Support Move RNG (0x54)
Charisma Palico Support Move RNGs come with one extra 'C' move. There is also a Charisma-only RNG: ABBB.

Hex|RNG|Charisma?
---|---|---------
0x000E|CCCCCCCC
0x010C|BBCCCC
0x020B|BBBCC
0x030A|BBBB
0x040C|ACCCCC
0x050B|ABCCC
0x060A|ABBC
0x000F|CCCCCCCCC|Y
0x010D|BBCCCCC|Y
0x020C|BBBCCC|Y
0x030B|BBBBC|Y
0x040D|ACCCCCC|Y
0x050C|ABCCCC|Y
0x060B|ABBCC|Y
0x0709|ABBB|Y

### Skill RNG (0x56)
Hex|RNG
---|---
0x000C|CCCCCCCC
0x010A|BBCCCC
0x0209|BBBCC
0x0308|BBBB
0x040A|ACCCCC
0x0509|ABCCC
0x0608|ABBC
0x0708|AACC
0x0807|AAB

### Scout ID (0x5C)
:warning: **This is purely speculation.** :warning: 

This number appears to be related to when the Palico was hired and possibly the scout settings used. It is the same for all Palicoes hired at the same time from any village, but changes after a quest is run. Set to `000000` for DLC Palicoes.

Possible contributors to this number might be number of quests completed, scout settings (target, appearance, etc.), and level of Palicoes that can be scouted.