With a Facing, we know in which direction a car will move on the next “M” Command. So the facing has a “move” method that applies a simple transformation to a given Coordinate: X + or – 1, Y + or – 1.

With a current facing, we also know what the new facing would be in case a L or R Direction turn is applied. For this we apply a little simple arithmetic.

Every Facing has a couple of parameters (except just the Name):
  * angle – every step of +1 is a step of a 90 degree angle CW; every step of -1 is a step of a 90 degree angle CCW (or 270 degree CW).
  * x/y – indicating the change of x/y coordinate if a move is applied.
  * left – facing if a L Direction turn is applied
  * right – facing if R Direction turn is applied

left and right is resolved in a static block as we can not have references of a Facing used when we Initialize the Facing enum instances. For that we just loop to index the Faces by their angle (0 through 4), we store that in a static final, because maybe we can use it later for something else. Then we can loop through the enum values and resolve the Faces to point to their next/previous (left/right) facing.

## Constraints ##
Currently, we have only following constraints identified:
  * DropoffException – when a rover moves outside of the boundaries of the plateau they are placed on.
  * CollisionException – when two rovers on the same plateau collide.

## Assumptions ##
  * the rovers really move sequentially, that is they move in the order they were placed, and only one rover at any given time is moving (one starts when the other stops).
  * When the command queue for one rover is out, while the other still has left, the rover that is out will just idle for every step that the other is taking.

## Future Additions ##
  * Add Clutter and Features to the plateau where the rover can interact with in different ways.