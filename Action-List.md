Action lists are purely priority lists (modelled after WoW [simulationcraft](https://github.com/simulationcraft/simc)). The sim will scan down the list of actions starting with the first one and continuing until the first available is found. This is the action that will be executed. If nothing is found, nothing will be executed this frame and the list will be checked again the next, and so on.

Here's an example

```
#use Xingqiu skill -> burst in those strict order; prevent swapping for 100 frames
#collect orbs
actions+=sequence_strict target=xingqiu exec=skill,burst lock=100;
#use Xingqiu skill if Xingqiu energy is less than 80; prevent swapping for 100 frames to
#collect orbs
actions+=skill target=xingqiu if=.energy.xingqiu<80 lock=100;
actions+=burst target=xingqiu;
actions+=burst target=bennett;
#use Xiangling skill -> burst in strict order
actions+=sequence_strict target=xiangling exec=skill,burst;
actions+=skill target=xiangling active=xiangling;
#use Fischl burst if Xiangling has less than 70 energy and there's no Oz on the field; swap
#to Xiangling immediately after execution (whenever CD is available) to collect orbs
actions+=burst target=fischl if=.energy.xiangling<70&&.status.fischloz==0 swap=xiangling;
actions+=skill target=fischl if=.energy.xiangling<70&&.status.fischloz==0 swap=xiangling;
#use Fischl burst if oz is not on field
actions+=burst target=fischl if=.status.fischloz==0;
actions+=skill target=fischl if=.status.fischloz==0;
#use Bennett E if Xiangling energy is less than 40; swap to Xiangling immediately after
actions+=skill target=bennett if=.energy.xiangling<40 swap=xiangling;
actions+=skill target=bennett;
#these next 4 actions are just to fill in time between other actions i.e. autoattack if
#we're stuck on xingqiu and swap cd is not up yet
actions+=attack target=xiangling;
actions+=attack target=xingqiu active=xingqiu;
actions+=attack target=bennett active=bennett;
actions+=attack target=fischl active=fischl;
```

## Syntax

**action+=** adds a new action, available actions are as follows:

- `skill`, `burst`, `charge`, `high_plunge`, `low_plunge`, `aim`, `swap`, `dash`, `jump`
- `sequence`
- `sequence_strict`
- `reset_sequence`

All action must have `target=<character name>`. Each action row can only specify one character. This does present a limitation in that you cannot write a combo involving multiple char in one line. However setting up the lines in proper priority order should be able to achieve the same results.

The following are optional fields:

| keyword | acceptable  values | info |                                                                                                                          
| --- | --- | --- |
| `if=` | see [conditional](https://github.com/genshinsim/gsim/wiki/Action-List#conditional) | see [conditional](https://github.com/genshinsim/gsim/wiki/Action-List#conditional) |
| `swap=` | `any character name` | forcefully swap to a different character. can be used for funnelling orbs for example. note that if the action only takes 50 frames but there swap CD is 100 frames, the character will sit there for 50 frames doing nothing. in the case best use a `sequence_strict` and add an extra attack after whatever skill to use up the time. **DO NOT USE with `lock=`, your character will sit there and do nothing for the `lock` duration** |
| `post=` | `dash` `jump` | **not implemented** use dash or jump immediately after the action or sequence
| `lock=` | int value in frames | force the sim to stay on this character for the specify number of frames. the sim does by increasing the swap cooldown timer basically making any actions of a different character not available for this amount of time |
| `active=` | `any character name` | execute this action only if this character is already active |
| `once` | no value accepted | execute this line only once; will not be executed again. good for combo starts |
| `actionlock=` | int value in frames | the sim cannot execute this action for specified frame numbers after executing it once. could be used if you want to execute certain skills such as Bennett E but only once every so often |

**every action line must be terminated with `;`** newlines are ignored. This allows you to write actions with long conditionals across multiple lines like the following:

```
#chain skill into burst if both skill and burst are ready, stay for at least 100 frames
actions+=sequence_strict 
	target=Xingqiu 
	exec=skill,burst
	lock=100
	if=.cd.Xingqiu.burst<>0;
```

Anything after a `#` is considered a comment and will be ignored by the parser.

### Ability params

Parameters can be pass to the following abilities `skill` `burst` `aim` `charge` `attack` `high_plunge` `low_plunge`. Parameter takes the for of a optional square bracket `[]` enclosing a key (string) value pair (integer) such as `[orbitial=1]`. See [character](https://github.com/genshinsim/gsim/wiki/Characters) page for details.

### Sequence and Strict Sequence

`sequence` and `sequence_strict` are actions that must be executed in order. They must have `exec=?:?` specified. For example `actions+=sequence_strict target=ganyu exec=skill,burst,attack`. The accepted values in `exec` is the same as the basic actions

In `sequence`, the sim will execute one of sub-action but will not immediately execute the next sub-action. Instead, the sim will go back through the action list again and execute the first one available. The next time the sim arrives at this sequence, it will then execute the next sub-action on this sequence list. Only the next action on this `sequence` list has to be available for the sim to consider this action row as available.

In `sequence_strict`, the sim will execute all of the sub-actions in order and cannot be stopped. All of the actions on the sequence has to be available.

**avoid using `swap` in sequence `exec`, behaviour is currently undefined**

**currently not implemented** `sequence` can be forcefully reset via `reset_sequence`. `reset_sequence` will be considered available for execution only if the next sub-action on the `sequence` is not the very first one. This is best used with some time of condition.

**todo** `sequence` may require some sort of additional reset syntax on swap for example

### Conditional

Conditions can be specified for each action. Conditions consists of two parts, the condition itself, and the logical operators linking multiple conditions

Conditions are specified in the following format `.field1.field2.field3<op><val>`. Fields are as follows:

| field1 | field2 | field3 | description |
| --- | --- | --- | --- |
| `energy` | `any char name` | none | specified char's current energy |
| `cd`| `any char name` | `skill` `burst`| cooldown remaining on skill/burst in frames |
| `stam`| none | none | player's current stamina |
| `status` | see each character | none | these are character specialized statuses, usually used to keep track of buffs |
| `tags` | `any char name` | see each character | these are character specialized tags as defined by each character|
| `debuff` | `res` or `def` | `debuff tag` | specific debuffs, see debuff section below on currently acceptable tags|
| `element` | `pryo` `hydro` `cryo` `electro` `frozen` `ec` | none | `1` if the specified element exists, `0` otherwise|

`<op>` can be any one of the following: `==` `!=` `>` `>=` `<` `<=`

`<val>` is always a non-decimal number

Conditions can be chained together using the following logical operators:

- and `&&`
- or `||`

Brackets are also accepted to specify the order of operations. Example as follows:

`actions+=skill target=xingqiu if=.cd.xingqiu.burst<120&&(.energy.xingqiu<80||.energy.xiangling<80)`

This will execute the conditions of `(.energy.xingqiu<80||.energy.xiangling<80)` first