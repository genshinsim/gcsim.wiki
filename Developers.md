# Sim structure

The sim is structured sort of a "hub and spoke" style. At the center is the hub, or the `core`. The `core` connects together various components of the sim including:

- targets: implements damage calculation and reactions
- characters: implements individual character logic
- shields: handles tracking shields and calculating shield damage taken
- constructs: handles tracking constructs
- queue: handles determining the next action to execute
- action: handles action execution; i.e. figure out which character function to call
- tasks: handles queuing and execution of future tasks
- health: handles player taking damage
- events: handles events and event callbacks
- energy: handles distributing energy particles
- combat: handles applying damage to the targets (not a strictly required component but is here just for separation)
- status: tracks various status, usually for buffs/effects uptime but can be used for anything with a duration

In this way, each component can talk to each other component by going through the `core`. For example, a character may wish to find out from the construct component how many active constructs there are (i.e. for Zhongli E ticks).

The most common is probably the use of statuses. For example, the following tracks Bennett's field uptime:

```go
c.Core.Status.AddStatus("btburst", 720)
```

The `core` specifies (via interfaces) the methods that must be implemented by each of the components. For example, the following is the interface that all targets must implement:

```go
type Target interface {
	Index() int
	SetIndex(ind int) //update the current index
	MaxHP() float64
	HP() float64
	//aura/reactions
	AuraType() EleType
	AuraContains(e ...EleType) bool
	Tick() //this should happen first before task ticks

	//attacks
	Attack(ds *Snapshot) (float64, bool)

	AddDefMod(key string, val float64, dur int)
	AddResMod(key string, val ResistMod)
	RemoveResMod(key string)
	RemoveDefMod(key string)
	HasDefMod(key string) bool
	HasResMod(key string) bool

	Delete() //gracefully deference everything so that it can be gc'd
}
```

The purpose for designing it this way is so that each individual component can be overwritten with a custom implementation. While realistically, there's no need for multiple implementation to run the sim (in fact there is a default implementation for each component), the reason why it's designed like this is so that for testing purposes, you may need to overwrite certain component implementation. For example, if you are testing a character, you may wish to overwrite the shield component in order to collect additional information that is not tracked directly by the sim.


# Core

The `core` package ??

# Parse

`https://github.com/genshinsim/gsim/tree/main/pkg/parse`

This package contains the necessary code to lex/parse the custom config file syntax into the config data structure that's used by the core. The core logic is based on Rob Pike's [talk](https://talks.golang.org/2011/lex.slide#1) as well as go's template parsing [implementation](https://cs.opensource.google/go/go/+/refs/tags/go1.17:src/text/template/parse/)

# Monster

The `monster` package handles all the logic relating to:

- hitbox resolution (although not currently implemented)
- damage calculation
- ICD
- aura tracking and reactions
- target resistance and defense mods

All of this is implemented in a `Target` struct, which implements the `core.Target` interface. Thus multi target is simply having multiple copies of this `Target` struct. We'll call this the "target" for simplicity.

## Hitbox

When an attack is generated, whether or not a target will be hit/damaged is resolved by each target independently. Each of the attack [snapshot](https://github.com/genshinsim/gsim/blob/main/pkg/core/snapshot.go) contains the information necessary for the target to determine if it will be hit or not.

For now the implementation is relatively simple. There is a `Targets` field in each snapshot. If this field is equal to the index of the current target or if this field is equal to -1 (representing all targets), then the current target will take damage.

In the future, this implementation can be changed to include 2D geometry.

## Damage



## Auras

## Reactions


# Characters



# Weapons


# Artifacts


