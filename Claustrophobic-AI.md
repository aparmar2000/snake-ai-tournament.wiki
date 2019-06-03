Claustrophobic AI
-----

The Claustrophobic AI looks along each available direction and makes decisions based on what it sees.

If it sees the food along any of the directions, it will turn in that direction.  
If it does not see the food, it checks the minimum distance from an obstacle among the directions.  If this distance is less than 20% of the size of the game grid, it will turn away from that direction.

This means that it continually turns away from any obstacles it gets too close to, while shooting straight for the food whenever possible.