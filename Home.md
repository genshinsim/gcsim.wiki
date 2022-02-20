# Note - Docs Have Moved!
The main docs have moved to a new site, and no further updates will be made here. Please see [here](https://docs.gcsim.app/).

## Wiki

Welcome to the GSim wiki.

GSim is a Monte Carlo simulation tool used to model team dps. It allows for the formation of arbitrary combination of any characters.

To get started, please visit the [starter guide](https://github.com/genshinsim/gsim/wiki/Starter)

## Project status

The project is still currently under heavy development. Not every character/weapon/artifacts have been implemented. There are also many quality of life improvements that can be made. Currently this project is developed by one person (me) and as such development speed is not as fast as it can be. If you wish to contribute, please see below for ways you can help out.

## Contributing

If you are looking to contribute, the following are some key areas that you can help out with. If you're interested, please don't hesistate to reach out on the sim's [discord](https://discord.gg/m7jvjdxx7q)

- Comprehensive frame counts of every character's abilities, including but not limited to:
    - Hit mark frame (not just animation frame, which is currently in the KQM library)
    - Cooldown start frame
    - Energy drain frame
    - Particle proc frame (relative to hit mark)
- Team comp damage validation between actual game play and sim. This is done by recording videos of actual gameplay footage, and then reproducing the same team/artifact/items/targets in the simulator and comparing results frame by frame. This means both comparing the damage output as well as the reactions. The simulator should be able to reproduce actual gameplay faithfully.
- Building action list for various common team comps and comparing/validating the result vs actual in game gameplay
- Helping with documenting the sim in the wiki
- Further testing of in game reactions, primarily EC and chain freeze duration.
- Just in general using the sim for calculations/weapon comparisons/day 1 testing etc...

## Credits

- Most of the % data: https://genshin.honeyhunterworld.com/
- Tons of discussions on KeqingMain (to be added up with ppl's discord tags at some point)
- Most if not all the frame data came from https://library.keqingmains.com
- All the folks at KQM that helped out with testing (to add)