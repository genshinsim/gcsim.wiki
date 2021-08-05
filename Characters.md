# Characters

Currently, the following characters are implemented:
- Ayaka (C0 only)
- Beidou
- Bennett
- Diona
- Eula
- Fishcl
- Ganyu
- Kaeya
- Ningguang
- Noelle
- Sucrose
- Xiangling
- Xingqiu

## Statuses

Statuses are tags that can be conditioned upon on the action list. The following are valid statuses:

| character | status | description |
| --- | --- | --- |
| Beidou | `beidouc4` | Beidou C4 (active effect) remaining duration |
| Beidou | `beidoua4` | Beidou A4 (active effect) remaining duration |
| Beidou | `beidouburst` | Beidou burst (active effect) remaining duration |
| Bennett | `btburst` | Bennett burst (active effect) remaining duration |
| Diona| `dionaburst` | Diona burst (active effect) remaining duration |
| Eula | `eulaq` | Eula burst active duration; if > 0, then her burst is currently active and acquiring stacks |
| Fischl | `fischloz` | Fischl oz active duration (i.e. how many more frames Oz will be onfield for) |
| Ganyu | `ganyuc6` | Ganyu C6 (active effect) remaining duration (i.e. if this value > 0 then the next CA will be "instant") |
| Noelle | `noelleq` | Noelle burst (active effect) remaining duration |
| Raiden | `raidenskill` | Raiden skill (active effect) remaining duration |
| Raiden | `raidenburst` | Raiden burst (active effect) remaining duration |
| Sucrose | `sucrosea4` | Sucrose A4 (active effect) remaining duration |
| Sucrose | `sucroseburst` | Sucrose burst (active effect) remaining duration |
| Xiangling | `xianglingguoba` | Xiangling skill (active effect) remaining duration |
| Xiangling | `xianglingburst` | Xiangling burst (active effect) remaining duration |
| Xiangling | `xlc6` | Xiangling C6 (active effect) remaining duration |
| Xingqiu | `xqorb` | Xingqiu sword orbital (active effect) remaining duration |
| Xingqiu | `xqburst` | Xingqiu burst (active effect) remaining duration |
| Yoimiya | `yoimiyaskill` | Yoimiya skill (active effect) remaining duration |
| Yoimiya | `aurous` | Yoimiya burst (active effect) remaining duration |
| Yoimiya | `aurousicd` | Yoimiya burst internal cooldown (i.e. if this value > 0 then attacks will not trigger Yoimiya burst damage) |
| Yoimiya | `yoimiyaa2` | Yoimiya A2 (active effect) remaining duration |


