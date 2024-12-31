### What I know for sure:
* 2D, top down, fixed camera, real time game.
* Downloadable for Mac and, hopefully, Windows. Can't support web because of the weird input APIs needed.
* There is a player entity. Its movement is zero-order controlled with the mouse (probably with speed/acceleration limits).
* There is a targeting reticle entity. Its movement is zero-order controlled with the other mouse (no speed limit).
* There are hazards the player must avoid.
* There are things the player must shoot (with the reticle).
* Clicking swaps the locations of the player and the reticle (likely with some restrictions).

### Some good enough initial choices
* Enemies spawn and attack the player. The player can take damage and/or die. It's a bullet hell kind of thing.
* The player shoots at their reticle's location automatically, and can damage and kill the enemies. See e.g. Nodebuster for a recent example.

### Future ideas
* When the player kills an enemy, they get money.
* When the player dies, they can spend their money on upgrades, then start a new round.
* Probably there are bosses and different kinds of enemies and stuff like that.
* Probably some abilities in addition to the swap
* Maybe some powerups
* Maybe the player can make a build by swapping between skills and passives
* Maybe it could even go a bit roguelike, idk, that sounds rather fun. If so there would need to be a push your luck mechanic to make the early game fun to replay.