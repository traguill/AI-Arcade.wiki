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
 