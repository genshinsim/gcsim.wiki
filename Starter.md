# Getting started

There are currently 3 ways you can use the sim:

- Through the website
- Via the downloaded version in [releases](https://github.com/genshinsim/gsim/releases)
- Using the command line tools (must build from source)

## Website

You can use the sim directly in your browser at [https://genshinsim.github.io/gsimweb/](https://genshinsim.github.io/gsimweb/)

The browser version is identical to the downloaded version. However, performance will be much slower because everything is run in your browser and that is currently only single threaded (vs. the offline tool which uses up all the CPU in your computer).

Also note that the webpage is rather large (~5mb at the time of the writing, hoping to reduce this in the future)

## Desktop version

You can download the latest development release from the [releases page](https://github.com/genshinsim/gsim/releases). These releases are built automatically whenever changes are pushed.

The desktop version will spin up a local web server which (currently) serves the same webpage as the one on the website, but the calculation is done outside of your browser on your desktop instead. As a result the desktop version should be several times faster (10x faster on an AMD 3600X).

Please note that in the future, the desktop UI ***may*** be discontinued in favor of focusing on the website.

## Command line tool

For the more advanced users, you can use the command line tool found [here](https://github.com/genshinsim/gsim/tree/main/cmd/gsim). There are some additional features in the command line tool such as the ability to run multiple config files in one go, producing an output that looks like the following (**numbers are for illustration purposes only**):

```
Filename                                                     |      Mean|       Min|       Max|   Std Dev|   HP Mode|     Iters|
--------------------------------------------------------------------------------------------------------------------------------
         ../../config/raiden/national/guide/f2p/catch-r5.txt |  24972.74|  20746.51|  30110.28|   1296.38|     false|      3000|
       ../../config/raiden/national/guide/f2p/deathmatch.txt |  24563.49|  20768.69|  29577.55|   1269.10|     false|      3000|
        ../../config/raiden/national/guide/f2p/engulfing.txt |  29850.03|  24704.89|  33788.82|   1855.86|     false|      3000|
         ../../config/raiden/national/guide/f2p/favonius.txt |  27562.16|  20823.26|  29783.32|   1376.91|     false|      3000|
       ../../config/raiden/national/guide/f2p/homa-sub50.txt |  25671.78|  21166.67|  31355.33|   1306.80|     false|      3000|
             ../../config/raiden/national/guide/f2p/pjws.txt |  24861.72|  20498.98|  29776.51|   1291.91|     false|      3000|
            ../../config/raiden/national/guide/f2p/spine.txt |  25084.49|  21156.21|  29924.32|   1293.20|     false|      3000|
       ../../config/raiden/national/guide/f2p/vanquisher.txt |  24657.12|  21594.90|  29989.50|   1217.77|     false|      3000|
```

# Running the sim

![ui](https://raw.githubusercontent.com/genshinsim/gsim/main/sample.PNG?raw=true "screenshot")

The core of the sim is the configuration  file, which is typed in the center textbox on the main UI (under Sim tab). The configuration file contains all the information (minus some run options, which are configured in the options box on the bottom right) that the sim requires to simulate team dps. You can find more information how how to write a configuration file in the (Configuration)[https://github.com/genshinsim/gsim/wiki/Configuration] section of the wiki.

## Options

The options panel to the bottom right contains some additional options required for running the sim. If in doubt, just leave it at default.

- *Iteration*: This is the number of iterations to run the simulation for. The higher the number of iterations the more accurate the average dps is (for a given config - note that this does not mean the configuration itself is necessarily accurate). However, the higher the number of iterations the longer the simulation will take. At the default setting of 300 iteration, the final dps number should be within +/- 500 dps of the true mean (guesstimated)
- *Duration*: This is the duration of combat to simulate for in seconds
- *Workers*: **not used in web version**
- *Debug*: This will save the debug out put from one iteration (the very last one) so that the results can be viewed in the Debug tab

## Generator

The generator panel on the top right contains some helper functions for building the config file:

- **Character**: This will pop up a window that lets you type in a character name and weapon and generate the corresponding line for that character's base states. Relies upon [genshin-db](https://github.com/theBowja/genshin-db)
- **Artifacts**: This will generate some sample artifact main and substats. This is based on the substats used by Zakharov#5645 used in this Excel spreadsheets (don't have a link for this). In the future this may change depending on what's used in the theorycrafting community. Note that the generated config starts with `stats+=undefined`. You need to change the `undefined` to the character name that these artifacts are for
- **Import JSON**: This will let you import JSON exports from other programs. However at the time of writing import from Genshin Optimizer is currently broken. Will be fixed in a future release
- **Load Preload Config**: This will let you load a sample config created by others in the theorycrafting community. This is meant as a starting point for you to twinkle with. **At the time of writing, some of these configs are from an older version and are incompatible. This is being worked on**. More up to date sample configs can be found in the [config](https://github.com/genshinsim/gsim/tree/main/config) folder in the repo.
- **Export Config**: Let's you save the current config to a text file.

## Results

Once you have ran the simulation, you can go to the results tab to see a graphical representation of the results

![results](https://raw.githubusercontent.com/genshinsim/gsim/main/results_sample.PNG?raw=true "screenshot")

Clicking on any of the slices in the pie chart will open up additional detail breakdowns. At the very bottom there will be a text based summary (the same one generated in the command line tool) that looks like the following (**numbers of illustration purposes only**):

```
Text Summary
------------------------------------------
bennett contributed the following dps:
	Fantastic Voyage (3.83% of total): avg 1617.93 [min: 856.64 | max: 1995.98] 
	Normal 0 (0.26% of total): avg 109.12 [min: 71.60 | max: 144.36] 
	Passion Overload (Press) (3.78% of total): avg 1594.36 [min: 994.37 | max: 1987.81] 
	overload (1.19% of total): avg 500.36 [min: 178.56 | max: 558.87] 
bennett total avg dps: 3821.77; total percentage: 9%
raiden contributed the following dps:
	Eye of Stormy Judgement (0.58% of total): avg 246.50 [min: 140.38 | max: 331.02] 
	Eye of Stormy Judgement (Strike) (4.78% of total): avg 2015.84 [min: 1685.38 | max: 2351.05] 
	Musou Isshin (19.24% of total): avg 8117.63 [min: 6741.24 | max: 9747.77] 
	Musou Shinsetsu (6.37% of total): avg 2686.79 [min: 1066.31 | max: 3366.58] 
	Normal (0.50% of total): avg 212.15 [min: 89.28 | max: 361.09] 
	electrocharged (1.05% of total): avg 444.96 [min: 347.31 | max: 503.60] 
	overload (0.58% of total): avg 244.58 [min: 197.77 | max: 329.62] 
raiden total avg dps: 13968.45; total percentage: 33%
xiangling contributed the following dps:
	Guoba (6.06% of total): avg 2556.68 [min: 1943.15 | max: 2924.09] 
	Normal 0 (0.37% of total): avg 157.03 [min: 114.02 | max: 223.95] 
	Normal 1 (0.21% of total): avg 87.51 [min: 44.48 | max: 133.25] 
	Normal 2 (0.13% of total): avg 52.94 [min: 29.27 | max: 102.69] 
	Normal 3 (0.01% of total): avg 3.63 [min: 8.34 | max: 51.14] 
	Normal 4 (0.01% of total): avg 5.19 [min: 26.84 | max: 142.72] 
	Pyronado (24.90% of total): avg 10506.12 [min: 8411.70 | max: 11950.74] 
	Pyronado Hit 1 (1.07% of total): avg 449.79 [min: 202.45 | max: 814.93] 
	Pyronado Hit 2 (0.94% of total): avg 397.61 [min: 190.39 | max: 482.00] 
	Pyronado Hit 3 (1.09% of total): avg 459.92 [min: 221.73 | max: 562.55] 
	overload (7.50% of total): avg 3163.17 [min: 2605.49 | max: 3455.84] 
xiangling total avg dps: 17839.59; total percentage: 42%
xingqiu contributed the following dps:
	Guhua Sword: Fatal Rainscreen (1.57% of total): avg 660.59 [min: 387.19 | max: 836.34] 
	Guhua Sword: Raincutter (13.02% of total): avg 5495.07 [min: 4780.35 | max: 6139.90] 
	Normal 0 (0.22% of total): avg 94.56 [min: 65.72 | max: 129.84] 
	Normal 1 (0.10% of total): avg 41.65 [min: 8.23 | max: 71.14] 
	Normal 2 (0.12% of total): avg 50.22 [min: 9.87 | max: 79.53] 
	Normal 3 (0.05% of total): avg 22.13 [min: 9.67 | max: 41.80] 
	Normal 4 (0.00% of total): avg 1.51 [min: 12.39 | max: 26.77] 
	Xingqiu Skill (Orbital) (0.00% of total): avg 0.00 [min: 0.00 | max: 0.00] 
	electrocharged (0.47% of total): avg 199.01 [min: 156.29 | max: 277.85] 
xingqiu total avg dps: 6564.73; total percentage: 16%
------------------------------------------
Character ability usage:
bennett used the following abilities:
	attack: avg 7.74 [min: 7 | max: 9]
	burst: avg 4.00 [min: 4 | max: 4]
	skill: avg 10.74 [min: 8 | max: 13]
	swap: avg 10.74 [min: 8 | max: 13]
raiden used the following abilities:
	attack: avg 46.64 [min: 37 | max: 60]
	burst: avg 3.99 [min: 3 | max: 4]
	charge: avg 9.95 [min: 9 | max: 11]
	skill: avg 4.00 [min: 4 | max: 4]
	swap: avg 7.73 [min: 6 | max: 9]
xiangling used the following abilities:
	attack: avg 24.41 [min: 20 | max: 41]
	burst: avg 4.00 [min: 4 | max: 4]
	skill: avg 7.00 [min: 6 | max: 7]
	swap: avg 9.87 [min: 8 | max: 11]
xingqiu used the following abilities:
	attack: avg 14.41 [min: 7 | max: 19]
	burst: avg 4.00 [min: 4 | max: 4]
	skill: avg 4.00 [min: 4 | max: 4]
	swap: avg 6.83 [min: 5 | max: 7]
------------------------------------------
Character field time:
bennett on average active for +Inf% [min: +Inf% | max: +Inf%]
raiden on average active for +Inf% [min: +Inf% | max: +Inf%]
xiangling on average active for +Inf% [min: +Inf% | max: +Inf%]
xingqiu on average active for +Inf% [min: +Inf% | max: +Inf%]
------------------------------------------
Particle count:
	bennett: avg 24.18 [min: 19 max: 31]
	drop: avg 20.88 [min: 19 max: 23]
	raiden: avg 36.70 [min: 23 max: 50]
	xiangling: avg 25.18 [min: 24 max: 26]
	xingqiu: avg 20.00 [min: 20 max: 20]
------------------------------------------
Reactions:
	: avg 37.67 [min: 31 max: 45]
	vaporize: avg 63.76 [min: 60 max: 69]
	overload: avg 20.10 [min: 13 max: 22]
	electrocharged: avg 53.90 [min: 49 max: 62]
------------------------------------------
Element up time:
	Target #1
		electro: avg +Inf% [min: +Inf% max: +Inf%]
		pyro: avg +Inf% [min: +Inf% max: +Inf%]
		hydro: avg +Inf% [min: +Inf% max: +Inf%]
		none: avg +Inf% [min: +Inf% max: +Inf%]
		ec: avg +Inf% [min: +Inf% max: +Inf%]
Average 3796805.69 damage over 0.00 seconds, resulting in 42195 dps (min: 36680.05 max: 45552.94 std: 1284.41) 
```

## Debug

On the Debug tab, you can find in depth details on one iteration of the simulation.

![debug](https://raw.githubusercontent.com/genshinsim/gsim/main/debug_sample.PNG?raw=true "screenshot")

At the top of the debug page is a dps graph that shows the total damage per block of time (specified in the slider on the options to the right).

Following that is a frame by frame log of what happened in that iteration, including (but not limited to):

- actions taken
- damage, damage calculation, snapshot information
- reactions
- energy
- character, weapon, artifact event logs
- etc...

Clicking on the different options will let you show or hide parts of the log.

Each row represents the events that happened in that particular frame. Frame number are on the left most column, followed by a single column representing sim events not specific to any one character and then 4 columns representing each character in the team,


