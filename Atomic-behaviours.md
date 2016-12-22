## Atomic behaviours

An agent have:

* X time that spends in the arcade, this can be modified by:
   * Wining games: increases the time.

* Type preference: the agent tends to go to the machine they prefer. The preference types are:
   * Popular A.Machine
   * Medium A.Machine
   * Simple A.Machine

* Satisfaction when leaving: depends on:
   * Time spend in the arcade.
   * Time spend playing.
   * Time wasted waiting in a queue.
   * Winned / Losed games.

The machines have:

* Life bar: when it reaches to 0 the machine is broken and needs to be repaired. Also if a repairman is fixing the machine, it can't be used. This depends on the time and the number of players. 

* Have a state. If a machine is played for a lot of people, this will evolve into a better machine with more popularity.
 