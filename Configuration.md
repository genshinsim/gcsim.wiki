## Configuration File

The configuration file can be roughly broken into 3 parts:

- character data
- enemy data
- rotation data

The sample config [folder](https://github.com/genshinsim/gsim/tree/main/config) has many examples that you can take a look at.

The config file is read by the sim line by line. Each configuration line must be terminated with a `;`. This is so that a single configuration can span multiple lines to allow easier readability.

For example, instead of writing:

`char+=xingqiu ele=hydro lvl=70 hp=8352 atk=165 def=619 cr=0.05 cd=0.50 atk%=.18 cons=6 talent=1,8,8;`

We can write

```
char+=xingqiu
   ele=hydro
   lvl=70 hp=8352 atk=165 def=619 cr=0.05 cd=0.50 #this is 70/80
   atk%=.18 #ascension bonus
   cons=6
   talent=1,8,8;
```

## Run options

**This setting can be ignored if you are using the UI**

For usage with the shared c-lib, you can specify the run options with the following configuration. 

`options mode=average iteration=1000 duration=90 simhp=0;`

## Comments

Any text following a `#` is treated as a comment and will be ignored until the end of the line. There are no multiline comments

## Character

Character data can be roughly broken into 4 parts:

- `char` data such as level, base stats, cons, talents, etc..
- `weapon` data such as weapon base stats, refine
- `art` or artifact data, for set bonuses
- `stats` for any character stats

### `char`

Any characters to be used by sim must be added first via a `char+=<char name>` configuration line. The following fields are mandatory:

- `ele`
- `lvl`
- `cons`
- `talent`

While not strictly mandatory, the following fields should also be present

- `hp`
- `atk`
- `def`
- `cr`
- `cd`

These represents a character's base stats.

Optional fields can include any additional [stats](https://github.com/genshinsim/gsim/wiki/Config#stat-types) (representing any ascension bonus etc...)

Note that `atk` `hp` and `def` as defined in the `char+=` line are special in that these are **base** stat value, not to be confused with additional flat atk/hp/def in artifacts. So while you can skip a step and put all your artifact stats all on this one line, any flat atk/hp/def still has to go on a separate line.

Example:

`char+=ganyu ele=cryo lvl=90 hp=9797 atk=335 def=630 cr=0.05 cd=0.884 cons=1 talent=10,6,6;`

Note that for her `cd` we put `0.884` to reflect her ascension bonus.

### `weapon`


## Enemy

Enemy example:

`target+="dummy" lvl=88 pyro=0.1 dendro=0.1 hydro=0.1 electro=0.1 geo=0.1 anemo=0.1 physical=.1 cryo=.1;`

There must be at least one enemy in the config file. You can have multiple enemies to simulate multi target situation. Each enemy does not have to have the same resistance etc...

The name of the enemy is irrelevant and is only for readability purposes (i.e. `+="dummy"`). Note the quotation marks. When in doubt, just use the example name and change the level/resistance to your desire.

## Rotation

See [Action List](https://github.com/genshinsim/gsim/wiki/Action-List)

## Simulating taking damage

```
hurt+=once interval=300 amount=100,200 ele=pyro #once at frame 300 (or nearest)
hurt+=every interval=300,600 amount=100,200 ele=physical #randomly 100 to 200 dmg every 300 to 600 frames
```

Sim can deal random amount of damage (uniformly distributed) to the active char randomly either once at a set time, or every so often at a set interval (picked randomly between this interval, uniformly distributed)