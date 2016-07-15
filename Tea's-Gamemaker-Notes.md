-make sure collision shape fits sprite

-Removing head from collision shape helps with 2.5D perspective

-make sure obj and rms use physics. make rooms physics worlds

-Lower density=more weight. Walls having a 0.0 or below density will make them unmovable

- three slashes (///) = title (i wouldn't forget this but whatever ima fuckin write it)

-Gamemaker is set up on a grid system, in the top left corner of game maker is position (0,0)

-To move an object to the right, you add to the X position. To move to the left you subtract.

-WHen using physics, use phy_position_x or phy_position_y. Remember to use += or -= otherwise it will just automatically set your position to the given coordinate.

-The y position in game maker is sort of the opposite of what you would think. Up is negative while down is positive. example: To go up you would do phy_position_y -= 4;

-Gamemaker removes events with no actions in them. For collide events just add a code that titles it "Collide" to make sure it isn't removed

-Create event only runs when object is first created

-phy_fixed_rotation = true; makes it so your character doesn't automatically get turned by other objects when collided with. (when using physics)

-Step event fires every single step of the game

-if statements are codes run under a certain condition

____________________________________________________________________________

if () {

}

____________________________________________________________________________


- (ord('insert W/A/S/D here'))  is the format for WASD keys as a command check

-Remember to enable the use of views in a room. Remember to enable visible when room starts. 

-View in the room = size of view in room. Port on screen = size of window on your computer

-Port on screen = 3 times view in room size. Halve the view sizes to make camera follow player exactly 

-Instance variables: Available anywhere inside of an object's codes

-Local variables: available only within a singular code

-remember to center sprites

-TURN OFF INTERPOLATE COLORS BETWEEN PIXELS (*coughs in Malachi's general diretcion*)

-Objects with lower depth show in front of objects with a higher depth

-Remember to implement stop animation codes using (and) and not statements

_____________________________________________________________________________

sprite_index
image_speed
image_index = 0 is the first image of an animation

_____________________________________________________________________________

-draw event used to draw another sprite with one sprite

-sprite draw = draw a sprite

-subimg draw = drawing a certain sprite of a set

draw_sprite(spr_player_shadow, image_index, x, y);

draw_self, put second to other draw event in order to give it top priority

-If you see a piece of code repeating itsself throughout your game, it'd be good to turn it into a script

-Do not put () after a script when setting it to a variable

-image_blend = c_() sets the color of a sprite

-current += (target - current) * (number);

obj_player.x gives X position of player obj

-point_direction takes 2 points in a room and measures the direction between them. Directions go 360 degrees. Right = 0

-One equal signs(=): Assignment operator, assigns value to a another value. Example var fuckshit = muhlotchee and MS

-TWo equals signs (==): Equivalent to a question. The comparison operator. Checks to see if something is equal to something else.

-lengthdir_(axis here) takes a length and direction and turns it into a speed 

-Sign function returns either 1 or -1

-instance_destroy, destroys object.

-instance_create, very important shit. will use it all the time

-Inheritance= If an object has an event, and a child object does not, it will inherit the create event. For example, if i make an object that has a collide event with a wall and an enemy and make it the parent of my player object, my player object will also collide with the walls and enemies.

-depth = -y            is OP

-Switch statement: Asks what the value of something is, then takes that value and triggers something else

