# Chardev Profile Interface

This page describes the chardev profile interface and the representation of character profiles. Each character profile consists of the actual character and additional meta data. As chardev is written in JavaScript with a PHP/mySQL back-end, data is represented using JSON.

## Character representation

The character itself is basically an array. In the following a path notation is used, where 0/ is the first index of the profile array and 1/2 the third index of the array that itself is stored at the second index of the profile array.

```none
0/       Basic information  
0/0/     Name  
0/1/     Description  
0/2/     Character race id or 0 if none  
0/3/     Character class id or 0 if none  
0/4/     Level  
0/5/     Shapeform, ref to Shapeform table  
0/6/     Presence, ref to Spell table  

1/       Items
1/i/     Item in slot i  
1/i/0/   Item ID, ref to Item table  
1/i/1/   Gem in first socket, ItemID, ref to Item table  
1/i/2/   Gem in first socket, ItemID, ref to Item table  
1/i/3/   Gem in first socket, ItemID, ref to Item table  
1/i/4/   Enchant, ref to SpellItemEnchantment table  

1/i/5/   Reforging  
1/i/5/1/ Reduced Stat  
1/i/5/2/ Added Stat  

1/i/6/   Selected random enchantment, ref to ItemRandomProperties if positive 
         or to ItemRandomSuffix if negative  

1/i/7/   List of additional enchants (e.g. Engineering)  
1/i/7/j/ Enchant, ref to SpellItemEnchantment table

1/i/8    [Optional] Upgrade level, assume 0 if not set (Added: 20.02.2013)

2/       Talent point distribution  

3/       Glyphs  
3/i/     Glyph ref to GlyphProperties  

4/       Selected specialisation

5/       Primary professions  
5/1      First primary profession, ref to SkillLine  
5/2      Second primary profession, ref to SkillLine  

6/       Buffs  
6/i/     Buff  
6/i/1    Applied spell, ref to Spell  
6/i/2    Stacks  
```

## How to retrieve character profiles
Send a HTTP GET Request to `http://chardev.org/api/profile.php?id=PROFILEID`, where PROFILEID is the numeric identifier of the profile you want to retrieve.