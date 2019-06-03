Chaotic AI
-----

The Chaotic AI makes decisions based on random chance, along with a tiny amount of foresight to prevent it from just turning directly into an obstacle.


The AI has a 50% chance to not turn at all, a 25% chance to turn left, and a 25% chance to turn right.  
Before this random decision is made, however, any directions which would lead directly into an obstacle (the outer wall or the snake's tail) are removed from the options.

For example, if the snake was moving up the right wall turning right would be removed from the pool of options, altering the decision probabilities to a 66 <sup>2</sup>/<sub>3</sub>% chance of going forward and a 33 <sup>1</sup>/<sub>3</sub>% chance to turn left.