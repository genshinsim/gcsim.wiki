# Characters

Please see Discord readme channel for latest update on which characters are not yet implemented.

## Statuses

Statuses are tags that can be conditioned upon on the action list. The are referenced by `.status.<status name>` The following are valid statuses:

| character | status | description |
| --- | --- | --- |
| Albedo | `albedoc2` | Albedo C2 remaining duration |
| Beidou | `beidouc4` | Beidou C4 (active effect) remaining duration |
| Beidou | `beidoua4` | Beidou A4 (active effect) remaining duration |
| Beidou | `beidouburst` | Beidou burst (active effect) remaining duration |
| Bennett | `btburst` | Bennett burst (active effect) remaining duration |
| Chongyun | `chongyunfield` | Chongyun skill field duration |
| Diluc | `dilucc4` | Diluc C4 duration |
| Diluc | `dilucq` | Diluc C4 duration |
| Diona| `dionaburst` | Diona burst (active effect) remaining duration |
| Eula | `eulaq` | Eula burst active duration; if > 0, then her burst is currently active and acquiring stacks |
| Fischl | `fischloz` | Fischl oz active duration (i.e. how many more frames Oz will be onfield for) |
| Ganyu | `ganyuc6` | Ganyu C6 (active effect) remaining duration (i.e. if this value > 0 then the next CA will be "instant") |
| Hutao | `paramita` | Hutao Paramita duration |
| Hutao | `htbb` | Hutao Blood Blossom duration |
| Jean | `jeanq` | Jean burst field duration |
| Keqing | `keqinginfuse` | Keqing E infuse duration |
| Klee | `kleeq` | Klee burst duration |
| Kokomi | `kokomiskill` | Kokomi skill duration |
| Kokomi | `kokomiburst` | Kokomi burst duration |
| Lisa | `lisaburst` | Lisa burst duration |
| Ningguang | `ningguangskillparticleICD` | Ningguang particle ICD (i.e. 6 sec before her E will generate particles again) |
| Noelle | `noelleq` | Noelle burst (active effect) remaining duration |
| Raiden | `raidenskill` | Raiden skill (active effect) remaining duration |
| Raiden | `raidenburst` | Raiden burst (active effect) remaining duration |
| Rosaria | `rosariaburst` | Rosaria burst duration |
| Sara | `sarabuffx` | Sara buff or character; **Replace x with character name** For example `sarabuffraidenshogun` `sarabuffbennett` etc...|
| Sucrose | `sucrosea4` | Sucrose A4 (active effect) remaining duration |
| Sucrose | `sucroseburst` | Sucrose burst (active effect) remaining duration |
| Xiangling | `xianglingguoba` | Xiangling skill (active effect) remaining duration |
| Xiangling | `xianglingburst` | Xiangling burst (active effect) remaining duration |
| Xiangling | `xlc6` | Xiangling C6 (active effect) remaining duration |
| Xiao | `xiaoburst` | Xiao burst duration |
| Xiao | `xiaoc6` | Xiao C6 icd |
| Xingqiu | `xqorb` | Xingqiu sword orbital (active effect) remaining duration |
| Xingqiu | `xqburst` | Xingqiu burst (active effect) remaining duration |
| Yanfei | `yanfeiburst` | Yanfei burst duration |
| Yoimiya | `yoimiyaskill` | Yoimiya skill (active effect) remaining duration |
| Yoimiya | `aurous` | Yoimiya burst (active effect) remaining duration |
| Yoimiya | `aurousicd` | Yoimiya burst internal cooldown (i.e. if this value > 0 then attacks will not trigger Yoimiya burst damage) |
| Yoimiya | `yoimiyaa2` | Yoimiya A2 (active effect) remaining duration |


## Tags

Tags are also additional status that can be condition upon in the action list. However these are character specific and are referenced by `.tags.<char name>.<tag name>`


| character | tag | description |
| --- | --- | --- |
| Albedo | `elevator` | `1` if elevator is active, otherwise `0` |
| Albedo | `c2` | number of stacks for c2 |
| Eula | `grimheart` | number of grimheart stacks |
| Lisa | `stack` | number of E stacks |
| Ningguang | `jade` | number of jades |
| Sucrose | `eCharge` | number of charges on her skill |
| Xiao | `a4` | number of a4 stacks |
| Xiao | `eCharge` | number of charge on his skill |
| Yanfei | `seal` | number of seals |
| Zhongli | `shielded` | whether or not his shield (from hold E) is active; `1` if active |
