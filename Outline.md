## General outline

### States / Phases
The game is separated into a series of States (or Phases) that control almost all
aspects of the game.
Let's have a look at a few examples:

* `Startup`: The players are being spawned, locked in place and a countdown starts
* `Running`: The game is actively running
* `Deathmatch`: The players are brought to a deathmatch to fight each other

Each phase should be able to define custom setup and teardown code.

### Mechanics
To augment and alter the gameplay, you need to have many smaller pieces of logic.
They are often quite similar between games though and can therefore profit from an abstraction.
In this library they are extracted into *Mechanics*.
An example for a mechanic could be `OneShotKill` for One in the chamber,
a `GameModeMechanic` that sets the gamemode,
an `ArrowTrail` that just traces arrows and so on.

Mechanics also support having predicates that enable or disable them in specific cases.
This is designed for situation such as purchasable abilities, classes, etc.,
where the mechanic should only influence players who have a certain unlocked ability
or have a certain class selected.

To facilitate the introduction of `Classes` (RPG-style) each mechanic can optionally take
a predicate that states whether a player can use it.
If the player can not use the mechanic, it will just disable itself for the player.
Using this a mechanic — like spells or double jump and similar things — can be
constrained to specific classes, while still being added all the same to the game.

*Mechanics* are executed by *Triggers* (see below).

### Triggers
*Mechanics* need to be triggered by something.
This will typically be an event or a repeating Runnable ("Ticker"), but it could be anything.
To make that possible, the trigger for a mechanic is abstracted into a *Trigger*.
Predefined triggers for event listening as well as tickers will be provided,
the rest can be freely supplied by the user.
Additionally triggers can listen to *Attribute* changes.

You should be able to add more than one trigger to a mechanic.

### End criteria
If you have States or Phases you logically need a way to switch between them.
This is where *End criteria* come in.

You can just register a *Trigger* to do this.

### Data providers
As *Mechanics* and *End criteria* both need to be aware of the game state,
you need something that defines what is *actually* saved and stored.
This differs between minigames,
so it follows a similar concept as the Mechanics
— you just add a new *DataProvider* that keeps track of it.
An example could be a `KillTracker`
or anything else that fires an event
or can be deduced by running periodically or the player state.

### Arenas
A game needs an arena — but what exactly is part of it?
Currently the arena stores a set of *Attributes*.
These are just small pieces of data that define what the arena is:
`KillRegion`, `Bounds`, `MaxPlayers` are all Attributes.
These also have a small twist:
They know what command can create them.
This means that if you define an arena to have a given amount of attributes,
the commands to initialize that arena will automatically be created and registered.
Coupling the commands and attributes in this way allows each arena to have its own unique composition and makes it easily extensible.

### Data Attributes
*Data Attributes* are little tidbits of information that make up the state of a player and the match.
They are at their core *Observable values*,
meaning you can listen to them change.
This is very useful to bind triggers to them (e.g. "Trigger on five kills in a row")
and can be used to compose them together.

This composition allows some of the match attributes to be derived from individual players,
but also allows you to express things like "If the team has 20 kills together" in a fluent and consistent way.

### Player data
During a game arbitrary data should be able to be stored directly onto the player object using a thin wrapper
to allow each mechanic and other components to easily store relevant state.

Additionally player data should also consist of *Data Attributes*.


## Todo
* [ ] Player data

* [ ] Matches. How do you create them? Select the arena? Start them? Their commands? Etc.

* [ ] Arena creation (how do you store them?)

* [ ] Arena restoration (how do you make sure it is intact again after a game?)

* [ ] Pre- and Post-Game Lobby. Is that tied to an arena?
  At this point you do not have enough knowledge to select the arena as the player count is not known.
