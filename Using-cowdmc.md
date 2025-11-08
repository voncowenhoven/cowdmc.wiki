1. Create a new object or open an existing object's Create event. For this example, I'll make a new player object, oPlayer:
<img width="159" height="53" alt="image" src="https://github.com/user-attachments/assets/201df3c2-7326-4dbb-866c-0ba22858699a" />


2. Add this line to the object's Create event:

```move = new cowdmc(self);```

(The self keyword passes the current object instance to the constructor, allowing the movement script to modify its x, y, and check for collisions. Theoretically this can be any object, but in this instance self will mean the object the event is running in.)

3. Open up the cowdmc script and take a look at the top. It should look something like this:

```
// Set one of these to true to use their respective collision mode.
// These are not mutually exclusive! You can have both run at the same time.
#macro USE_OBJECT_COLLISION true
#macro USE_TILE_COLLISION true

function cowdmc(_owner) constructor {
	/*
		Replace this with your actual "wall" object.
		Note that you can also pass an array here (i.e [oWall1, oWall2]) and 
		collision will be checked against all of them.
	*/
	solidObj = oWall;
	
	/*
		Replace this with your Tiles layer. 
	*/
	tileLayer = "Tiles_1";
```

Adjust the configuration macros and variables at the top to match your game's assets.

4. Call the move.spdDir(speed, direction) function in your object's Step Event to execute the movement and collision checks. The following is a basic 8-directional player control example for oPlayer:
```
var h = keyboard_check(vk_right) - keyboard_check(vk_left);
var v = keyboard_check(vk_down) - keyboard_check(vk_up);

if (h != 0 || v != 0) {
   var targetX = x + h;
   var targetY = y + v;
                                
	direction = point_direction(x, y, targetX, targetY);
                                
	move.spdDir(3, direction);
}
```

Then you're done! If you're confused, cowdmc comes with an example project you can open and learn from. The best way to learn code is by reading and writing it. Good luck!

