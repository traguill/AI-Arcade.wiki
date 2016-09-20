Welcome to the AI-Arcade wiki!

1. **[Type of agents](https://github.com/traguill/AI-Arcade/wiki/Type-of-agent)**
2. **[Structures]
3. **[Atomic behaviours]
4. **[Player influence on the ecosystem]
5. **[Cost/money sources]

## Structures

The player can build:

* Arcade machines:
   * Fight arcade machine
   * Car driving arcade machine
   * Motorbike arcade machine
   * Time crisis
   * DDR (dance machine)
   * Sports arcade machine
   * Claw arcade machine
* Bar (max 1):  Agents can buy food and drinks. Buying in the bar increases the amount of time that the agent spends in the arcade.

## Atomic behaviours
An agent have:

* X time that spends in the arcade, this can be modified by:
   * Food or drink bought in the bar: increases the time.
   * Wining games: increases the time.
* Skill: the probability to win a game and play another.
* Type preference: the agent tends to go to the machine they prefer. The preference types are:
   * Fight
   * Sport
   * Dance
   * Race
   * Shooting
   * Other (ex: claw machine)
* Satisfaction when leaving: depends on:
   * Time spend in the arcade
   * Time spend playing
   * Time wasted waiting in a queue
   * Machines played compared with their preferences
   * Winned games / Losed games

The machines have:

* Life bar: when it reaches to 0 the machine is broken and needs to be repaired. Also if a repairman is fixing the machine, it can't be used. This depends on the time and the number of players. 

## Player influence over the ecosystem

The player can:
* Buy new machines
* Create a bar
* Repair machines: it can be completely broken(repair) or partially broken(revision)
* Create tournaments of a specific arcade machine

## Costs / Money sources

The player starts with X amount of money and one machine (to choose). 

The player wins money with:

* The bar
* Every game an agent plays on a machine
* Subscriptions fee of the tournaments

The player loses money with:

* Fix costs mantaining the local (local, number of machines, bar)
* Machine reparations (repair is more expensive than revision)
* Tournament prizes
* Buy new structures (bar or machines)


