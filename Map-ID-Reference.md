# Map ID Reference
In all the games, maps are assigned 4 byte IDs which are referenced in the files. These IDs are also in the form of mAA_BB_CC_DD, where AA represents the "area", BB represents the "block", "CC" is always 00 with the exception of Bloodborne's chalice dungeons, and "DD" is used for some game specific variations of specific maps (i.e. Bloodborne time of day or in DS1 is used to differentiate between DLC and non-DLC versions of Darkroot Garden).

Each game area (represented by mAA, or the first part of the map id) has a set of assets (pretty much all textures) that are shared by all the blocks in the area (i.e. m30_00_00_00 and m30_01_00_00 share textures). Each block, which belongs to an area, has unique 3D models, collisions, navmeshes, lights, and scripts. Each individual map has an "MSB" file, which defines the actual map layout and enemy placement for most of the games.

Below is a reference of all the maps for all the Souls games:

## Demon's Souls
* `m01`: The Nexus: **Stone Column**
* `m02`: Boletarian Palace: **Imperial Castle (or King's Castle)**
* `m03`: Shrine of Storms: **Old Fort**
* `m04`: Tower of Latria: **Prison Fortress (or Jail Castle)**
* `m05`: Valley of Defilement: **Filth (or Defilement)**
* `m06`: Stonefang Tunnel: **Mineshaft (or Mining Gallery)**
* `m07`: (Broken Archstone): **Northern Limit (or North Pole) (or Northern Boundary)**
* `m08`: Tutorial: **Tutorial (Fort Entrance, Fort, and Lava)**

## Dark Souls I
* `m10_00_00_00`: The Depths: **Castle Town 2**
* `m10_01_00_00`: Undead Burg/Parish: **Castle Town 1**
* `m10_02_00_00`: Firelink: **Base**
* `m11_00_00_00`: Painted World: **Northern Undead Asylum**
* `m12_00_00_00`: Darkroot Garden: **Black Forest Garden 1**
* `m12_01_00_00`: Darkroot Garden (DLC Version): **Black Forest Garden - Past**
* `m13_00_00_00`: Catacombs: **Catacombs**
* `m13_01_00_00`: Tomb of the Giants: **Giant Tomb**
* `m13_02_00_00`: Great Hollow: **Subterranean Lake of the Great Trees**
* `m14_00_00_00`: Blighttown: **Shadow Town 1**
* `m14_01_00_00`: Demon Ruins: **Ruined Capitol**
* `m15_00_00_00`: Sen's Fortress: **Royal Castle 1 - Booby Trapped Theme Park**
* `m15_01_00_00`: Anor Londo: **Royal Castle 2 - Royal Palace**
* `m16_00_00_00`: New Londo Ruins / Valley of Drakes: **Abyss**
* `m17_00_00_00`: Duke's Archives: **Crystal Tower**
* `m18_00_00_00`: Kiln of the First Flame: **Great Grave**
* `m18_01_00_00`: Northern Undead Asylum: **Tutorial**

## Dark Souls II
* `m10_02_00_00`: Things Betwixed: **The Petrified Forest**
* `m10_04_00_00`: Majula: **Madura**
* `m10_10_00_00`: Forest of Fallen Giants: **Fortress of Resistance**
* `m10_11_00_00`: **Shrine of Amana (Unused Old Version): **Fairy River Bank**
* `m10_14_00_00`: Brightstone Cove Tseldora: **Spider Town**
* `m10_15_00_00`: Aldia's Keep: **Dragon's Laboratory**
* `m10_16_00_00`: The Lost Bastille & Belfry Luna: **Castle Ruins**
* `m10_17_00_00`: Harvest Valley: **Coal Mining Village**
* `m10_18_00_00`: No-man's Wharf: **Underground Harbour**
* `m10_19_00_00`: Iron Keep & Belfry Sol: **Volcano Steelworks**
* `m10_21_00_00`: Drangleic Castle (Unused Old Version): **Rock Peak Castle**
* `m10_23_00_00`: Huntsman's Copse & Undead Purgatory: **Torture Place**
* `m10_24_00_00`: Unused Mausoleum Map (Would have replaced Undead Crypt)
* `m10_25_00_00`: The Gutter & Black Gulch: **D. Suki Village**
* `m10_27_00_00`: Dragon Aerie & Dragon Shrine: **Dragon's Festival Grounds**
* `m10_28_00_00`: Firelink Throne (Unused; Replaced with Throne of Want later in development): **Last Dungeon (Phonetic; "Rasutodanjon")**
* `m10_29_00_00`: Sub-Map between Majula and Shaded Woods: **Madura Path to Hollow Shadow Forest**
* `m10_30_00_00`: Sub-Map between Heide's Tower of Flame and No-man's Wharf: **Heide's Tower of Flame Path to Underground Harbour (Note: unlike the actual map name for Heide's Tower of Flame, this name includes the final version of the name, "Heide's Tower of Flame", implying it was added later in development)**
* `m10_31_00_00`: Heide's Tower of Flame: **Holy Shrine**
* `m10_32_00_00`: Shaded Woods & Shrine of Winter: **Forest of Anthropomorphic Beast-Men**
* `m10_33_00_00`: Doors of Pharros: **Underground Canyon**
* `m10_34_00_00`: Grave of Saints: **Sewers**
* `m20_03_00_00`: Unused Variation of Dark Chasm of Old**: **Dragon's House**
* `m20_10_00_00`: Memory of Vammar, Orro, and Jeigh: **Fortress of Resistance (Note: same name as Forest of Fallen Giants)**
* `m20_11_00_00`: Shrine of Amana: **Fairy River Bank**
* `m20_15_00_00`: Unused Variation of Aldia's Keep: **Dragon's Laboratory**
* `m20_21_00_00`: Drangleic Castle & Throne of Want: **Rock Peak Castle**
* `m20_24_00_00`: Undead Crypt: **Sunken Castle**
* `m20_26_00_00`: Dragon Memories: **Memory of the Ancient Dragon**
* `m20_27_00_00`: Unused Variation of Dragon Aerie & Dragon Shrine: **Dragon's Festival Grounds**
* `m20_62_00_00`: Completely Deleted Map (Only the ID remains)
* `m20_63_00_00`: Completely Deleted Map (Only the ID remains)
* `m40_03_00_00`: Dark Chasm of Old: **Dragon's House**
* `m40_50_00_00`: Unused Abyss Map 1: **Abyss 1**
* `m40_51_00_00`: Unused Abyss Map 2: **Abyss 2**
* `m40_52_00_00`: Unused Abyss Map 3: **Abyss 3**
* `m50_35_00_00`: Entire Crown of the Sunken King DLC: **Underground Map**
* `m50_36_00_00`: Entire Crown of the Old Iron King DLC: **Ash Map**
* `m50_37_00_00`: Entire Crown of the Ivory King DLC: **Ice Map**
* `m50_38_00_00`: Memory of Vendrick: **Memory of Vankrod (Note: This is Vendrick's internal name)**

## Bloodborne
* `m21_00_00_00`: Hunter's Dream: **Base**
* `m21_01_00_00`: Abandoned Old Workshop: **Base (True Version)**
* `m22_00_00_00`: Hemwick Charnel Lane: **Cemetary Town**
* `m23_00_00_00`: Old Yharnam: **Ruins** 
* `m24_00_00_00`: Cathedral Ward: **Cathedral City A**
* `m24_01_00_00`: Central Yharnam, Iosefka's Clinic: **Cathedral City B**
* `m24_02_00_00`: Upper Cathedral Ward, Healing Church Workshop, Altar of Despair: **Cathedral City C**
* `m25_00_00_00`: Forsaken Castle Cainhurst: **Old Castle**
* `m26_00_00_00`: Nightmare of Mensis: **Trap Road [*"Torappurōdo"*]**
* `m27_00_00_00`: Forbidden Woods: **Forest**
* `m28_00_00_00`: Yahar'gul, Unseen Village: **Road of Sacrifices**
* `m29_XX_XX_XX`: (All Chalice Dungeons): **Dungeon**
* `m32_00_00_00`: Byrgenwerth, Lecture Building, Moonside Lake: **University**
* `m33_00_00_00`: Nightmare Frontier: **Hometown**
* `m34_00_00_00`: Hunter's Nightmare: **DLC Cathedral City D**
* `m35_00_00_00`: Research Hall: **DLC Clocktower**
* `m36_00_00_00`: Fishing Hamlet: **DLC Fishing Village**

## Dark Souls III
* `m30_00_00_00`: High Wall of Lothric: **Eclipsed Royal Castle 1**                 
* `m30_01_00_00`: Lothric Castle, Consumed King's Garden: **Eclipsed Royal Castle 2**
* `m34_01_00_00`: Grand Archives: **Eclipsed Royal Castle 3**
* `m31_00_00_00`: Undead Settlement: **Spire Town**
* `m32_00_00_00`: Archdragon Peak: **Bridge**
* `m33_00_00_00`: Road of Sacrifices, Farron Keep: **Poison Swamp Forest**
* `m35_00_00_00`: Cathedral of the Deep: **Shrine Church**
* `m37_00_00_00`: Irithyll of the Boreal Valley, Anor Londo: **Anor Ruins**
* `m38_00_00_00`: Catacombs of Carthus, Smouldering Lake: **Dungeon**
* `m39_00_00_00`: Irithyll Dungeon, Profaned Capital **Dungeon**
* `m40_00_00_00`: Cemetary of Ash, Firelink Shrine, and Untended Graves: **Base**
* `m41_00_00_00`: Kiln of the First Flame, Flameless Shrine: **Last Boss Area**
* `m45_00_00_00`: Painted World of Ariandel: **DLC - Painting Realm**
* `m46_00_00_00`: Arena - Grand Roof: **DLC - Arena 1 - Royal Castle 3**
* `m47_00_00_00`: Arena - Kiln of Flame: **DLC - Arena 2 - Last Boss Area**
* `m50_00_00_00`: Dreg Heap: **DLC - DLC2 First Half**
* `m51_00_00_00`: The Ringed City: **DLC - DLC2 Second Half**
* `m51_01_00_00`: Filianore's Rest: **DLC - DLC2 Second Half - Last Boss Area**
* `m53_00_00_00`: Arena - Dragon Ruins: **DLC - Arena 3**
* `m54_00_00_00`: Arena - Round Plaza: **DLC - Arena 4**

## Sekiro
* `m10_00_00_00`: Hirata Estate
* `m11_00_00_00`: Ashina Outskirts
* `m11_01_00_00`: Ashina Castle
* `m11_02_00_00`: Ashina Reservoir
* `m13_00_00_00`: Abandoned Dungeon
* `m15_00_00_00`: Mibu Village
* `m17_00_00_00`: Sunken Valley
* `m20_00_00_00`: Senpou Temple, Mt. Kongo
* `m25_00_00_00`: Fountainhead Palace