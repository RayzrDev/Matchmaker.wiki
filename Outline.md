## General outline

### States
The game  is separated into a series of States (or Phases) that control almost all
aspects of the game. Let's have a look at a few examples:

* `Startup`: The players are being spawned, locked in place and a countdown starts
* `Running`: The game is actively running
* `Deathmatch`: The players are brought to a deathmatch to fight each other

### Mechanics
To augment and alter the gameplay, you need to have many smaller pieces of logic. They are
often quite similar between games though and can therefore profit from an abstraction.
In this library they are extracted into *Mechanics*. An example for a mechanic could be
`OneShotKill` for One in the chamber, a `GameModeMechanic` that sets the gamemode, an
`ArrowTrail` that just traces arrows and so on.

Mechanics also support having predicates that enable or disable them in specific cases. This is designed for situation such as purchaseable abilities, classes, etc. where the mechanic should only influence players who have a certain unlocked ability or have a certain class selected. 

### End criteria
If you have States or Phases you logically need a way to switch between them. This is
where *End criteria* come in. These pieces of logic define under which conditions a new
phase should be selected. These can hold event handlers of their own or be executed on
a timer as well as access the current game state to come to a conclusion.

### Data providers
As *Mechanics* and *End criteria* both need to be aware of the game state, you need
something that defines what is *actually* saved and stored. This differs between
minigames, so it follows a similar concept as the Mechanics — you just add a new
*DataProvider* that keeps track of it. An example could be a `KillTracker` or anything
else that fires an event or can be deduced by running periodically or the player state.

### Arenas
A game needs an arena — but what exactly is part of it? Currently the arena stores a set
of *Attributes*. These are just small pieces of data that define what the arena is:
`KillRegion`, `Bounds`, `MaxPlayers` are all Attributes. These also have a small twist:
They know what command can create them. This means that if you define an arena to have a
given amount of attributes, the commands to initialize that arena will automatically be
created and registered. Coupling the commands and attributes in this way allows each
arena to have its own unique composition and makes it easily extensible.

### Player data
During a game arbitrary data should be able to be stored directly onto the player object
using a thin wrapper to allow each mechanic and other components to easily store relevant
state.


## Todo
* [ ] Arena creation (how do you store them?)

* [ ] Arena restoration (how do you make sure it is intact again after a game?)

* [ ] Matches. How do you create them? Select the arena? Start them? Their commands? Etc.

* [ ] Pre- and Post-Game Lobby. Is that tied to an arena? At this point you do not have
enough knowledge to select the arena as the player count is not known.
